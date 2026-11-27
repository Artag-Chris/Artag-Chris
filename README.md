<div align="center">
  <a href="https://www.artagdev.com.co">
    <img src="./assets/hero-kinetic.svg" width="100%" alt="Christian Henao (Artag) — AI Engineer &amp; Full-Stack Systems Architect" />
  </a>
</div>

<br />

<div align="center">
  <a href="https://www.artagdev.com.co">
    <img src="https://img.shields.io/badge/PORTFOLIO-ARTAGDEV.COM.CO-00E599?style=for-the-badge&amp;labelColor=0B0C0E&amp;logoColor=00E599" alt="Portfolio" />
  </a>
  <a href="https://www.artagdev.com.co/labs">
    <img src="https://img.shields.io/badge/ENGINEERING_LAB-%2FLABS-00E599?style=for-the-badge&amp;labelColor=121418" alt="Engineering Lab" />
  </a>
  <a href="https://www.linkedin.com/in/artag/">
    <img src="https://img.shields.io/badge/LINKEDIN-%2FIN%2FARTAG-F3F4F6?style=for-the-badge&amp;labelColor=121418&amp;logo=linkedin&amp;logoColor=00E599" alt="LinkedIn" />
  </a>
  <a href="https://www.youtube.com/@Artag888">
    <img src="https://img.shields.io/badge/YOUTUBE-%40ARTAG888-F3F4F6?style=for-the-badge&amp;labelColor=121418&amp;logo=youtube&amp;logoColor=EF4444" alt="YouTube" />
  </a>
  <a href="mailto:info@artagdev.com.co">
    <img src="https://img.shields.io/badge/CONTACT-INFO%40ARTAGDEV.COM.CO-F59E0B?style=for-the-badge&amp;labelColor=121418&amp;logo=protonmail&amp;logoColor=F59E0B" alt="Email" />
  </a>
</div>

---

### `01 // ENGINEERING PROFILE`

