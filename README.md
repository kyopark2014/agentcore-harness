# AgentCore Harness

AgentCore의 관리형 에이전트 하네스(Managed Agent Harness)는 사전 구축 작업을 단순한 설정(configuration)으로 대체합니다.

이 저장소는 **인프라 프로비저닝(`installer.py`)** 과 **Streamlit UI(`application/`)** 로 구성됩니다. Harness는 **VPC 모드 + Amazon S3 Files** 마운트로 세션 스토리지를 붙이고, UI에서 고른 Skill·MCP·모델을 `InvokeHarness` 호출마다 override합니다.

<img width="900" alt="image" src="https://github.com/user-attachments/assets/ea7bbf66-eec1-4b4c-bae8-e5f74291c859" />

## 주요 특징

- 모든 세션이 Firecracker microVM에서 격리 실행
- 세션별 독립 파일시스템 & 셸
- **S3 Files**로 `/mnt/workspace` 영속 마운트 (VPC 필수)
- **Knowledge Base MCP**: S3 Vectors KB → AgentCore Runtime(MCP) → 공유 IAM Gateway
- **artifact-share MCP**: 세션 산출물 → CloudFront 공유 URL (동일 Gateway)
- **Connections**: `tavily-connection` 커넥터 타깃을 만들고 Harness에 Gateway 도구로 붙입니다. 자세한 내용은 [connections.md](connections.md)를 참고하세요.
- **Skill**: Git(Anthropic 공식) 또는 S3 URI로 런타임에 주입
- **MCP / Browser / Code Interpreter**: UI 선택 → `tools` 배열로 전달
- **모델**: 사이드바 선택 → `model.bedrockModelConfig`로 호출마다 override

