# Lorenz MCP Install Guide

## 목적

Lorenz MCP 서버를 별도 서버 또는 별도 컨테이너로 실행해 OpenClaw에서 원격 MCP로 연결합니다.

## 요구사항

- Python 3.12+
- 또는 Docker / Docker Compose
- Django backend 접근 URL
- workspace에 바인딩된 `ExtensionApiKey`
- OpenClaw에서 사용할 bearer token

## 환경변수

```dotenv
LORENZ_MCP_SERVER_NAME=lorenz-main
LORENZ_MCP_SERVER_VERSION=0.1.0
LORENZ_MCP_BACKEND_URL=https://api.example.com
LORENZ_MCP_BACKEND_API_KEY=lrz_xxx
LORENZ_MCP_WORKSPACE_ID=123
LORENZ_MCP_AUTH_TOKEN=replace-with-a-long-random-token
LORENZ_MCP_TRANSPORT=http
LORENZ_MCP_HOST=0.0.0.0
LORENZ_MCP_PORT=8081
LORENZ_MCP_REQUEST_TIMEOUT_SECONDS=10
LORENZ_MCP_VERIFY_SSL=true
```

## 로컬 실행

```bash
cd mcp_server
python3 -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
cp .env.example .env
# .env 수정
lorenz-mcp --transport http
```

헬스 체크:

```bash
curl http://127.0.0.1:8081/health
```

## Docker 실행

```bash
cd mcp_server
cp .env.example .env
docker compose up -d --build
```

## 바인딩 검증

startup 시 MCP 서버는 `LORENZ_MCP_WORKSPACE_ID`와 backend API key의 실제 workspace binding이 일치하는지 검증합니다.

즉:

- 잘못된 API key
- 잘못된 workspace id
- backend 접근 실패

중 하나면 서버가 정상 서비스 상태로 올라오지 않습니다.
