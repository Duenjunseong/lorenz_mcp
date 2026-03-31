# OpenClaw Remote Setup

## 원격 MCP 등록

OpenClaw 서버에서 아래처럼 등록합니다.

```bash
openclaw mcp set lorenz '{
  "url": "https://mcp.example.com/mcp",
  "headers": {
    "Authorization": "Bearer REPLACE_WITH_LORENZ_MCP_AUTH_TOKEN"
  }
}'
```

## 확인

```bash
openclaw mcp list
openclaw mcp show lorenz
```

## 제거

```bash
openclaw mcp unset lorenz
```

## 권장 운영 방식

- `lorenz-main` 같은 이름으로 workspace별 등록
- workspace가 다르면 URL 또는 token도 분리
- 여러 workspace를 하나의 token으로 묶지 않기

예시:

```bash
openclaw mcp set lorenz-main '{
  "url": "https://mcp-main.example.com/mcp",
  "headers": {"Authorization": "Bearer TOKEN_MAIN"}
}'

openclaw mcp set lorenz-b2b '{
  "url": "https://mcp-b2b.example.com/mcp",
  "headers": {"Authorization": "Bearer TOKEN_B2B"}
}'
```

## 첫 연결 후 권장 확인

첫 호출은 `get_workspace_context`를 권장합니다.

확인 포인트:

- `workspace_id`
- `configured_workspace_id`
- `workspace_name`
- `workspace_match`
