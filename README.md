# Knowledge Base Assistant / 知识库助手

> **EN** — RAG knowledge management app: multi-format document upload, semantic search, multi-turn chat, and SSE streaming responses.
> **中文** — 基于 FastAPI + Vue 3 的 RAG 知识管理应用：多格式文档上传、语义搜索、多轮对话与 SSE 流式输出。

## Overview / 项目概览

**EN:** Full-stack application with a FastAPI backend and a Vue 3 frontend. Documents are parsed and chunked, embedded with local TF-IDF (zero download), stored in ChromaDB, and retrieved through a semantic cache and reranker pipeline. Chat responses stream over SSE.

**中文:** FastAPI 后端 + Vue 3 前端的全栈应用。文档解析分块后用本地 TF-IDF 嵌入（零下载）存入 ChromaDB，检索经过语义缓存与重排序；对话通过 SSE 流式输出。

## Stack / 技术栈

| Layer | EN | 中文 |
|---|---|---|
| Backend | FastAPI, SQLAlchemy 2, Alembic, Pydantic 2, ChromaDB, LangChain, PyMuPDF, python-docx | FastAPI、SQLAlchemy 2、Alembic、Pydantic 2、ChromaDB、LangChain、PyMuPDF、python-docx |
| Frontend | Vue 3, Vite 5, TypeScript, Pinia, Vue Router, TailwindCSS 4 | Vue 3、Vite 5、TypeScript、Pinia、Vue Router、TailwindCSS 4 |
| Infra | PostgreSQL (SQLite for local dev), Docker, GitHub Actions | PostgreSQL（本地开发用 SQLite）、Docker、GitHub Actions |

## Features / 功能

- **EN:** JWT auth; knowledge-base CRUD; .txt/.md/.pdf/.docx parsing; full-text + semantic search; multi-turn chat memory; semantic cache (threshold >0.95); cross-encoder reranking; request tracing with trace IDs.
- **中文:** JWT 认证；知识库 CRUD；.txt/.md/.pdf/.docx 解析；全文 + 语义搜索；多轮对话记忆；语义缓存（阈值 >0.95）；cross-encoder 重排序；带 trace ID 的请求链路追踪。

## Architecture / 架构

**EN:** `backend/app/` — `api/v1/` (auth, knowledge, search, chat), `models/` (SQLAlchemy), `schemas/` (Pydantic), `services/` (RAG orchestration, embeddings, vector store, parsers, cache, reranker), `utils/` (logging). Frontend lives in `frontend/src/` (api, components, pages, stores, types).

**中文:** `backend/app/` — `api/v1/`（认证、知识库、搜索、对话）、`models/`（SQLAlchemy）、`schemas/`（Pydantic）、`services/`（RAG 编排、嵌入、向量库、解析、缓存、重排序）、`utils/`（日志）。前端在 `frontend/src/`（api、components、pages、stores、types）。

## Quick start / 快速开始

### Backend / 后端

```bash
cd backend
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

### Frontend / 前端

```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:5173 — `/api` is proxied to port 8000.
打开 http://localhost:5173 —— `/api` 代理到 8000 端口。

Docker: `docker compose up --build` (see `docker-compose.yml`).
Docker：`docker compose up --build`（见 `docker-compose.yml`）。

## Configuration / 配置

**EN:** Copy `backend/.env.example` to `backend/.env` and fill in your own values. All checked-in values are placeholders. Set `DATABASE_URL`, `SECRET_KEY`, and an LLM provider key (`OPENAI_API_KEY` or `DEEPSEEK_API_KEY`) as needed; monitoring DSNs/tokens are optional.

**中文:** 将 `backend/.env.example` 复制为 `backend/.env` 并填入自己的值。仓库内所有值均为占位符。按需设置 `DATABASE_URL`、`SECRET_KEY` 和 LLM 提供商密钥（`OPENAI_API_KEY` 或 `DEEPSEEK_API_KEY`）；监控相关 DSN / token 可选。

## Testing & CI / 测试与 CI

**EN:** `cd backend && pytest -v` (61 test functions across 4 test modules). CI on push/PR to `main` runs Ruff lint, pytest against a PostgreSQL service, and a frontend build with Node 20. See `.github/workflows/ci.yml`.

**中文:** `cd backend && pytest -v`（4 个测试模块共 61 个测试函数）。推送到 `main` 或向其提 PR 时，CI 会运行 Ruff 检查、连接 PostgreSQL 服务执行 pytest，并用 Node 20 构建前端。见 `.github/workflows/ci.yml`。

## Deployment / 部署

**EN:** Pushes to `main` trigger `.github/workflows/deploy.yml`: backend to Render, frontend to Vercel. Secrets are configured in the GitHub repository settings.

**中文:** 推送到 `main` 会触发 `.github/workflows/deploy.yml`：后端部署到 Render，前端部署到 Vercel。密钥在 GitHub 仓库设置中配置。

## Changelog / 更新记录

> **EN:** Append one line per change; keep dates in ISO format. **中文:** 每次变更追加一行，日期使用 ISO 格式。

| Date | Change / 变更 |
|---|---|
| 2026-11-27 | Bilingual README skeleton added / 添加中英双语 README 骨架 |
