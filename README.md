<div align="center">

# Financial Fraud Detection & Real-Time Scoring Platform

### *Polyglot Microservices Ecosystem · Event-Driven Streaming · Graph Neural Networks & Explainable AI*

<p>
  <img src="https://img.shields.io/badge/PFA_Project_2026-0A1F44?style=flat-square&logo=openjdk&logoColor=38BDF8" alt="PFA Project 2026" />
  <img src="https://img.shields.io/badge/Java_17_%C2%B7_Spring_Boot_3-0E2A5C?style=flat-square&logo=springboot&logoColor=38BDF8" alt="Java 17 Spring Boot 3" />
  <img src="https://img.shields.io/badge/Apache_Kafka-0E2A5C?style=flat-square&logo=apachekafka&logoColor=38BDF8" alt="Apache Kafka" />
  <img src="https://img.shields.io/badge/PyTorch_GNN_%C2%B7_XAI-163A73?style=flat-square&logo=pytorch&logoColor=BAE6FD" alt="PyTorch GNN XAI" />
  <img src="https://img.shields.io/badge/Public_Showcase-EEF6FF?style=flat-square&logo=github&logoColor=0A1F44" alt="Public Showcase" />
</p>

<sub>Public architecture & domain showcase repository · Full source code is maintained privately.</sub>

</div>

<p align="center">
  <img src="https://raw.githubusercontent.com/ouissal-jouhari/ouissal-jouhari/main/assets/svg/divider.svg" alt="" width="100%" />
</p>

## 1. Domain Context & The Business Need

Digital banking and instant payments have accelerated global transaction volumes, while simultaneously exposing financial institutions to increasingly sophisticated, coordinated fraud patterns (account takeovers, collusion rings, velocity anomalies, and synthetic identities).

Traditional rule-only anti-fraud engines face three major operational limits:
* **Latency vs. accuracy tension:** Decisions must happen in **real time** without degrading the legitimate customer experience.
* **Evolving & relational fraud patterns:** Static thresholds miss multi-hop fraud networks spanning linked accounts, devices, and merchants.
* **Black-box compliance barriers:** Risk analysts and financial regulators require **transparent, auditable justifications** for every blocked or flagged transaction — not just an opaque probability score.

---

## 2. How Technology & Applied AI Solve This Problem

This platform bridges **enterprise Java distributed systems** with **modern Applied AI** inside a resilient polyglot microservices architecture:

* **Real-Time Event-Driven Backbone (Java 17 · Spring Boot 3 · Apache Kafka):** Decouples transaction ingestion, data cleansing, rule evaluation, AI inference, and audit logging for high throughput, horizontal scalability, and fault tolerance.
* **Hybrid Multi-Signal Decision Engine (`fusion-decision-service`):** Combines deterministic **business policies** (blacklists, compliance rules), **statistical thresholds**, and **AI risk scores** into a single calibrated verdict — drastically reducing false positives while catching complex anomalies.
* **Relational Deep Learning with Graph Neural Networks (`dl-gnn-service`):** Goes beyond isolated row-by-row scoring by modeling entity relationships across transactions to uncover hidden collusion and structural patterns.
* **Explainable AI (`ai-explained-service`) & Continuous Learning (`ai-feedback-service`):** Surfaces human-readable explanations for fraud analysts investigating alerts and feeds validated analyst decisions back into the AI loop to adapt continuously against emerging tactics.

<p align="center">
  <img src="https://raw.githubusercontent.com/ouissal-jouhari/ouissal-jouhari/main/assets/svg/divider.svg" alt="" width="100%" />
</p>

## 3. System Architecture

