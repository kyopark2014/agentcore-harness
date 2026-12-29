# AgentCore Connections

Amazon Bedrock AgentCore Connections는 2026년 11월 29일 공개 프리뷰로 나온 기능입니다. 관리자가 외부 MCP 서비스를 한 번 연결해 두면, 개발자는 자격 증명이나 Gateway를 직접 다루지 않고 그 연결을 AgentCore Harness에 붙일 수 있습니다.

이 문서는 콘솔의 Connections가 실제로 어떤 리소스로 구성되는지, 그리고 이 저장소의 `installer.py`가 `tavily-connection`을 어떻게 만드는지를 정리합니다.

## 결론

Connections는 Harness에 외부 도구를 직접 붙이는 별도 런타임이 아닙니다. 공개 API에도 `Connection`이라는 리소스 타입이나 `CreateConnection` 같은 작업은 없습니다.

콘솔에서 연결을 만들면 AgentCore는 아래 리소스를 준비합니다.

- 계정 기본 Gateway `<account-id>-default-v1` (인바운드 인증 `AWS_IAM`)
- 그 Gateway의 커넥터 타깃 (`mcp.connector`, `connectorId`는 카탈로그 ID)
- AgentCore Identity의 API 키 자격 증명 공급자
- Gateway 서비스 역할

Harness에 Connections를 켜면, 기본 Gateway가 관리하는 연결을 모두 사용합니다. API로 같은 효과를 내려면 Harness `tools`에 기본 Gateway를 `agentcore_gateway` 도구로 넣습니다.

```text
Harness
  └─ tools[].type = agentcore_gateway
       └─ Gateway
            ├─ 콘솔 기본 경로: <account-id>-default-v1
            └─ 이 설치의 경로: agentcore-harness-connections
                 └─ target  tavily-connection
                      ├─ mcp.connector.source.connectorId = tavily
                      └─ API_KEY → Identity credential provider
                           └─ Secrets Manager  tavilyapikey / tavily_api_key
                                └─ Tavily MCP  (Authorization: Bearer <key>)
```

프로젝트 Gateway(`agentcore-harness`)와는 역할이 다릅니다. 프로젝트 Gateway는 Knowledge Base MCP와 artifact-share MCP처럼 이 저장소가 운영하는 Runtime을 묶습니다. Connections 기본 Gateway는 카탈로그 커넥터를 묶습니다.

## 콘솔 동작

관리자 흐름은 다음과 같습니다.

1. AWS가 관리하는 커넥터 카탈로그에서 서비스를 고릅니다.
2. API 키, 공급자 토큰, PAT 같은 공유 자격 증명을 넣습니다. 개발자는 이 값을 보지 않습니다.
3. 연결 Gateway로 기본 Gateway 또는 기존 Gateway를 고릅니다. 기본 Gateway를 고르면 AgentCore가 Gateway와 IAM 역할을 만듭니다.

개발자 흐름은 다음과 같습니다.

1. Harness를 만들거나 편집합니다.
2. Tools에서 Connections를 켭니다.
3. 포함된 연결 표에 기본 Gateway의 연결이 나타납니다.

프리뷰에서 연결을 붙일 수 있는 대상은 AgentCore Harness뿐입니다. 지원 인증은 공유 자격 증명이고, 사용자별 OAuth(3-legged)와 on-behalf-of는 지원하지 않습니다. 연결을 쓰는 모든 에이전트는 그 자격 증명의 소유자로 외부 서비스에 접근합니다.

카탈로그 커넥터는 Atlassian, Bright Data, Exa, Firecrawl, GitHub, Linear, PagerDuty, Parallel, Smartsheet, Stripe, Tavily, Zapier입니다.

## API로 같은 구조를 만드는 방법

Harness API의 도구 타입은 `remote_mcp`, `agentcore_gateway`, `agentcore_browser`, `agentcore_code_interpreter`, `inline_function`입니다. `connection` 타입은 없습니다. `CreateHarness`와 `GetHarness`에도 Connections 전용 필드는 없습니다.

Tavily 연결은 Gateway 커넥터 타깃으로 만듭니다.

1. Secrets Manager 시크릿을 AgentCore Identity API 키 공급자에 연결합니다. 이 저장소는 기존 시크릿 `tavilyapikey`의 `tavily_api_key` 필드를 `EXTERNAL` 소스로 참조합니다.
2. 연결을 올릴 Gateway를 준비합니다. `<account-id>-default-v1`은 `CreateGateway`로 만들 수 없습니다.
3. `CreateGatewayTarget`으로 타깃 이름 `tavily-connection`을 만듭니다.

Tavily 커넥터의 자격 증명 위치는 다음과 같습니다.

| 항목 | 값 |
|---|---|
| Connector ID | `tavily` |
| Credential location | `HEADER` |
| Credential parameter | `Authorization` |
| Prefix | `Bearer` |

