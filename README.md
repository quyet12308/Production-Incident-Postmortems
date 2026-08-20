# Technical Portfolio: System Troubleshooting & AI Integration
**Author:** Tran Dang Quyet — *Software Engineer (Backend & AI Integration)*

> *Disclaimer: All incident reports and system architectures in this repository have been sanitized for confidentiality and NDA compliance. Real-world runtime logs, troubleshooting methodologies, and performance metrics have been preserved.*

---

## 📑 TABLE OF CONTENTS

### PART I: REAL-WORLD PRODUCTION INCIDENT POST-MORTEMS
Detailed engineering playbooks and post-mortems from maintaining and rescuing complex production systems:

1.  **[Thumbor CDN — Surgery on a Beating Heart](./01_THUMBOR_CDN_OPTIMIZATION.md)**
    *   *Topic:* Zero-Downtime Image Delivery Optimization & Nginx Cache Architecture.
    *   *Impact:* Resolved 20-30s timeout spikes, achieved **176× warm cache speedup**, and expanded system headroom by 114× on a live legacy CRM.

2.  **[The One Second Traitor — Clock Skew in Distributed Auth](./02_CLOCK_SKEW_JWT_AUTH.md)**
    *   *Topic:* Distributed JWT Authentication Failure & NTP Synchronization Drift.
    *   *Impact:* Identified a 5m01s time drift across microservices exceeding .NET TokenValidation tolerance by 1 second; restored cross-service login stability.

3.  **[Ghost Connections — 900% CPU Load Investigation](./03_DOCKER_GHOST_CONNECTIONS_HIGH_CPU.md)**
    *   *Topic:* Linux Process Model, Go Runtime SIGPIPE, and Docker Daemon Overhead.
    *   *Impact:* Diagnosed orphaned CLI processes causing severe scheduler overhead; dropped CPU usage from **900% to 0.2%** instantly with zero service restarts.

4.  **[Phantom Service — Dynamic SQL & Query Optimization](./04_DATABASE_QUERY_EXISTS_OPTIMIZATION.md)**
    *   *Topic:* SQL Left Join Nullification & Cross-Codebase Routing Discovery.
    *   *Impact:* Corrected multi-branch inventory reporting queries where improper `EXISTS` clauses caused an 86% data loss in pivot tables.

---

### PART II: APPLIED AI & SERVICE INTEGRATION PROJECTS
Practical integration of computer vision and natural language processing models into business workflows:

1.  **End-to-End Speech Recognition (ASR) Pipeline**
    *   *Overview:* Multi-stage speech processing pipeline for call center QA automation.
    *   *Tech & Metrics:* Built with Chunkformer, achieving **90-95% accuracy** on challenging 8kHz audio; integrated K-Means clustering for speaker diarization.

2.  **Computer Vision for Agricultural Disease Diagnosis**
    *   *Overview:* Two-stage computer vision diagnostic system developed for commercial field data.
    *   *Tech & Metrics:* YOLOv8 pre-filtering gate combined with ResNet/EfficientNet classifiers (70-80% field accuracy) and Explainable AI (XAI) for diagnostic verification.

3.  **Multi-Document OCR & Extraction Service**
    *   *Overview:* Automated data extraction for structured (ID cards) and unstructured (business cards) documents.
    *   *Tech & Metrics:* Fine-tuned YOLOv8 text detection with EasyOCR recognition pipeline served via FastAPI and Docker.

---

## 🛠️ CORE ENGINEERING COMPETENCIES

*   **Root-Cause Analysis:** Skilled in log isolation, OS-level profiling (`pidstat`, `/proc`), and reproducing edge-case system failures.
*   **System Resilience:** Designing graceful degradation, multi-tier fallback cascades, and zero-downtime operational procedures.
*   **API & Service Delivery:** Containerizing workloads with Docker, reverse proxying via Nginx, and building REST APIs with Python (FastAPI).