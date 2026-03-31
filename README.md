# Lorenz MCP Docs

Public documentation site for Lorenz MCP installation and OpenClaw usage.

## Deploy

1. Push this repository to GitHub as a public repository.
2. In GitHub, open `Settings -> Pages`.
3. Set the source to `GitHub Actions`.
4. Push changes to `main`.

The site will publish from `docs/` using the bundled Pages workflow.

## Included Content

- MCP installation guide
- OpenClaw remote connection guide
- Deployment guide
- Machine-readable tool catalog JSON

## Source Of Truth

This repo is intended to be generated from the private Lorenz codebase via the
`scripts/export_public_mcp_docs.sh` script.