커넥터 타깃은 API 키 자격 증명만 받습니다. Gateway 서비스 역할로 제3자 MCP를 호출하지 않으므로 AWS 자격 증명이 Tavily로 전달되지 않습니다. Gateway는 호출마다 Identity에서 키를 읽고, 키는 타깃 설정에 저장되지 않습니다.

도구 이름은 타깃 이름이 접두어가 됩니다. 이번 설치에서 Gateway `tools/list`는 `tavily-connection___tavily_search`, `tavily-connection___tavily_extract`, `tavily-connection___tavily_crawl`, `tavily-connection___tavily_map`, `tavily-connection___tavily_research`를 반환했습니다. 공급자가 도구를 바꾸면 `SynchronizeGatewayTargets`로 목록을 다시 맞춰야 합니다.

## 이 저장소의 설치

`installer.py`는 프로젝트 Gateway를 만든 뒤 `ensure_tavily_connection()`을 호출합니다.

1. `tavilyapikey` 시크릿이 있는지 확인합니다. 키 값은 로그에 남기지 않습니다.
2. 자격 증명 공급자 `tavily-connection`을 만들거나, 이미 있으면 같은 시크릿을 가리키도록 맞춥니다.
3. 기본 Gateway `<account-id>-default-v1`이 있으면 그 Gateway를 사용합니다. `CreateGateway`는 이 이름을 예약된 이름으로 거부하므로, 기본 Gateway가 아직 없으면 `<project>-connections` Gateway를 만듭니다. 콘솔에서 기본 Gateway를 고른 연결과 같은 구성은 커넥터 타깃과 API 키 공급자입니다.
4. Gateway 역할에 `GetWorkloadAccessToken`, `GetResourceApiKey`, 해당 시크릿의 `secretsmanager:GetSecretValue`를 붙입니다.
5. 커넥터 타깃 `tavily-connection`을 만들고 `READY`가 될 때까지 기다립니다.
6. Harness 기본 도구에 그 Gateway를 `connections`라는 `agentcore_gateway` 도구로 넣습니다.

콘솔 Connections 목록은 기본 Gateway의 연결만 보여 줍니다. 기존 Gateway에 붙인 연결은 그 Gateway를 Harness 도구로 연결하면 사용할 수 있습니다.

설치가 끝나면 `application/config.json`에 아래 값이 저장됩니다.

- `connections_gateway_arn`
- `connections_gateway_id`
- `tavily_connection_name`
- `tavily_connection_target_id`
- `tavily_credential_provider_arn`

Streamlit에서 `tavily`를 선택하면 `InvokeHarness`가 이 기본 Gateway를 도구로 넘깁니다. 호출마다 도구 목록을 덮어쓰므로, Harness 기본 도구에만 넣어 두면 UI 호출에서는 빠질 수 있습니다.

`uninstaller.py`는 `tavily-connection` 타깃과 이 설치가 만든 자격 증명 공급자, 설치 전용 Gateway 역할을 지웁니다. 설치가 `<project>-connections` Gateway를 만들었다면 그 Gateway도 지웁니다. 계정 기본 Gateway와 공유 시크릿 `tavilyapikey`는 다른 연결이 쓸 수 있으므로 남겨 둡니다.

## 호출 경로

1. 호출자가 IAM으로 Harness를 호출합니다.
2. Harness 실행 역할이 기본 Gateway를 SigV4로 호출합니다.
3. Gateway가 Identity에서 Tavily API 키를 가져옵니다.
4. Gateway가 Tavily MCP에 `Authorization: Bearer`로 도구 호출을 보냅니다.
5. 결과가 Harness 에이전트로 돌아옵니다.

도구 요청과 인자는 Tavily로 전달됩니다. Tavily의 이용 약관, 속도 제한, 데이터 처리 조건이 그대로 적용됩니다.

## 제한

- Connections는 프리뷰이며 기능과 할당량이 GA 전에 바뀔 수 있습니다.
- 사설 VPC 안의 대상이나 Gateway 단위의 세밀한 제어가 필요하면 Connections 대신 Gateway를 직접 구성합니다.
- `CreateGateway`로는 `<account-id>-default-v1`을 만들 수 없습니다. 기본 Gateway는 콘솔이 첫 연결을 만들 때 생성합니다.
- 프로젝트 Gateway에 커넥터 타깃을 올려도 Tavily를 호출할 수는 있습니다. 다만 콘솔 Connections가 기본으로 보여 주는 목록은 기본 Gateway의 연결입니다.
- 기존 자격 증명 공급자 `mcp_tavily_search`는 다른 배포가 쓰므로 이 설치는 건드리지 않습니다.

## 관련 문서

- [Connect harness agents to external tools with connections](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/connections.html)
- [How connections work](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/connections-how-it-works.html)
- [Supported connectors for connections](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/connections-connectors.html)
- [Third-party MCP server connectors](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-target-connector-mcp-servers.html)
- [Adding a third-party MCP server connector target](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-target-connector-mcp-servers-add.html)
