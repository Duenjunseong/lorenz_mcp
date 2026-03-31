# Lorenz MCP Deployment Guide

## 권장 구조

```text
internet
  -> reverse proxy (https)
  -> lorenz-mcp container :8081
  -> django api server
```

## Docker Compose

```bash
cd mcp_server
cp .env.example .env
docker compose up -d --build
```

## 문서 공개

private source repository를 그대로 Pages에 올리기보다,
`docs/mcp/public-repo.md`에 정리된 방식대로 별도 public docs-only repository로 내보내는 쪽을 권장합니다.

## 환경설정 원칙

- workspace당 별도 배포
- `LORENZ_MCP_AUTH_TOKEN`과 Django `ExtensionApiKey`는 별개로 관리
- 운영에서는 `LORENZ_MCP_VERIFY_SSL=true`

## Reverse Proxy 체크

- `/mcp` 경로를 MCP 서버로 프록시
- `/health`는 내부 점검용 또는 최소 공개
- `proxy_read_timeout`을 너무 짧게 두지 않기
- 필요 시 IP allowlist 또는 rate limiting 적용

## 운영 점검 명령

```bash
docker compose ps
docker compose logs -f lorenz-mcp
curl -i http://127.0.0.1:8081/health
```

## 장애 포인트

### startup 실패

- backend URL 오타
- backend TLS 문제
- API key와 workspace binding 불일치

### 401/403

- OpenClaw bearer token 불일치
- Django `ExtensionApiKey` 비활성 또는 잘못된 키

### tool 호출 실패

- backend endpoint 권한 문제
- workspace에 실제 데이터 없음
- endpoint 응답 형식 변경
