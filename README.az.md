# MCP GEO Server (`mcp-geo-server`)

**[English](README.md) | [فارسی](README.fa.md) | [Türkçe](README.tr.md) | [Azərbaycanca](README.az.md) | [العربية](README.ar.md)**

**`sage-audit` (Texniki SEO, Entity AEO, GEO və RAG Hazırlığı) mühərrikini AI agentlərinə təqdim edən Model Context Protocol (MCP) serveri.**

---

## Layihə İcmalı

**`mcp-geo-server`** AI agentlərinə (Claude Desktop, Cursor, Antigravity) [`sage-audit`](https://github.com/tmolavi/sage-audit) mühərriki vasitəsilə texniki SEO, JSON-LD varlıq qrafiki və GEO/RAG hazırlıq auditlərini standart MCP JSON-RPC protokolu ilə icra etməyə imkan verir.

---

## Əsas MCP Alətləri

- **Tam Audit (`audit_url`, `audit_html`):** Canlı URL və ya xam HTML üzərində 3 sütunlu SEO, AEO və GEO auditi.
- **Sütun Alətləri:** `technical_seo`, `aeo_readiness`, `geo_readiness`, `entity_analysis`, `citation_readiness`.
- **Köməkçi Alətlər:** `generate_llms_txt` və `get_capabilities` (SAGE E0–E5 sübut taksonomiyası ilə).

---

## Quraşdırma və İstifadə

```bash
uv pip install mcp-geo-server
```

```json
{
  "mcpServers": {
    "mcp-geo-server": {
      "command": "uvx",
      "args": ["mcp-geo-server"]
    }
  }
}
```

---

## Süni İntellekt Modelləri, API-lər və İnteqrasiyalar

`mcp-geo-server` əsas auditlər üçün **ödənişli API açarı olmadan deterministik** işləyir. İstəyə bağlı vektor embedding (`embedding_backend`) üçün lokal (`BAAI/bge-m3`, Ollama) və ya bulud API-ləri (OpenAI, Cohere, Gemini) dəstəklənir. Ətraflı: [`docs/MOLAVI-AI-MODEL-API-STANDARD.md`](docs/MOLAVI-AI-MODEL-API-STANDARD.md).

---

## Təhlükəsizlik, Məhdudiyyətlər, Töhfə və Lisenziya

- **Təhlükəsizlik:** [`SECURITY.md`](SECURITY.md) | **Töhfə:** [`CONTRIBUTING.md`](CONTRIBUTING.md) | **Lisenziya:** [MIT](LICENSE)

---

## Əlaqəli Tədqiqatlar və Məqalələr (Molavi.pro)

- **[MCP GEO Server: audit və RAG hazırlığını birləşdirmək](https://molavi.pro/az/notes/mcp-geo-server-rag-readiness)** — MCP protokolu üzərindən SEO, varlıq siqnalları və RAG hazırlığının birləşdirilməsi.
- **[SAGE: SEO, AEO və GEO audit arxitekturası](https://molavi.pro/az/notes/sage-audit-three-pillars)** — `mcp-geo-server` arxasındakı üç sütunlu audit arxitekturası.
