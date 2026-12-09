# MCP GEO Server (`mcp-geo-server`)

**[English](README.md) | [فارسی](README.fa.md) | [Türkçe](README.tr.md) | [Azərbaycanca](README.az.md) | [العربية](README.ar.md)**

**`sage-audit` (Technical SEO, Entity AEO, GEO & RAG Readiness) motorunu yapay zeka ajanlarına açan Model Context Protocol (MCP) sunucusu.**

---

## Proje Özeti ve Çözdüğü Sorun

Yapay zeka ajanlarının (Claude Desktop, Cursor, Antigravity) web sayfalarını teknik SEO, JSON-LD varlık grafikleri ve RAG hazırlığı açısından standart bir arayüzle denetleyebilmesi gerekir. **`mcp-geo-server`**, [`sage-audit`](https://github.com/tmolavi/sage-audit) çekirdeğini ince bir MCP JSON-RPC katmanı üzerinden sunar.

---

## Temel MCP Araçları

- **Tam Denetim (`audit_url`, `audit_html`):** Canlı URL veya ham HTML üzerinde 3 sütunlu SEO, AEO ve GEO denetimi.
- **Sütun Araçları:** `technical_seo`, `aeo_readiness`, `geo_readiness`, `entity_analysis`, `citation_readiness`.
- **Yardımcılar:** `generate_llms_txt` ve `get_capabilities` (SAGE E0–E5 kanıt taksonomisi ile).

---

## Kurulum ve Yapılandırma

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

## Yapay Zeka Modelleri, API'ler ve Entegrasyonlar

`mcp-geo-server` teknik SEO, JSON-LD ve `/llms.txt` denetimleri için **ücretli API anahtarı olmadan deterministik** çalışır. İsteğe bağlı vektör gömme (`embedding_backend`) için yerel (`BAAI/bge-m3`, Ollama) veya OpenAI/Cohere/Gemini API'leri kullanılabilir. Bkz: [`docs/MOLAVI-AI-MODEL-API-STANDARD.md`](docs/MOLAVI-AI-MODEL-API-STANDARD.md).

---

## Güvenlik, Sınırlamalar, Katkı ve Lisans

- **Güvenlik:** [`SECURITY.md`](SECURITY.md) | **Katkı:** [`CONTRIBUTING.md`](CONTRIBUTING.md) | **Lisans:** [MIT](LICENSE)
- **Sınırlama:** CSP metriği tanısal bir göstergedir; yapay zeka atıf garantisi vermez.

---

## İlgili Araştırmalar ve Makaleler (Molavi.pro)

- **[MCP GEO Server: Denetim ve RAG Hazırlığını Bağlamak](https://molavi.pro/tr/notes/mcp-geo-server-rag-readiness)** — MCP üzerinden teknik SEO, varlık sinyalleri ve RAG hazırlığının nasıl birleştirildiğini anlatır.
- **[SAGE Audit Engine: SEO, AEO ve GEO İçin Üç Sütunlu Mimari](https://molavi.pro/tr/notes/sage-audit-three-pillars)** — `mcp-geo-server` arkasındaki üç sütunlu denetim mimarisi.