I am **Christian Henao (`Artag`)**, an **AI Engineer & Full-Stack Systems Architect** based in Pereira, Colombia. Currently building enterprise platforms, payment & regulatory gateways, and distributed services at **[Finova SAS](https://finova.com.co)** while architecting applied AI systems at **[artagdev.com.co](https://www.artagdev.com.co)**.

My focus is turning LLMs from fragile demos into **auditable, cost-controlled production infrastructure**:

- **Multi-Tenant RAG & Grounded Agents:** Hybrid vector + structured retrieval on **PostgreSQL 16 + `pgvector` (HNSW)** isolated per tenant via Row-Level Security (`RLS`) and typed **Zod** tool contracts—models never query or mutate databases directly.
- **Cost as an Architectural Invariant:** Multi-layer caching (**Provider Prompt Cache → Redis Exact Cache → `pgvector` Semantic Cache `>= 0.92`**) and deterministic pre-filters that cut token spend by **~30%** in live workloads without degrading factual accuracy.
- **Event-Driven Harnesses:** Hexagonal (`Ports & Adapters`) backends powered by **NestJS 11**, **Rust** stateless workers, **Redis Streams**, and **BullMQ**, paired with **Next.js 15** human-in-the-loop operator consoles.
- **Collaboration:** Open to **remote AI Engineer, Senior Backend, and Full-Stack Architecture roles** as well as high-impact technical collaborations across the Americas and Europe.

---

### `02 // PRODUCTION AI ECOSYSTEM & CASE STUDIES`

Four applied-AI systems sharing a unified hexagonal architecture, multi-provider LLM routing, and a centralized **Next.js** operator console ([`proyectxdashboard`](https://github.com/Artag-Chris/proyectxdashboard)):

<table>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/Artag-Chris/atiende"><code>AI-01</code> · Atiende — Multi-Channel RAG Agent</a></h4>
      <p>
        <img src="https://img.shields.io/badge/STATUS-LIVE_·_3_CHANNELS-00E599?style=flat-square&amp;labelColor=0B0C0E" alt="Live" />
        <img src="https://img.shields.io/badge/TESTS-295%2B_SPECS-4A5162?style=flat-square&amp;labelColor=0B0C0E" alt="Tests" />
      </p>
      <p>24/7 conversational commerce &amp; support agent across <strong>WhatsApp Business API, Instagram DM, and Facebook Messenger</strong>.</p>
      <ul>
        <li><strong>Grounded Catalog RAG:</strong> Hybrid <code>pgvector</code> search eliminates price hallucinations; conversational order creation end-to-end.</li>
        <li><strong>~30% LLM Cost Savings:</strong> 3-tier prompt + exact + semantic cache with catalog-version invalidation.</li>
        <li><strong>Security &amp; HITL:</strong> AES-256-GCM per-tenant credential encryption and automatic human escalation to a unified inbox.</li>
      </ul>
      <p><sub><code>NestJS 11</code> · <code>TypeScript</code> · <code>PostgreSQL 16 + pgvector</code> · <code>BullMQ</code> · <code>Groq / Claude / OpenAI / Gemini</code></sub></p>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/Artag-Chris/CV-Harness"><code>AI-02</code> · CV-Harness — Event-Driven Career &amp; ATS Engine</a></h4>
      <p>
        <img src="https://img.shields.io/badge/PIPELINE-RUST_%2B_REDIS_STREAMS-F59E0B?style=flat-square&amp;labelColor=0B0C0E" alt="Pipeline" />
        <img src="https://img.shields.io/badge/MATCH-HYBRID_VECTOR_%2B_LLM-4A5162?style=flat-square&amp;labelColor=0B0C0E" alt="Match" />
      </p>
      <p>Autonomous event pipeline that ingests job boards, evaluates role fit against your real profile, scores ATS alignment, and compiles tailored PDFs.</p>
      <ul>
        <li><strong>Polyglot Ingestion:</strong> Stateless <strong>Rust</strong> scraper worker streaming into NestJS normalizers via <code>Redis Streams (XADD)</code>.</li>
        <li><strong>Hybrid Scoring:</strong> Combines structured LLM extraction with <code>pgvector</code> semantic similarity and reproducible ATS scoring.</li>
        <li><strong>Fault-Isolated Stages:</strong> Every phase runs on independent BullMQ queues—provider hiccups never block ingestion.</li>
      </ul>
      <p><sub><code>Rust</code> · <code>NestJS 11</code> · <code>Redis Streams + BullMQ</code> · <code>PostgreSQL + pgvector</code> · <code>Prisma 6</code> · <code>Next.js</code></sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/Artag-Chris/social-harness"><code>AI-03</code> · Social-Harness — Signal &amp; Growth Intelligence</a></h4>
      <p>
        <img src="https://img.shields.io/badge/DESIGN-HUMAN_IN_THE_LOOP-00E599?style=flat-square&amp;labelColor=0B0C0E" alt="HITL" />
        <img src="https://img.shields.io/badge/COST-STRICT_BUDGET_GUARD-4A5162?style=flat-square&amp;labelColor=0B0C0E" alt="Budget" />
      </p>
      <p>Multi-profile content intelligence harness for <strong>Instagram, TikTok, YouTube, and LinkedIn</strong> driven by measurable audience signals.</p>
      <ul>
        <li><strong>5-Source Signal Pipeline:</strong> YouTube Data API, Google Trends, RSS/News, custom CSS scrapers, and manual signal injection.</li>
        <li><strong>Budget-First Inference:</strong> Deterministic zero-cost pre-filtering → single batched LLM pass per profile with hard token caps.</li>
        <li><strong>Explicit Control:</strong> Generates explainable hooks, calendars, and drafts—never auto-posts without human sign-off.</li>
      </ul>
      <p><sub><code>TypeScript</code> · <code>NestJS 11</code> · <code>BullMQ</code> · <code>PostgreSQL</code> · <code>Multi-Source Collectors</code></sub></p>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/Artag-Chris/doc-harness"><code>AI-04</code> · Doc-Harness — Local-First AST Document Engine</a></h4>
      <p>
        <img src="https://img.shields.io/badge/PRIVACY-ZERO_SAAS_LOCK--IN-00E599?style=flat-square&amp;labelColor=0B0C0E" alt="Privacy" />
        <img src="https://img.shields.io/badge/FORMATS-PDF_·_DOCX_·_XLSX-4A5162?style=flat-square&amp;labelColor=0B0C0E" alt="Formats" />
      </p>
      <p>Self-hosted AI document transformation harness supporting rewriting, PII anonymization, spreadsheet cleanup, and standards formatting (<code>APA 7</code>, <code>IEEE</code>, <code>ICONTEC</code>).</p>
      <ul>
        <li><strong>Intermediate Block AST:</strong> Extracts documents into structured <code>JSONB</code> blocks editable in the browser.</li>
        <li><strong>Zero Re-Billing on Edits:</strong> Re-renders block trees to <code>.docx</code>, <code>.pdf</code>, or <code>.xlsx</code> deterministically without re-calling the LLM.</li>
        <li><strong>Resilient Fallbacks:</strong> DeepSeek/LLM adapters backed by deterministic rule processors.</li>
      </ul>
      <p><sub><code>TypeScript</code> · <code>NestJS</code> · <code>JSONB Block AST</code> · <code>DeepSeek / OpenAI</code> · <code>PDF / DOCX / XLSX Renderers</code></sub></p>
    </td>
  </tr>
</table>

> **Enterprise & Distributed Systems (`Finova SAS` & `artag-services`):** Alongside my AI engineering lab, I have designed and shipped **13+ production microservices**, API gateways, real-time WebSocket notification engines, and financial/regulatory integrations (payment processors, DIAN, Deceval) across Node.js, NestJS, Java/Spring Boot, Docker, and Kubernetes. Explore deeper architectural write-ups at **[artagdev.com.co/labs](https://www.artagdev.com.co/labs)**.

---

### `03 // REFERENCE ARCHITECTURE`

<div align="center">
  <img src="./assets/architecture-flow.svg" width="100%" alt="Hexagonal AI Execution Pipeline Blueprint" />
</div>

---

### `04 // TECHNICAL STACK`

<table>
  <tr>
    <td width="24%"><strong><code>AI &amp; LLM OPS</code></strong></td>
    <td>
      <img src="https://img.shields.io/badge/RAG_%26_pgvector-00E599?style=flat-square&amp;labelColor=121418" alt="pgvector" />
      <img src="https://img.shields.io/badge/OpenAI_%2F_Anthropic_%2F_Gemini-F3F4F6?style=flat-square&amp;labelColor=121418" alt="LLMs" />
      <img src="https://img.shields.io/badge/Groq_%26_DeepSeek-F3F4F6?style=flat-square&amp;labelColor=121418" alt="Groq and DeepSeek" />
      <img src="https://img.shields.io/badge/Semantic_Caching-00E599?style=flat-square&amp;labelColor=121418" alt="Semantic Caching" />
      <img src="https://img.shields.io/badge/MCP_Servers-F59E0B?style=flat-square&amp;labelColor=121418" alt="MCP" />
      <img src="https://img.shields.io/badge/n8n_Orchestration-F59E0B?style=flat-square&amp;labelColor=121418" alt="n8n" />
      <img src="https://img.shields.io/badge/Zod_Guardrails_%26_Evals-F3F4F6?style=flat-square&amp;labelColor=121418" alt="Guardrails" />
    </td>
  </tr>
  <tr>
    <td><strong><code>BACKEND &amp; EVENTS</code></strong></td>
    <td>
      <img src="https://img.shields.io/badge/TypeScript_5-3178C6?style=flat-square&amp;logo=typescript&amp;logoColor=white&amp;labelColor=121418" alt="TypeScript" />
      <img src="https://img.shields.io/badge/Node.js_20%2B-339933?style=flat-square&amp;logo=nodedotjs&amp;logoColor=white&amp;labelColor=121418" alt="Node.js" />
      <img src="https://img.shields.io/badge/NestJS_11-E0234E?style=flat-square&amp;logo=nestjs&amp;logoColor=white&amp;labelColor=121418" alt="NestJS" />
      <img src="https://img.shields.io/badge/Python_%26_FastAPI-009688?style=flat-square&amp;logo=fastapi&amp;logoColor=white&amp;labelColor=121418" alt="FastAPI" />
      <img src="https://img.shields.io/badge/Rust_(Workers)-F59E0B?style=flat-square&amp;logo=rust&amp;logoColor=white&amp;labelColor=121418" alt="Rust" />
      <img src="https://img.shields.io/badge/Redis_Streams_%26_BullMQ-DC382D?style=flat-square&amp;logo=redis&amp;logoColor=white&amp;labelColor=121418" alt="Redis and BullMQ" />
      <img src="https://img.shields.io/badge/WebSockets_%26_Microservices-4A5162?style=flat-square&amp;labelColor=121418" alt="Microservices" />
    </td>
  </tr>
  <tr>
    <td><strong><code>FRONTEND &amp; MOBILE</code></strong></td>
    <td>
      <img src="https://img.shields.io/badge/Next.js_15-F3F4F6?style=flat-square&amp;logo=nextdotjs&amp;logoColor=white&amp;labelColor=121418" alt="Next.js" />
      <img src="https://img.shields.io/badge/React_19-61DAFB?style=flat-square&amp;logo=react&amp;logoColor=white&amp;labelColor=121418" alt="React" />
      <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&amp;logo=tailwindcss&amp;logoColor=white&amp;labelColor=121418" alt="Tailwind" />
      <img src="https://img.shields.io/badge/Three.js_%2F_WebGL-F3F4F6?style=flat-square&amp;logo=threedotjs&amp;logoColor=white&amp;labelColor=121418" alt="Three.js" />
      <img src="https://img.shields.io/badge/Flutter_%26_React_Native-02569B?style=flat-square&amp;logo=flutter&amp;logoColor=white&amp;labelColor=121418" alt="Flutter and React Native" />
    </td>
  </tr>
  <tr>
    <td><strong><code>DATA, CLOUD &amp; QA</code></strong></td>
    <td>
      <img src="https://img.shields.io/badge/PostgreSQL_16_(RLS)-4169E1?style=flat-square&amp;logo=postgresql&amp;logoColor=white&amp;labelColor=121418" alt="PostgreSQL" />
      <img src="https://img.shields.io/badge/Prisma_6-2D3748?style=flat-square&amp;logo=prisma&amp;logoColor=white&amp;labelColor=121418" alt="Prisma" />
      <img src="https://img.shields.io/badge/MongoDB_%26_MySQL-47A248?style=flat-square&amp;logo=mongodb&amp;logoColor=white&amp;labelColor=121418" alt="MongoDB" />
      <img src="https://img.shields.io/badge/Docker_%26_Kubernetes-2496ED?style=flat-square&amp;logo=kubernetes&amp;logoColor=white&amp;labelColor=121418" alt="Docker and Kubernetes" />
      <img src="https://img.shields.io/badge/Cloudflare_%26_GCP-F38020?style=flat-square&amp;logo=cloudflare&amp;logoColor=white&amp;labelColor=121418" alt="Cloudflare and GCP" />
      <img src="https://img.shields.io/badge/Vitest_%26_Playwright_E2E-00E599?style=flat-square&amp;logo=playwright&amp;logoColor=white&amp;labelColor=121418" alt="Vitest and Playwright" />
    </td>
  </tr>
</table>

---

<div align="center">
  <a href="https://www.artagdev.com.co">
    <img src="./assets/footer-telemetry.svg" width="100%" alt="artagdev.com.co — Architectural Kinetic Lab Footer" />
  </a>
</div>