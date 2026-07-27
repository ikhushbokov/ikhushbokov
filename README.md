### Hi, I'm Islom 👋

CS undergrad at **INHA University in Tashkent**, working as an ML and backend engineer alongside my degree — mostly where models meet production: fine-tuning and serving LLMs, computer vision on edge hardware, and the FastAPI/PostgreSQL backends around them.

**Some of my work**

- Built an end-to-end fine-tuning pipeline for 30B–35B parameter MoE models, served with vLLM at ~170 tok/s on a single GPU. Caught a silent FP8 quantization failure that cost 40+ benchmark points before it reached production.
- Assembled a 500K+ row EN/RU/UZ training corpus from 18+ sources, plus a Latin↔Cyrillic engine for Uzbek validated at 99.8%+ accuracy.
- Trained a YOLOv8 defect detector to 95% mAP and deployed it on edge hardware with RTSP streaming and live counting.
- Integrated 360° camera hardware into a Flutter capture app for 3D site scanning, and reworked the upload path so edge devices send large scans straight to the cloud instead of through the phone.
- Shipped multi-tenant SaaS and analytics backends on async FastAPI, PostgreSQL, and Redis.

**Projects**

- **[Expense AI](https://github.com/ikhushbokov/expense-tracker)** — a Telegram bot I use daily to track expenses in plain language. An LLM maps each message to 14 validated intents, with receipt OCR and an offline dashboard. 90 pytest tests.
- A logistics tracker and a multilingual AI sales-bot platform live in private repos — happy to walk through either.

**Stack** — PyTorch · vLLM · YOLOv8 · Python · FastAPI · PostgreSQL · Redis · Docker · Next.js · Flutter

[Email](mailto:ikhushbokov@gmail.com) · [LinkedIn](https://linkedin.com/in/islom-khushbokov-44ba44265) · English / Russian / Uzbek
