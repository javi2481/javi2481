# Hi, I'm Javier Berrone

**Applied AI Engineer · Forward Deployed Engineer**
Document AI, OCR & computer vision · LLM agents, RAG and integrations · Argentina (UTC-3), open to remote

I build applied systems for documents and vision: spatial OCR, detector orchestration and structured extraction. The model orchestrates; deterministic code decides.

Before AI, I spent **16 years at a pharmaceutical distributor in Argentina**, in purchasing, sales and operations (SKUs, lots, invoices, pharmacy channel). I know how to sit with the people who run the process, find the real problem and make the fix stick. That is what I bring to every deployment.

**Site:** [javi2481.github.io](https://javi2481.github.io/) · **LinkedIn:** [javier-berrone](https://www.linkedin.com/in/javier-berrone/) · **Email:** javier@datafluxit.com

---

## Featured

| Project | What it does | Stack |
|---|---|---|
| [**LexOCR**](https://github.com/javi2481/LexOCR) | OCR with PP-OCRv6 and editable spatial boxes; exports JSON, Markdown, CSV and annotated PNG | FastAPI · React/TypeScript |
| [**claimprint**](https://github.com/javi2481/claimprint) | Claims intelligence kernel. Shipped instance: BYMA financial statements. Typed claims are the source of truth; RAG chat is optional | Python · RAG |
| [**SupplyMate**](https://github.com/javi2481/SupplyMate) | Conversational replenishment over a structured catalog. The LLM interprets; Python owns the order quantity. Goldens in CI | Python · LLM tools · CI |
| [**Timonel**](https://github.com/javi2481/timonel) | PaddleX detectors (objects, faces, pose, vehicles) over a single photo. Toggle layers and see what each adds | Docker · FastAPI |
| [**Amanuense**](https://github.com/javi2481/Amanuense) | PDF or image to Markdown with VLMs via Hugging Face Inference Providers, with A/B comparison | Python · Hugging Face |

## Evidence: measured, not claimed

| What | Result | Repo |
|---|---|---|
| Hybrid RAG (BM25 + Pinecone Serverless) over the FastAPI docs, evaluated on a golden set | **Recall@5 = 1.00 · Precision@5 = 0.84**, metrics under test in CI | [pre-entrega-4-rag-pinecone](https://github.com/javi2481/pre-entrega-4-rag-pinecone) |
| Spanish RAG over Latin American literature, two chunking strategies compared with hit@k | Without RAG: 6/10 correct and 3 invented facts. **With RAG: 9/10 correct, 0 invented** | [rag-literatura-latinoamericana](https://github.com/javi2481/rag-literatura-latinoamericana) |
| YOLO11 fine-tuned on a custom class not in COCO (dataset built and annotated in Roboflow) | **mAP@50-95 = 0.698** on validation (best of two configurations) | [detector-gorras-yolo11](https://github.com/javi2481/detector-gorras-yolo11) |
| Conversational replenishment with deterministic order quantities | pytest goldens / evals in CI, no live LLM needed | [SupplyMate](https://github.com/javi2481/SupplyMate) |
| Validated structured extraction from raw technical text | Pydantic schemas with `with_structured_output` and retries | [pre-entrega-2-extraccion-entidades](https://github.com/javi2481/pre-entrega-2-extraccion-entidades) |

## How I work

1. **Discovery:** map the real workflow and the documents behind it with the people who run it.
2. **Structured output first:** typed schemas, validation and business rules in code.
3. **Measure:** golden sets and field-level checks before calling anything "done".
4. **Ship and integrate:** Docker + API, or n8n flows into CRMs, ERPs, spreadsheets and WhatsApp.
5. **Hand over:** docs and a team that can run it without me.

## Skills

- **AI:** LLM apps, structured outputs, tool calling, RAG, agents (LangChain, LangGraph), MCP, vector databases, evals
- **Vision & documents:** OCR (PaddleOCR / PP-OCRv6), PaddleX detectors, YOLO fine-tuning, vision-language models
- **Engineering:** Python, TypeScript, FastAPI, React, Docker, CI, SQL, MongoDB
- **Automation & data:** n8n, Power BI, ML / NLP fundamentals

## Education

- [Tecnicatura Superior en Ciencia de Datos e Inteligencia Artificial](https://www.istea.edu.ar/tecnicatura-superior-en-ciencias-de-datos), **ISTEA** (official degree, Argentina). Expected graduation: **December 2026**.
- In progress at Coderhouse: [**AI Engineering**](https://www.coderhouse.com/ar/cursos/ai-engineering) (ends December 2026) and [**Forward Deployed Engineer**](https://www.coderhouse.com/ar/cursos/forward-deployed-engineer) (ends January 2027).

**Languages:** Spanish (native) · English (B2)

---

## Español

**Applied AI Engineer · Forward Deployed Engineer.** OCR espacial, orquestación de detectores y extracción estructurada: el modelo orquesta, el código decide. 16 años en una distribuidora de medicamentos, en compras, ventas y operaciones (SKU, lotes, facturas, canal farmacias), así que sé relevar el problema con quien lo vive y hacer que la solución se use. ISTEA, egreso diciembre 2026; AI Engineering y Forward Deployed Engineer en Coderhouse, en curso. Abierto a trabajo remoto o por proyecto.

Sitio: [javi2481.github.io](https://javi2481.github.io/)
