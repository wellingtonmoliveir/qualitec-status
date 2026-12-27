# Qualitec Status

[![CI](https://github.com/wellingtonmoliveir/qualitec-status/actions/workflows/ci.yml/badge.svg)](https://github.com/wellingtonmoliveir/qualitec-status/actions/workflows/ci.yml)

Aplicação Python simples com rota de saúde, containerizada com Docker
e orquestrada localmente com Docker Compose. Projeto de estudo prático
de DevOps: imagem, container, healthcheck e configuração versionada.
Rodamos 2 vezes e ok
## Como rodar

Pré-requisito: Docker Desktop instalado e em execução.

Suba o serviço com: docker compose up -d --build

Depois acesse http://localhost:8000 para a página principal e
http://localhost:8000/health para a rota de saúde, que responde
{"status": "ok"}.

Para parar e remover o container: docker compose down

## O que tem aqui

- app.py — servidor HTTP usando apenas a biblioteca padrão do Python,
  com rota /health para healthcheck
- Dockerfile — imagem python:3.14-slim, porta 8000 exposta e
  HEALTHCHECK testando a rota /health a cada 30 segundos
- compose.yaml — serviço com build, porta publicada e
  restart: unless-stopped
- .dockerignore — mantém o contexto de build enxuto

## Conceitos praticados

- Diferença entre imagem, container e volume
- Healthcheck de container
- Publicação de portas (8000:8000)
- Configuração reproduzível e versionada com Docker Compose
