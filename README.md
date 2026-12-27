# AlumniConnect AI

### Intelligent Alumni Mentorship, Semantic Matching & Career Intelligence Platform

![React 19](https://img.shields.io/badge/React-19-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-5-646CFF?style=flat-square&logo=vite&logoColor=white)
![Java 21](https://img.shields.io/badge/Java-21-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot 3](https://img.shields.io/badge/Spring%20Boot-3.3-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Python](https://img.shields.io/badge/Python-FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![FAISS](https://img.shields.io/badge/AI-SentenceTransformers%20%2B%20FAISS-1E3A8A?style=flat-square)
![Gemini](https://img.shields.io/badge/LLM-Google%20Gemini-4285F4?style=flat-square&logo=google&logoColor=white)

> **Project Showcase** — Designed and built by **Vishnu PS**. This repository presents the architecture, capabilities, and interface of **AlumniConnect AI**.

---

## Overview

**AlumniConnect AI** is a full-stack, AI-driven institutional mentorship and career intelligence platform built to connect engineering students with verified alumni working across leading technology companies (including Microsoft, Google, ServiceNow, Freshworks, Chargebee, GE Vernova, Citi, Trimble, and TCS).

Instead of relying on static alumni directories, AlumniConnect AI combines **dense semantic embeddings**, **vector similarity search**, **skill-gap diagnostics**, **personalized learning roadmaps**, and **future skill demand forecasting** inside a three-tier role-based web platform tailored for the Department of Artificial Intelligence & Data Science (SKCET).

---

## Interface Preview

### Institutional Landing & Verified Alumni Directory
![AlumniConnect AI Landing Page](assets/landing-page.png)

### Student Career Intelligence Dashboard
![AlumniConnect AI Student Dashboard](assets/student-dashboard.png)

---

## System Architecture

AlumniConnect AI follows a decoupled, three-tier microservice architecture separating interactive presentation, secure transactional persistence, and AI inference:

```mermaid
flowchart LR
    subgraph Client["Frontend Layer"]
        UI["React 19 + Vite SPA · Role-Based Portals · Chart.js"]
    end

    subgraph Core["Backend Gateway & Persistence"]
        API["Spring Boot 3.3 (Java 21) · Spring Security · JWT"]
        DB[("MySQL · Profiles, Mentorship, Opportunities & Chat")]
    end

    subgraph AI["AI Intelligence Microservice"]
        FAST["Python FastAPI Service"]
        NLP["SentenceTransformers (all-MiniLM-L6-v2) + FAISS"]
        LLM["Google Gemini · Career Guidance & Roadmaps"]
    end

    UI <-->|"HTTPS / JSON + JWT"| API
    API <-->|"Spring Data JPA"| DB
    API <-->|"REST Inference"| FAST
    FAST --- NLP
    FAST --- LLM
```

---

## Core Platform Capabilities

### 1. Student Portal
- **AI Mentor Discovery & Semantic Matching:** Ranks 60+ verified alumni mentors using weighted semantic similarity across skills, target career tracks, domain alignment, and experience — complete with explainable match rationales and direct mentorship requests.
- **Skill Gap Intelligence Engine:** Compares a student's verified skills against target industry roles, surfacing acquired strengths and priority skill gaps.
- **Personalized Learning Roadmap:** Generates structured, step-by-step career learning tracks aligned to real alumni job profiles and curated learning resources.
- **Future Skill Demand Predictor:** Forecasts emerging skill growth and market demand trends with interactive Chart.js analytics.
- **AI Career Advisor:** Context-aware career guidance grounded in the student's profile, learning resources, and active opportunities.
- **Opportunities, Referrals & Direct Messaging:** Browse alumni-posted internships, full-time openings, and referral tracks, celebrate milestones in the Achievements Hub, and chat directly with accepted mentors.

### 2. Alumni Portal
- **Verified Mentor Profile & Availability:** Manage professional experience, areas of expertise, and mentorship availability.
- **Mentorship Request Workflow:** Review incoming student requests and connect with mentees via integrated direct messaging.
- **Opportunity & Referral Publishing:** Post internships, job openings, and referral opportunities directly to department students.
- **Community Achievements Feed:** Share career milestones, recognitions, and insights with the institutional network.

### 3. Admin Portal
- **Institutional Analytics Dashboard:** Monitor platform adoption, mentor engagement, and cohort placement telemetry.
- **User Management & Alumni Verification:** Review and verify alumni accounts to maintain a trusted institutional directory.
- **Community Moderation:** Oversee achievement posts and network quality.

---

## AI Intelligence Engine Highlights

| Module | Capability | Core Approach |
| :--- | :--- | :--- |
| **Semantic Mentor Matching** | Ranks alumni mentors per student profile with explainable match scores | Dense embeddings (`all-MiniLM-L6-v2`) + weighted multi-factor scoring |
| **Opportunity Recommendation** | Matches students to relevant internships, jobs, and referrals | Semantic skill and role alignment |
| **Skill Gap Analysis** | Identifies missing and priority skills against target career tracks | Profile-to-role competency synthesis |
| **Personalized Roadmaps** | Builds phased upskilling plans with curated milestones | Structured career-path generation |
| **Future Skill Demand Forecasting** | Projects skill demand trajectories across industry tracks | Predictive trend modeling & visualization |
| **AI Career Guidance** | Answers role, preparation, and career strategy questions | Profile-grounded LLM assistance (Google Gemini) |
| **Vector RAG Retrieval** | Retrieves relevant mentors, resources, and career context | FAISS similarity indexing |

---

## Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 19, Vite 5, React Router v7, Chart.js (`react-chartjs-2`), Axios, Responsive Institutional Light/Dark CSS |
| **Backend** | Java 21, Spring Boot 3.3, Spring Security, JWT (`jjwt`), Spring Data JPA / Hibernate |
| **Database** | MySQL |
| **AI / ML Microservice** | Python, FastAPI, Pydantic, SentenceTransformers (`all-MiniLM-L6-v2`), FAISS, NumPy, Google Gemini |

---

## Author

**Vishnu PS** — [@iamvishnups](https://github.com/iamvishnups)

---

## Copyright

© 2026 Vishnu PS. All Rights Reserved.
