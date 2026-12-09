<div dir="rtl" align="right">

# خادم MCP GEO (`mcp-geo-server`)

**[English](README.md) | [فارسی](README.fa.md) | [Türkçe](README.tr.md) | [Azərbaycanca](README.az.md) | [العربية](README.ar.md)**

**خادم Model Context Protocol (MCP) يتيح لوكلاء الذكاء الاصطناعي تشغيل محرك [`sage-audit`](https://github.com/tmolavi/sage-audit) لتدقيق السيو التقني وAEO وجاهزية GEO/RAG.**

---

## نظرة عامة

يوفر **`mcp-geo-server`** طبقة بروتوكول MCP قياسية لربط وكلاء الذكاء الاصطناعي (مثل Claude Desktop وCursor وAntigravity) بمحرك التدقيق ثلاثي الركائز `sage-audit` وفحص جاهزية RAG وتوليد ملفات `/llms.txt`.

---

## أدوات MCP الرئيسية

- **التدقيق الشامل (`audit_url`، `audit_html`):** تدقيق متكامل للسيو التقني وAEO وGEO على الروابط الحية أو شيفرة HTML.
- **أدوات الركائز:** `technical_seo`، `aeo_readiness`، `geo_readiness`، `entity_analysis`، `citation_readiness`.
- **الأدوات المساعدة:** `generate_llms_txt` و`get_capabilities` مع تصنيف الأدلة `E0–E5`.

---

## التثبيت والإعداد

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

## نماذج الذكاء الاصطناعي وواجهات API والتكاملات

يعمل الخادم **بشكل حتمي دون مفاتيح API مدفوعة** في فحوصات السيو التقني وJSON-LD و`/llms.txt`. وللتضمين الدلالي الاختياري (`embedding_backend`) يدعم الخيارات المحلية (`BAAI/bge-m3` / Ollama) أو السحابية القياسية. راجع [`docs/MOLAVI-AI-MODEL-API-STANDARD.md`](docs/MOLAVI-AI-MODEL-API-STANDARD.md).

---

## الأمان والترخيص

- **الأمان:** [`SECURITY.md`](SECURITY.md) | **المساهمة:** [`CONTRIBUTING.md`](CONTRIBUTING.md) | **الترخيص:** [MIT](LICENSE)

---

## أبحاث ومقالات ذات صلة على Molavi.pro

- **[MCP GEO Server: ربط التدقيق بجاهزية RAG](https://molavi.pro/ar/notes/mcp-geo-server-rag-readiness)** — كيف يربط الخادم بين السيو التقني وإشارات الكيانات وجاهزية الاسترجاع RAG.
- **[محرك SAGE: بنية ثلاثية لتدقيق SEO وAEO وGEO](https://molavi.pro/ar/notes/sage-audit-three-pillars)** — شرح البنية الثلاثية التي يعتمد عليها `mcp-geo-server`.

</div>
