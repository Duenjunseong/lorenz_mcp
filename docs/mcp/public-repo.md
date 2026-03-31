# Public Docs Repo Guide

## 추천 배포 방식

현재 private 저장소를 source of truth로 유지하고, MCP 설치/활용 문서만 별도의 public repository로 배포합니다.

이 방식의 장점:

- 내부 코드와 운영 정보는 private에 유지
- 다른 AI나 외부 사용자도 문서와 tool catalog를 확인 가능
- GitHub Free에서도 public repo + Pages 조합으로 배포 가능

## 내보내기 절차

### 1. 빈 public repository 생성

예시 이름:

- `lorenz-mcp-docs`
- `lorenz-ai-docs`

### 2. 현재 private 저장소에서 export 실행

```bash
./scripts/export_public_mcp_docs.sh /path/to/lorenz-mcp-docs
```

생성 결과:

```text
lorenz-mcp-docs/
├── README.md
├── .github/workflows/pages.yml
└── docs/
    ├── .nojekyll
    ├── index.html
    └── mcp/
        ├── index.html
        ├── install.md
        ├── openclaw.md
        ├── deployment.md
        ├── public-repo.md
        └── tool-catalog.json
```

### 3. public repo에 push

```bash
cd /path/to/lorenz-mcp-docs
git init
git add .
git commit -m "Publish Lorenz MCP docs"
git branch -M main
git remote add origin <PUBLIC_REPO_URL>
git push -u origin main
```

### 4. GitHub Pages 활성화

1. `Settings -> Pages`
2. Source를 `GitHub Actions`로 설정

그 후 `main`에 push하면 문서 사이트가 배포됩니다.

## 공개 전 체크리스트

- 실제 서버 주소 대신 예시 도메인만 사용했는지 확인
- 실제 토큰/API key가 없는지 확인
- 내부 IP/호스트명/SSH 정보가 없는지 확인
- workspace 이름이 민감 정보가 아닌지 확인
