<div align="center">

# AlumniConnect AI

**Intelligent Alumni Mentorship, Semantic Matching & Career Intelligence Platform**

![React 19](https://img.shields.io/badge/React_19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Spring Boot 3.3](https://img.shields.io/badge/Spring_Boot_3.3-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Java 21](https://img.shields.io/badge/Java_21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Python FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![MySQL 8](https://img.shields.io/badge/MySQL_8-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![SentenceTransformers + FAISS](https://img.shields.io/badge/SBERT_%2B_FAISS_%2B_Gemini-4285F4?style=for-the-badge&logo=google&logoColor=white)

<br/>

**[Explore Live Portal ↗](https://iamvishnups.github.io/intelligent_alumni_networking/)** &nbsp;·&nbsp;
**[Overview](#overview)** &nbsp;·&nbsp;
**[Interface](#interface-preview)** &nbsp;·&nbsp;
**[Architecture](#system-architecture)** &nbsp;·&nbsp;
**[AI Engine](#ai-intelligence-engine)** &nbsp;·&nbsp;
**[Tech Stack](#technology-stack)**

<br/>

![All Rights Reserved](https://img.shields.io/badge/%C2%A9_2026_Vishnu_PS-All_Rights_Reserved-1F2937?style=flat-square)

</div>

---

## Overview

**AlumniConnect AI** is a full-stack institutional mentorship and career intelligence platform built to bridge engineering students with verified alumni working across leading technology organizations — including **Microsoft, Google, ServiceNow, Freshworks, Chargebee, GE Vernova, Citi, Trimble, and TCS**.

Rather than functioning as a static alumni directory, the platform integrates a **three-tier microservices architecture** combining a modern React SPA, a JWT-secured Spring Boot API backed by MySQL, and a dedicated Python FastAPI AI engine. It delivers explainable semantic mentor matching, target-role skill-gap diagnostics, phased learning roadmaps, and future skill demand forecasting tailored for the Department of Artificial Intelligence & Data Science (SKCET).

| Scale & Scope | Architecture | Intelligence | Access Control |
| :---: | :---: | :---: | :---: |
| **63+ Verified Alumni**<br/>Across 20+ Hiring Partners | **3-Tier Microservices**<br/>React · Spring Boot · FastAPI | **7 AI Endpoints**<br/>SBERT · FAISS · Gemini | **3 Dedicated Portals**<br/>Student · Alumni · Admin |

---

## Interface Preview

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="assets/landing-page.png">
        <img src="assets/landing-page.png" alt="AlumniConnect AI Landing Page" width="100%"/>
      </a>
      <br/>
      <strong>Institutional Landing &amp; Verified Directory</strong><br/>
      <sub>Editorial light/dark interface highlighting placement metrics and verified alumni mentors across global hiring partners.</sub>
    </td>
    <td width="50%" valign="top">
      <a href="assets/student-dashboard.png">
        <img src="assets/student-dashboard.png" alt="AlumniConnect AI Student Dashboard" width="100%"/>
      </a>
      <br/>
      <strong>Student Career Intelligence Dashboard</strong><br/>
      <sub>Unified view of ranked AI mentor matches, open opportunities, skill-gap readiness, roadmap milestones, and demand trends.</sub>
    </td>
  </tr>
</table>

---

## System Architecture

![AlumniConnect AI System Architecture](assets/system-architecture.png)

### Key Architectural Decisions
- **Decoupled AI Inference Microservice:** Isolates NLP embedding computation (`all-MiniLM-L6-v2`), FAISS vector indexing, and LLM calls in an independent FastAPI service so core transactional traffic remains fast and resilient.
- **Stateless Role-Based Security:** Enforces strict Student, Alumni, and Admin access boundaries via Spring Security and signed JWT bearer tokens.
- **Explainable Matching Pipeline:** Pairs dense vector similarity with structured multi-factor scoring (skills, domain alignment, target role, and experience) so every recommended mentor includes transparent match rationales.

---

## Platform Modules

### Student Portal
- **AI Mentor Discovery & Matching:** Ranks verified alumni mentors with semantic match percentages, explainable rationales, multi-facet filtering, and direct mentorship requests.
- **Skill Gap Intelligence Engine:** Evaluates current skills against target industry roles to separate verified strengths from prioritized skill gaps.
- **Personalized Learning Roadmap:** Produces structured, trackable multi-step learning tracks mapped to alumni career trajectories and curated resources.
- **Future Skill Demand Predictor:** Visualizes emerging industry skill demand trends using interactive Chart.js analytics.
- **AI Career Advisor:** Provides profile-grounded career, interview, and role-preparation guidance powered by Google Gemini.
- **Opportunities, Achievements & Direct Messaging:** Discover alumni-posted internships, jobs, and referrals; engage in the Achievements Hub; and message connected mentors directly.

### Alumni Portal
- **Verified Mentor Profile:** Manage career history, expertise tags, and mentorship availability.
- **Mentorship Request Management:** Accept or decline incoming student requests and collaborate via direct messaging channels.
- **Opportunity & Referral Publishing:** Post internships, full-time openings, and referral tracks exclusively for department students.
- **Achievements Hub:** Share career milestones, awards, and technical updates with the community.

### Admin Portal
- **Institutional Analytics Dashboard:** Track platform engagement, cohort activity, and placement visibility.
- **User Management & Alumni Verification:** Verify alumni accounts to ensure directory authenticity and trust.
- **Community Moderation:** Oversee published achievements and maintain institutional standards.

---

## AI Intelligence Engine

| Capability | Function | Underlying Method |
| :--- | :--- | :--- |
| **Semantic Mentor Matching** | Ranks alumni mentors per student with explainable scores | Dense embeddings (MiniLM) + weighted multi-factor scoring |
| **Opportunity Recommendation** | Surfaces high-fit internships, full-time roles, and referrals | Semantic skill & target-role alignment |
| **Skill Gap Analysis** | Identifies acquired competencies vs. missing role skills | Target-career competency synthesis |
| **Personalized Roadmaps** | Generates phased upskilling tracks with curated resources | Structured career-path generation |
| **Skill Demand Forecasting** | Projects emerging skill growth across hiring tracks | Demand trend modeling & chart analytics |
| **AI Career Guidance** | Answers role strategy and preparation queries | Profile-grounded LLM synthesis (Google Gemini) |
| **Vector RAG Retrieval** | Retrieves semantically relevant mentors and learning content | FAISS vector similarity search |

---

## Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 19, Vite 5, React Router v7, Chart.js (`react-chartjs-2`), Axios, Responsive Light/Dark CSS |
| **Backend** | Java 21, Spring Boot 3.3, Spring Security, JWT (`jjwt`), Spring Data JPA / Hibernate |
| **Database** | MySQL 8 |
| **AI / ML Service** | Python, FastAPI, Pydantic, SentenceTransformers (`all-MiniLM-L6-v2`), FAISS, NumPy, Google Gemini |

---

## Author & Copyright

**Vishnu PS** · [@iamvishnups](https://github.com/iamvishnups)

**© 2026 Vishnu PS. All Rights Reserved.**
