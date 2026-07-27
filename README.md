### Hi, I'm Islom 👋

I'm a computer science undergrad at **INHA University in Tashkent**, working as an ML and backend engineer alongside my degree. Most of what I do sits where models meet production systems — fine-tuning and serving LLMs, training computer-vision models for edge hardware, and writing the FastAPI/PostgreSQL backends that carry them.

Right now I'm at **Frame Media / Zamonlabs**, where I own the LLM fine-tuning pipeline end to end — data curation, training, evaluation, quantization, deployment — and build the backend services around it. I also work remotely with **MindSet / Provision 360** on 360° camera capture and edge devices for 3D construction-site scanning.

---

#### Some things I've worked on

- **LLM fine-tuning.** Built a full pipeline for 30B–35B parameter MoE models and deployed it with vLLM at ~170 tok/s on a single GPU. Along the way I caught a silent FP8 quantization failure that had dropped benchmark scores by 40+ points, and shipped a verified full-precision release instead.
- **Training data at scale.** Assembled a 500K+ row multilingual corpus (English / Russian / Uzbek) from 18+ sources with SHA-256-verified reproducibility, plus a Latin↔Cyrillic conversion engine for Uzbek validated at 99.8%+ accuracy.
- **Computer vision on edge hardware.** A YOLOv8 defect detector for a chocolate production line at 95% mAP, deployed with RTSP streaming and a line-crossing counter for live QC. Also a YOLOv8 + InsightFace visitor counter using pgvector face-embedding deduplication to separate new from returning visitors across stores.
- **Production backends.** Multi-tenant SaaS on async FastAPI, PostgreSQL, and Redis; analytics backends with JWT/RBAC, PII masking, and async telemetry — including the backend behind a bank's trilingual voice-IVR pilot.

#### Projects

- **[Expense AI](https://github.com/ikhushbokov/expense-tracker)** — a Telegram bot I use daily to track expenses in plain language. An LLM classifies each message into 14 Pydantic-validated intents, with receipt OCR, an offline HTML dashboard, and a retry queue for when the model is unreachable. 90 pytest tests.
- **Komir TG Dashboard** *(private)* — replaced a manual Excel workflow for coal-hauling trip tracking. Telegram bot plus a web dashboard over a shared PostgreSQL service layer, with frozen historical pricing, role-based visibility, an append-only audit log, and idempotent imports.
- **LinkedAI** *(private, built at OnVision)* — multi-tenant platform giving businesses AI sales and support bots on Telegram and Instagram, answering in Uzbek, Russian, or English. Shipped to production.

Most of my recent work lives in private repos — happy to walk through any of it.

#### Stack

**ML** · PyTorch · vLLM · LoRA fine-tuning · NVIDIA NeMo · YOLOv8 · InsightFace · ByteTrack · TensorRT · OpenCV · pgvector
**Backend** · Python · FastAPI · Django/DRF · PostgreSQL · SQLAlchemy · Alembic · Redis/arq
**Frontend & mobile** · Vue.js · Next.js · Flutter
**Infra** · Docker · GitHub Actions · Nginx · Balena.io · Prometheus/Grafana

#### Elsewhere

[Email](mailto:ikhushbokov@gmail.com) · [LinkedIn](https://linkedin.com/in/islom-khushbokov-44ba44265)

<sub>English · Russian · Uzbek — based in Tashkent, Uzbekistan.</sub>