```mermaid
flowchart TB
    UI["Fraud Detection UI<br/>React · Tailwind CSS"] -->|HTTPS / JWT| GW["API Gateway<br/>Spring Cloud Gateway"]
    GW --> ID["Identity Service<br/>RBAC: Analyst · Risk Manager · Admin"]
    GW --> INV["Investigation & Client-360<br/>Alert Workflow · Reporting"]
    CFG["Config Service<br/>Centralized Config"] -.-> GW

    PROD["Transaction Streams"] --> ING["Ingestion Service<br/>Spring Boot"]
    ING --> K[("Apache Kafka<br/>Event Streaming Backbone")]
    K --> PRE["Pretreatment Service<br/>Data Cleaning & Enrichment"]
    PRE --> K

    K --> STAT["Statistical Rule Service"]
    K --> BIZ["Business Rules Service"]
    K --> FEAT["Feature Engineering<br/>Python"]
    FEAT --> ML["ML Service<br/>Scikit-learn"]
    FEAT --> GNN["DL / GNN Service<br/>PyTorch"]

    STAT & BIZ & ML & GNN --> FUS["Fusion Decision Service<br/>Hybrid Scoring Core"]
    FUS --> XAI["AI Explained Service (XAI)"]
    FUS --> AUD["Audit Service<br/>Compliance Traceability"]
    FUS --> INV
    INV -->|Analyst Feedback| FB["AI Feedback Service<br/>Continuous Learning"]
```

### Core Service Domains

| Domain | Microservices | Engineering Responsibility |
| :--- | :--- | :--- |
| **Infrastructure & Security** | `gateway-service`, `config-service`, `identity-service`, `audit-service` | Unified API routing, JWT authentication, role-based access control (Analyst, Risk Manager, Admin), centralized configuration, and immutable compliance auditing. |
| **Java Streaming & Decision Core** | `ingestion-service`, `pretreatment-service`, `statistical-rule-service`, `business-rules-service`, `fusion-decision-service` | Real-time transaction ingestion, cleaning/enrichment, statistical anomaly checks, business risk policies, and final hybrid verdict fusion. |
| **Applied AI & XAI (Python)** | `feature-eng-service`, `ml-service`, `dl-gnn-service`, `ai-explained-service`, `ai-feedback-service` | Feature vectorization, supervised ML scoring, Graph Neural Network pattern detection, explainability (XAI), and human-in-the-loop model feedback. |
| **Investigation & Operations** | `investigation-service`, `client-360-service`, `reporting-service`, `fraud-detection-ui` | Alert lifecycle management, 360° customer risk history, executive dashboards, and React operational cockpit. |

<p align="center">
  <img src="https://raw.githubusercontent.com/ouissal-jouhari/ouissal-jouhari/main/assets/svg/divider.svg" alt="" width="100%" />
</p>

## 4. Verified Technology Stack

<div align="center">
  <img src="https://skillicons.dev/icons?i=java,spring,kafka,python,pytorch,sklearn,react,tailwind,mongodb,redis,docker,githubactions&theme=light" alt="Verified Tech Stack" height="40" />
</div>

| Layer | Technologies |
| :--- | :--- |
| **Backend & Microservices** | Java 17, Spring Boot 3.x, Spring Cloud (API Gateway, Config Server), Maven |
| **Event Streaming & Data** | Apache Kafka, MongoDB, Redis |
| **Applied AI & Data Science** | Python, PyTorch (Graph Neural Networks), Scikit-learn, Pandas, Explainable AI (XAI) |
| **Frontend** | React, Tailwind CSS |
| **DevOps & Quality** | Docker, Docker Compose, SonarQube, GitHub Actions CI/CD |

---

## 5. Project Context & Repository Notice

* **Academic Context:** End-of-Year Engineering Project (**PFA 2026**) — ENIAD Berkane, Morocco.
* **Team:** Najat IDRAHOU, Ouissal JOUHARI, Youssra HAMIDOUCHE.
* **Source Code Availability:** This public repository showcases the domain vision, architectural design, and technology decisions. The full implementation is hosted in a private repository; technical walkthroughs or demos are available upon request.

<p align="center">
  <a href="https://github.com/ouissal-jouhari">← Back to <strong>Ouissal Jouhari</strong>'s GitHub Profile</a>
</p>
