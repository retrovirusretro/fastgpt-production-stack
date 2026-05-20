# FastGPT Production Stack

> **FastGPT with Nginx reverse proxy, SSL, Qdrant vector search, and Ollama — production-ready.**
> The missing English guide for deploying FastGPT beyond localhost.

FastGPT has great Docker Compose documentation in Chinese. This guide fills the gap:
production deployment with real domain, SSL certificate, Nginx, monitoring, and backup strategy.

⚠️ **License reminder:** FastGPT's license prohibits reselling it as a SaaS service. Use it for your own team or as a backend component. See [license details](docs/license.md).

---

## What's Included

| Component | Purpose |
|-----------|---------|
| FastGPT | RAG platform + visual workflow builder |
| MongoDB | Conversation + dataset storage |
| Nginx | Reverse proxy + SSL termination |
| Ollama | Local LLM inference (no API key needed) |
| Qdrant | Vector database for semantic search |
| Redis | Session cache |

---

## Quickstart (Local)

```bash
git clone https://github.com/retrovirusretro/fastgpt-production-stack
cd fastgpt-production-stack
cp .env.example .env
docker compose up -d
```

Open http://localhost:3000 | Default: `root / 1234`

---

## Quickstart (Production with SSL)

```bash
# 1. Point your domain DNS → server IP
# 2. Clone on your server
git clone https://github.com/retrovirusretro/fastgpt-production-stack
cd fastgpt-production-stack
cp .env.example .env

# 3. Edit .env — set your domain and passwords
nano .env

# 4. Get SSL certificate
certbot certonly --standalone -d fastgpt.yourdomain.com

# 5. Start
docker compose -f docker-compose.production.yml up -d
```

---

## Connecting Ollama

FastGPT uses the OpenAI-compatible API. Ollama provides this at `/v1`.

In `.env`:
```env
OPENAI_BASE_URL=http://ollama:11434/v1
OPENAI_API_KEY=ollama
```

In FastGPT UI → Settings → AI Models → Add:
- Model name: `llama3`
- Price: 0 (free, local)

---

## QA-Pair Extraction (FastGPT's Best Feature)

FastGPT can use an LLM to auto-generate Q&A pairs from your documents.
This dramatically improves retrieval quality over naive chunking.

Enable it: Dataset → Upload → Processing Mode → **QA Split**

The LLM reads your document and generates:
```
Q: What is the return policy?
A: Items can be returned within 30 days of purchase with original receipt.
```

These pairs are what gets retrieved — question matches question — much more accurate.

---

## Qdrant Integration

FastGPT supports Qdrant as a vector database.

In `.env`:
```env
# If using existing agent-stack Qdrant:
QDRANT_URL=http://qdrant:6333
# If standalone:
QDRANT_URL=http://fastgpt-qdrant:6333
```

FastGPT creates collections automatically per dataset.

---

## Production Checklist

- [ ] Domain DNS pointing to server
- [ ] SSL certificate obtained (Let's Encrypt)
- [ ] All default passwords changed in `.env`
- [ ] Nginx config updated with your domain
- [ ] MongoDB backup scheduled (see `docs/backup.md`)
- [ ] `DOMAIN` in `.env` set to your domain

---

## File Structure

```
fastgpt-production-stack/
├── docker-compose.yml              ← Local development
├── docker-compose.production.yml   ← Production with Nginx + SSL
├── .env.example
├── nginx/
│   └── fastgpt.conf               ← Nginx config (edit your domain)
├── docs/
│   ├── ollama-setup.md
│   ├── qdrant-integration.md
│   ├── backup.md
│   └── license.md
└── scripts/
    └── backup-mongodb.sh
```
