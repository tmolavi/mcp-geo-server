<div dir="rtl" align="right">

# سرور MCP GEO (`mcp-geo-server`)

**[English](README.md) | [فارسی](README.fa.md) | [Türkçe](README.tr.md) | [Azərbaycanca](README.az.md) | [العربية](README.ar.md)**

**سرور استاندارد Model Context Protocol (MCP) برای ارائه موتور ممیزی سئو، AEO و آمادگی GEO/RAG (`sage-audit`) به ایجنت‌های هوش مصنوعی.**

---

## معرفی پروژه و مسئله‌ای که حل می‌کند

ایجنت‌های هوش مصنوعی (مانند Claude Desktop، Cursor و Antigravity) برای ممیزی دقیق صفحات وب از نظر سئو تکنیکال، گراف موجودیت‌ها (JSON-LD) و آمادگی بازیابی RAG به ابزارهای استاندارد و قابل اتکا نیاز دارند. **`mcp-geo-server`** لایه پروتکل MCP را روی هسته [`sage-audit`](https://github.com/tmolavi/sage-audit) پیاده‌سازی می‌کند تا ایجنت‌ها بدون کدنویسی اضافه، ممیزی‌های سه‌ستونه و تولید `/llms.txt` را مستقیماً فراخوانی کنند.

---

## ویژگی‌ها و ابزارهای کلیدی MCP

- **ممیزی کامل (`audit_url`، `audit_html`):** ارزیابی سه‌ستونه سئو تکنیکال، AEO و GEO روی URL زنده یا رشته HTML خام.
- **ابزارهای تخصصی هر ستون:**
  - `technical_seo`: بررسی ساختار هدینگ، canonical و دسترسی خزنده‌های هوش مصنوعی (`GPTBot`، `ClaudeBot`، `PerplexityBot`).
  - `aeo_readiness` و `entity_analysis`: ارزیابی عمق JSON-LD، `sameAs` و چگالی پاسخ مستقیم.
  - `geo_readiness` و `citation_readiness`: شبیه‌سازی چانک‌بندی RAG، چگالی معنایی و شاخص Citation Survival Proxy (CSP).
- **ابزارهای کمکی:** `generate_llms_txt` و `get_capabilities` همراه با طبقه‌بندی شواهد SAGE (`E0` تا `E5`).

---

## نصب، پیکربندی و نمونه استفاده

```bash
# نصب با uv
uv pip install mcp-geo-server
# یا با pip
pip install mcp-geo-server
```

نمونه پیکربندی در کلاینت MCP (مانند Claude Desktop یا Cursor):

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

برای اجرای کلاینت نمونه پایتون:

```bash
python examples/mcp_client_example.py
```

---

## مدل‌های هوش مصنوعی، APIها و یکپارچه‌سازی‌ها

`mcp-geo-server` برای ممیزی سئو تکنیکال، JSON-LD، تولید `/llms.txt` و چانک‌بندی RAG **به‌صورت قطعی و بدون نیاز به کلید API پولی** کار می‌کند. در صورت نیاز به بردارهای معنایی پیشرفته‌تر (`embedding_backend`) می‌توانید از گزینه‌های محلی (`BAAI/bge-m3` / Ollama) یا APIهای ابری استاندارد (`text-embedding-3-small`، Cohere `embed-multilingual-v3.0`) استفاده کنید. جزئیات کامل در [`docs/MOLAVI-AI-MODEL-API-STANDARD.md`](docs/MOLAVI-AI-MODEL-API-STANDARD.md) آمده است.

---

## امنیت، محدودیت‌ها، مشارکت و مجوز

- **امنیت:** تمام کلیدهای اختیاری از متغیرهای محیطی خوانده می‌شوند؛ هیچ کلیدی در کد ذخیره نمی‌شود ([`SECURITY.md`](SECURITY.md)).
- **محدودیت‌ها:** شاخص CSP یک پروکسی تشخیصی است و به معنای تضمین قطعی استناد در موتورهای مولد نیست.
- **مشارکت و مجوز:** راهنمای [`CONTRIBUTING.md`](CONTRIBUTING.md) را مطالعه کنید. منتشرشده تحت مجوز [MIT](LICENSE).

---

## پژوهش‌ها و مقالات مرتبط در Molavi.pro

- **[MCP GEO Server: پیوند ممیزی و آمادگی RAG](https://molavi.pro/fa/notes/mcp-geo-server-rag-readiness)** — بررسی نحوه اتصال ممیزی سئو، سیگنال‌های موجودیت و آمادگی RAG از طریق پروتکل MCP.
- **[SAGE: معماری سه‌ستونه ممیزی سئو، AEO و GEO](https://molavi.pro/fa/notes/sage-audit-three-pillars)** — تشریح معماری هسته ممیزی سه‌ستونه پشتیبان `mcp-geo-server`.

</div>