AWS 오픈소스 에이전트 프레임워크 [Strands Agents](https://strandsagents.com/docs/user-guide/quickstart/python/)로 구동됩니다.


---

## Operation Architecture

로컬 UI는 Strands SDK를 직접 실행하지 않습니다. `installer.py`가 Control Plane에서 Harness·VPC·S3 Files·S3 Vectors KB·공유 MCP Gateway를 만들고, `run_harness`가 Data Plane `InvokeHarness`로 호출합니다.

```mermaid
flowchart TB
  INST[installer.py] -->|CreateHarness + VPC + S3 Files| H[AgentCore Harness]
  INST --> S3[(S3 bucket<br/>skills/ · docs/ · artifacts/)]
  INST --> VPC[VPC + NAT<br/>private subnets]
  INST --> KB[S3 Vectors KB]
  INST --> KBMCP[KB MCP Runtime]
  INST --> ASMCP[artifact-share MCP]
  INST --> GW[AgentCore Gateway]
  S3 --> KB
  S3 -->|S3 Files Access Point<br/>mount /mnt/workspace| H
  KBMCP --> GW
  ASMCP --> GW
  GW --> H
  VPC --> H

  App[app.py] --> RH[run_harness]
  RH -->|skills · tools · model<br/>runtimeSessionId · actorId| H

  subgraph Harness["Harness 런타임 microVM"]
    Loop[Strands agent loop]
    Model[Bedrock model]
    Skills[S3/Git skills]
    BuiltIn[shell · file_operations]
    FS["/mnt/workspace S3 Files"]
    Remote[remote_mcp · browser · code · gateway]
    Loop --> Model
    Loop --> Skills
    Loop --> BuiltIn
    Loop --> FS
    Loop --> Remote
  end

  H --> Harness
  RH -->|stream| UI[텍스트 · toolUse · toolResult]
```

| 단계 | 경로 |
|------|------|
| 프로비저닝 | `installer.py` → S3 · skills · S3 Vectors KB · KB + artifact-share MCP + Gateway · VPC · S3 Files · `CreateHarness` → `application/config.json` |
| 호출 | `app.py` → Skill/MCP/모델 선택 → `run_harness` → `invoke_harness` |
| 삭제 | `uninstaller.py` → Harness · S3 Files · Gateway · MCP Runtimes · KB · VPC · IAM 정리 |

---

## 설치 / 실행

```bash
# 1) 인프라 (최초 1회 또는 재설치)
python installer.py

# 2) Streamlit UI
streamlit run application/app.py

# 3) 삭제
python uninstaller.py
```

`application/config.json`은 gitignore됩니다. installer가 `HARNESS_ARN`, `s3_bucket`, VPC·S3 Files, `agentcore_gateway_arn`, `knowledge_base_mcp_*`, `artifact_share_mcp_*` 필드를 채웁니다.

---

## S3 Files + VPC + MCP Gateway 설정

S3 Files 마운트는 **VPC 네트워크 모드**가 필요합니다. `s3_files_vpc.py`가 VPC(public/private + NAT)·S3 Files 파일시스템·Access Point·보안 그룹을 만들고, `installer.py`가 그 결과를 `CreateHarness`의 `environment`에 넣습니다.

Knowledge Base retrieve와 artifact-share는 IAM 인증 AgentCore Runtime MCP를 **공유 AgentCore Gateway**가 프록시합니다 (`remote_mcp`는 Runtime URL에 SigV4를 붙이지 못해 403이 납니다).

### 프로비저닝 흐름 (`installer.py`)

```python
# installer.py main (요약)
s3_bucket_name = create_s3_bucket()          # versioning=Enabled (S3 Files 요구)
upload_skills_to_s3(s3_bucket_name)
knowledge_base_id, data_source_id = create_knowledge_base_with_s3_vectors(...)
knowledge_base_mcp_info = deploy_knowledge_base_mcp(...)
artifact_share_mcp_info = deploy_artifact_share_mcp(..., gateway_info=knowledge_base_mcp_info)
execution_role_arn = create_harness_execution_role(
    knowledge_base_mcp_runtime_arn=...,
    artifact_share_mcp_runtime_arn=...,
    agentcore_gateway_arn=...,
)
provisioner = _s3_files_provisioner()
vpc_info = provisioner.ensure_vpc()
s3_files_info = provisioner.create_s3_files_session_storage(...)
harness_info = create_or_get_harness(
    execution_role_arn,
    s3_files_info=s3_files_info,
    agentcore_gateway_arn=knowledge_base_mcp_info["agentcore_gateway_arn"],
)
# CloudFront 확정 후 ensure_harness_sharing_env + refresh both MCP envs
```

### Knowledge Base + artifact-share MCP (공유 Gateway)

| 구성 요소 | 설명 |
|-----------|------|
| S3 Vectors KB | Bedrock Knowledge Base + vector bucket/index |
| KB MCP Runtime | `MCP/knowledge-base` Docker → ECR → AgentCore Runtime (MCP protocol) |
| artifact-share MCP | `MCP/artifact-share` → 세션 키 `agentcore-sessions/...` → `artifacts/...` CopyObject |
| AgentCore Gateway | AWS_IAM inbound, targets: `knowledge-base`, `artifact-share` |
| UI 라벨 | `knowledge base` / `artifact-share` → 동일 `agentcore_gateway` tool |

`retrieve` / `share_artifact` — `actor_id`는 InvokeHarness systemPrompt에 실린 값을 그대로 전달합니다.

### Harness `environment` (VPC + S3 Files)

```python
# s3_files_vpc.build_harness_runtime_environment
{
    "agentCoreRuntimeEnvironment": {
        "lifecycleConfiguration": {
            "idleRuntimeSessionTimeout": 600,
            "maxLifetime": 14400,
        },
        "networkConfiguration": {
            "networkMode": "VPC",
            "networkModeConfig": {
                "subnets": ["subnet-private-a", "subnet-private-b"],
                "securityGroups": ["sg-harness-runtime"],
            },
        },
        "filesystemConfigurations": [
            {
                "mountPath": "/mnt/workspace",
                "s3FilesAccessPoint": {"accessPointArn": "arn:aws:s3files:..."},
            }
        ],
    }
}
```

`CreateHarness` / `UpdateHarness` 호출 시:

```python
# installer.create_or_get_harness (요약)
environment = s3_files_vpc.build_harness_runtime_environment(s3_files_info)
tools = _default_harness_tools(agentcore_gateway_arn)

agentcore_control_client.create_harness(
    harnessName=harness_name_for_api(project_name),  # '-' → '_'
    executionRoleArn=execution_role_arn,
    # … model, tools …
    environment=environment,
    environmentVariables={
        "LOG_LEVEL": "info",
        "SESSION_STORAGE_DIR": "/mnt/workspace",
        "S3_BUCKET": "...",
        "SHARING_URL": "https://…cloudfront.net",
        "KNOWLEDGE_BASE_ID": "...",
        "DATA_SOURCE_ID": "...",
    },
)
```

### 실행 역할에 필요한 권한 (요지)

| 영역 | 권한 |
|------|------|
| Bedrock | `bedrock:InvokeModel`, `InvokeModelWithResponseStream`, KB retrieve/ingest |
| AgentCore | `bedrock-agentcore:*` (+ Gateway / KB + artifact-share Runtime invoke) |
| Skill S3 | `s3:ListBucket` / `s3:GetObject` on skills bucket |
| **S3 Files** | `s3files:ClientMount`, `ClientWrite`, `ClientRootAccess`, `GetAccessPoint`, `ListMountTargets` |
| **VPC ECR pull** | `ecr:GetAuthorizationToken`, `ecr:BatchGetImage`, `GetDownloadUrlForLayer` on `repository/harness-*` |

VPC 모드에서 managed harness 이미지(`…dkr.ecr…/harness-<region>:latest`)를 못 받으면 `Runtime health check failed`가 납니다. ECR 권한이 필수입니다.

### config.json에 저장되는 S3 Files / Gateway / MCP 관련 키

```json
{
  "vpc_id": "vpc-…",
  "s3_files_file_system_id": "fs-…",
  "s3_files_access_point_arn": "arn:aws:s3files:…",
  "s3_files_mount_path": "/mnt/workspace",
  "agent_runtime_vpc_subnets": ["subnet-…"],
  "agent_runtime_security_groups": ["sg-…"],
  "knowledge_base_id": "…",
  "agentcore_gateway_arn": "arn:aws:bedrock-agentcore:…:gateway/…",
  "knowledge_base_mcp_runtime_arn": "arn:aws:bedrock-agentcore:…:runtime/…",
  "artifact_share_mcp_runtime_arn": "arn:aws:bedrock-agentcore:…:runtime/…",
  "HARNESS_ARN": "arn:aws:bedrock-agentcore:…:harness/…"
}
```

---

## Skill 구조

### 디렉터리 레이아웃

```
skills/
├── docx/                 # Anthropic git skill (이름만으로 git URL 매핑)
│   └── SKILL.md
├── pptx/ pdf/ xlsx/
└── korea-weather/        # 커스텀 → S3 URI로 전달
    ├── SKILL.md
    └── scripts/
        ├── get_weather.py
        └── recall_home_location.py
```

각 스킬은 Anthropic Agent Skills 스펙의 `SKILL.md`(YAML frontmatter + 본문)를 가집니다.

### 발견 (`application/skill.py`)

UI는 프로젝트 루트 `skills/`를 스캔합니다.

```python
# skill.py
PROJECT_ROOT = os.path.dirname(APPLICATION_DIR)
SKILLS_DIR = os.path.join(PROJECT_ROOT, "skills")

ANTHROPIC_GIT_SKILLS = {"docx", "pptx", "pdf", "xlsx"}
ANTHROPIC_SKILLS_GIT_URL = "https://github.com/anthropics/skills"
```

`SkillManager`가 `skills/*/SKILL.md`를 읽어 체크박스 목록을 만듭니다.

### InvokeHarness용 payload (`build_harness_skills`)

선택 이름이 Anthropic 세트의면 **git**, 아니면 **S3** URI를 씁니다.

```python
def build_harness_skills(skill_list: list[str]) -> list[dict]:
    s3_bucket = (utils.load_config() or {}).get("s3_bucket") or ""
    harness_skills = []
    for name in skill_list:
        if name in ANTHROPIC_GIT_SKILLS:
            harness_skills.append({
                "git": {
                    "url": ANTHROPIC_SKILLS_GIT_URL,
                    "path": f"skills/{name}",
                }
            })
        elif s3_bucket:
            harness_skills.append(
                {"s3": {"uri": f"s3://{s3_bucket}/skills/{name}/"}}
            )
        else:
            harness_skills.append({"path": f"skills/{name}"})
    return harness_skills
```

예시 결과:

```python
[
  {"git": {"url": "https://github.com/anthropics/skills", "path": "skills/docx"}},
  {"s3": {"uri": "s3://storage-for-rag-project-…/skills/korea-weather/"}},
]
```

### S3 동기화 (`installer.upload_skills_to_s3`)

로컬 `skills/`를 `s3://{bucket}/skills/`에 **sync**합니다. 로컬 파일을 업로드·덮어쓰고, S3에만 있는 객체는 삭제합니다 (`aws s3 sync --delete`와 동일).

```text
skills/korea-weather/SKILL.md
  → s3://{bucket}/skills/korea-weather/SKILL.md
skills/korea-weather/scripts/get_weather.py
  → s3://{bucket}/skills/korea-weather/scripts/get_weather.py
```

Harness 런타임에서 S3 스킬은 보통 다음 경로에 마운트됩니다.

```text
/home/.agents/skills/s3/korea-weather/scripts/get_weather.py
```

커스텀 스킬의 `SKILL.md`에는 **이 절대 경로**를 안내하세요. `$WORKING_DIR/skills/...`는 Harness S3 마운트에 없습니다.

### 커스텀 스킬 추가 절차

1. `skills/<name>/SKILL.md` (+ `scripts/` 등) 작성  
2. installer 재실행(전체 sync) 또는 `aws s3 sync skills/<name> s3://{bucket}/skills/<name>/`  
3. Streamlit 사이드바 Skill 체크 → 다음 `InvokeHarness`에 `skills`로 전달  

---

## MCP / Tools 구조

### 카탈로그 (`application/mcp_config.py`)

UI 라벨 → Harness `tools` 항목:

```python
HARNESS_MCP_CATALOG = {
    "websearch": {...},
    "aws_documentation": {...},
    "knowledge base": {  # → agentcore_gateway (config.json ARN)
        "type": "agentcore_gateway",
        "name": "knowledge_base",
        ...
    },
    "tavily": {  # → Connections Gateway (tavily-connection)
        "type": "agentcore_gateway",
        "name": "connections",
        ...
    },
    "browser-use": {...},
    "code interpreter": {...},
}
```

`build_harness_tools(selected_labels)`가 위 카탈로그(+ 사용자 정의 JSON)를 합쳐 `tools` 배열을 만듭니다.  
`knowledge base` 선택 시 Gateway ARN은 `application/config.json`의 `agentcore_gateway_arn`에서 채웁니다.

### 사용자 정의 MCP

사이드바 **사용자 설정**에 JSON을 넣으면 `user_defined_mcp.json`에 저장됩니다. 두 형식을 지원합니다.

```json
{
  "mcpServers": {
    "my_search": {
      "url": "https://example.com/mcp",
      "headers": {"Authorization": "Bearer …"}
    }
  }
}
```

또는 Harness 네이티브:

```json
{
  "tools": [
    {
      "type": "remote_mcp",
      "name": "my_search",
      "config": {"remoteMcp": {"url": "https://example.com/mcp"}}
    }
  ]
}
```

### CreateHarness 기본 tools vs Invoke 시 override

`installer`가 Harness를 만들 때 기본 tools(exa, aws_knowledge, browser, code, 그리고 Gateway ARN이 있으면 knowledge_base)를 넣습니다. UI에서 고른 목록은 **호출마다** `InvokeHarness(tools=…)`로 override됩니다.

---

## UI → InvokeHarness 데이터 흐름

```text
app.py (Skill 체크 · MCP 체크 · 모델 selectbox)
   → chat.update(modelName)          # model_id 갱신
   → agentcore_client.run_harness(
         prompt,
         skill_list=[...],
         mcp_servers=[...],
     )
```

```python
# agentcore_client.run_harness (요약)
skills = skill_mod.build_harness_skills(skill_list or [])
tools = mcp_config.build_harness_tools(mcp_servers or [])
model_cfg = chat_mod.harness_model_config()
# 예: {"bedrockModelConfig": {"modelId": "us.anthropic.claude-sonnet-5"}}
# OpenAI Mantle: apiFormat="responses" 포함

invoke_kwargs = {
    "harnessArn": harness_arn,
    "runtimeSessionId": runtime_session_id,
    "actorId": actor_id,
    "model": model_cfg,
    "messages": [{"role": "user", "content": [{"text": prompt}]}],
}
if skills:
    invoke_kwargs["skills"] = skills
if tools:
    invoke_kwargs["tools"] = tools

response = client.invoke_harness(**invoke_kwargs)
```

모델 목록·ID 매핑은 `application/info.py`, 선택 UI는 `application/app.py`입니다.

---

## Harness 기본 구성 (installer)

| 항목 | 설정 |
|------|------|
| **기본 모델** | `global.anthropic.claude-opus-4-7` (호출 시 UI 모델로 override) |
| **systemPrompt** | 한국어 대화형 에이전트 안내 |
| **대화 윈도우** | `sliding_window`, 최근 50 메시지 |
| **한도** | `maxIterations=20`, `maxTokens=50000`, `timeoutSeconds=300` |
| **네트워크** | `VPC` + private subnet + NAT + S3 Files → `/mnt/workspace` |
| **Knowledge Base / 공유** | S3 Vectors + KB MCP + artifact-share MCP + 공유 Gateway |
| **기본 tools** | exa, aws_knowledge, browser, code, knowledge_base(gateway) |
| **Skills** | CreateHarness 시 미설정 → Invoke 시 UI 선택으로 주입 |

---

## 도구 타입 참고

| 도구 타입 | 설명 |
|---|---|
| `remote_mcp` | URL로 원격 MCP 연결 |
| `agentcore_gateway` | Gateway ARN + IAM/OAuth |
| `agentcore_browser` | 관리형 브라우저 |
| `agentcore_code_interpreter` | 샌드박스 코드 실행 |
| `inline_function` | 클라이언트 사이드 / HITL |

내장: `shell`, `file_operations` (제품 기본 제공).

---

## API / 스트리밍

| API | 설명 |
|---|---|
| [`CreateHarness`](https://docs.aws.amazon.com/boto3/latest/reference/services/bedrock-agentcore-control/client/create_harness.html) | 하네스 생성 |
| [`GetHarness`](https://docs.aws.amazon.com/boto3/latest/reference/services/bedrock-agentcore-control/client/get_harness.html) / `UpdateHarness` / `DeleteHarness` / `ListHarnesses` | 관리 |
| [`InvokeHarness`](https://docs.aws.amazon.com/boto3/latest/reference/services/bedrock-agentcore/client/invoke_harness.html) | 에이전트 호출 (스트리밍) |
| [`InvokeAgentRuntimeCommand`](https://docs.aws.amazon.com/boto3/latest/reference/services/bedrock-agentcore/client/invoke_agent_runtime_command.html) | 셸만 실행 |

### 스트림 이벤트

| 이벤트 | 설명 |
|---|---|
| `messageStart` / `messageStop` | 메시지 시작·종료 (`stopReason`) |
| `contentBlockStart` / `Delta` / `Stop` | text · toolUse · toolResult · reasoning |
| `metadata` | 토큰·지연 |
| `runtimeClientError` | 런타임 오류 |

`stopReason`: `end_turn`, `tool_use`, `max_tokens`, `max_iterations_exceeded`, `timeout_exceeded`, …

최소 호출 예시는 `test_invoke_harness.py`를 참고하세요.

---

## 저장소 구조

| 경로 | 역할 |
|---|---|
| `installer.py` | S3 · skills · S3 Vectors KB · KB + artifact-share MCP/Gateway · Tavily connection · VPC · S3 Files · CreateHarness |
| `connections.md` | AgentCore Connections 구조와 `tavily-connection` 설치 방식 |
| `uninstaller.py` | 위 리소스 삭제 및 config 정리 |
| `s3_files_vpc.py` | VPC / S3 Files / harness `environment` 빌더 |
| `MCP/knowledge-base/` | Knowledge Base retrieve MCP (Docker → AgentCore Runtime) |
| `MCP/artifact-share/` | 산출물 공유 MCP (세션 → CloudFront CopyObject) |
| `skills/` | 로컬 스킬 소스 (→ S3 `skills/` 또는 Git) |
| `application/app.py` | Streamlit UI (Skill · MCP · 모델) |
| `application/agentcore_client.py` | `run_harness` / `invoke_harness` 스트림 처리 |
| `application/skill.py` | 스킬 발견 + `build_harness_skills` |
| `application/mcp_config.py` | MCP 카탈로그 + `build_harness_tools` |
| `application/chat.py` / `info.py` | 모델 선택·`harness_model_config` |
| `application/utils.py` | config / favorite_tools 로드 |
| `application/config.json` | 로컬 전용 (gitignore) |
| `test_invoke_harness.py` | CLI 스트리밍 호출 예시 |

```
사용자 → application/app.py
           → skill / mcp_config / chat (선택값 → payload)
           → agentcore_client.run_harness
                 → InvokeHarness (skills · tools · model)
                       → AgentCore Harness (VPC + /mnt/workspace; KB + artifact-share via Gateway)
```

---

## 보안 요약

| 기능 | 설명 |
|---|---|
| 격리 실행 | Firecracker microVM |
| IAM 실행 역할 | Bedrock · ECR · S3 · S3 Files · Gateway/Runtime invoke |
| VPC | private subnet + NAT; S3 Files는 VPC 필수 |
| KB retrieve | Gateway → KB MCP Runtime; `actor_id`로 owner 필터 |
| artifact-share | Gateway → artifact-share MCP; 세션 스토리지 → `artifacts/{actor_id}/` |

호출 측: `bedrock-agentcore:InvokeHarness` (+ 관련 runtime 권한).

---

## 관련 문서

- [connections.md](connections.md)
- [AgentCore Harness 개요](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/harness.html)
- [AgentCore Connections](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/connections.html)
- [Harness 시작하기](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/harness-get-started.html)
- [Harness 모델](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/harness-models.html)
- [Harness 보안 / 실행 역할](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/harness-security.html)
- [AgentCore Observability](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability.html)
- [AgentCore 요금](https://aws.amazon.com/bedrock/agentcore/pricing/)
- [Strands Agents](https://strandsagents.com/)
- [Boto3 CreateHarness](https://docs.aws.amazon.com/boto3/latest/reference/services/bedrock-agentcore-control/client/create_harness.html)
- [Boto3 InvokeHarness](https://docs.aws.amazon.com/boto3/latest/reference/services/bedrock-agentcore/client/invoke_harness.html)
