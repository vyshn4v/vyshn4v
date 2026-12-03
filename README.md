<div align="center">

# Vyshnav P C

**Backend & AI Integration Engineer · Full-Stack Systems**  
<sub>Kannur, Kerala, India · Immediate Joiner (0-Day Notice) · Open to Remote / Relocation</sub>

<br/>

<a href="https://portfolio.vyshnavpc.com">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=15&duration=3000&pause=1200&color=00FF88&background=0D111700&center=true&vCenter=true&width=680&height=34&lines=Node.js+%C2%B7+TypeScript+%C2%B7+NestJS+%C2%B7+LangGraph.js+%C2%B7+Multi-Agent+RAG;PostgreSQL+%2B+pgvector+%C2%B7+Redis+%C2%B7+BullMQ+%C2%B7+RabbitMQ+%C2%B7+Kubernetes;2+Years+Enterprise+InsurTech+%C2%B7+Sun+Life+Philippines+%26+Manulife" alt="Vyshnav P C" />
</a>

<br/>

[![Portfolio](https://img.shields.io/badge/Portfolio-portfolio.vyshnavpc.com-00C875?style=flat-square&logo=vercel&logoColor=white)](https://portfolio.vyshnavpc.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Vyshnav%20P%20C-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/vyshnav-p-c-5567ba242)
[![GitHub](https://img.shields.io/badge/GitHub-vyshn4v-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/vyshn4v)
[![LeetCode](https://img.shields.io/badge/LeetCode-vyshnavpcnaravoor-FFA116?style=flat-square&logo=leetcode&logoColor=black)](https://leetcode.com/u/vyshnavpcnaravoor)
[![Email](https://img.shields.io/badge/Email-vyshnavpcnaravoor@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:vyshnavpcnaravoor@gmail.com)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-%2B91%208086064478-25D366?style=flat-square&logo=whatsapp&logoColor=white)](https://wa.me/8086064478)

</div>

---

<table>
  <thead>
    <tr>
      <th align="left" width="50%"><code>~/</code> cat profile.json</th>
      <th align="left" width="50%">Engineering Summary</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td width="50%" valign="top">

```json
{
  "name": "Vyshnav P C",
  "role": "Backend & AI Integration Engineer",
  "experience": "2 years (Ex-SDE I @ Neutrinos)",
  "domain": "Enterprise InsurTech & Applied AI",
  "location": "Kannur, Kerala, India",
  "availability": "Immediate Joiner (0-Day Notice)",
  "openTo": ["Remote", "Relocation"],
  "portfolio": "https://portfolio.vyshnavpc.com"
}
```

</td>
      <td width="50%" valign="top">

> Backend & Applied AI Engineer with **2 years** of enterprise **InsurTech** delivery from presales POC to production for **Sun Life Philippines** and **Manulife**.

- **Scale:** Built Node.js & jBPM decision APIs handling **1,000–2,000 req/min** in production.
- **Velocity:** Built dynamic decision APIs and configurable React forms, reducing new form deployment effort by **20%**.
- **Applied AI:** Built multi-agent & Evaluator-Optimizer RAG pipelines using **LangGraph.js**, **Gemini**, and **pgvector**.
- **Distributed Systems:** Built non-blocking queues, streaming SSE APIs, and concurrency locks with **BullMQ**, **RabbitMQ**, and **Redis**.
- **Recognition:** Won **Team Player** (Apr 2025) and **Beyond the Call of Duty** (Nov 2025) awards at Neutrinos; background in **Graphic Design**.

</td>
    </tr>
  </tbody>
</table>

---

## Work Experience

### [Neutrinos](https://www.neutrinos.com/) · Software Development Engineer – I

**`Mar 2024 – Mar 2026`** · `Node.js` · `TypeScript` · `React.js` · `REST APIs` · `jBPM` · `Kubernetes` · `Docker`

| Area | Impact |
| :--- | :--- |
| **Ownership** | Delivered the **Sun Life Philippines** solution from presales POC to production, participating directly in client technical discussions and workflow scoping. |
| **Scalability** | Built a decision engine handling **1,000–2,000 requests/minute** using **Node.js**, **REST APIs**, and **jBPM** for enterprise insurance workflows. |
| **Problem Solving** | Built dynamic decision APIs for **Sun Life Philippines** and configurable **React** forms for **Manulife**, cutting deployment effort for new form changes by **20%**. |
| **Ops & Leadership** | Worked with DevOps on **Kubernetes** deployments, resolved production incidents, reviewed code, and mentored junior developers. |

**Awards:** **Team Player Award** (`Apr 2025`) · **Beyond the Call of Duty Award** (`Nov 2025`)

---

## Featured Projects

<table>
  <thead>
    <tr>
      <th align="left" width="50%">Yoho AI-Agent · <a href="https://portfolio.vyshnavpc.com">Live</a> · <a href="https://github.com/vyshn4v/YohoAiAgent">GitHub</a></th>
      <th align="left" width="50%">PageTurner (Private Document RAG) · <a href="https://github.com/vyshn4v/PageTurner">GitHub</a></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td width="50%" valign="top">

**`Mar 2026 – Present`**  
`TypeScript` · `LangGraph.js` · `Gemini` · `pgvector` · `BullMQ` · `Redis` · `SSE`

- Architected a 4-tier **LangGraph.js** state-machine (`decision_router`, `pgvector_retriever`, `knowledge_big_model`, `schedule_enquiry`) backed by **PostgreSQL (`pgvector`)** (upgraded from **OpenRouter + Pinecone**) for grounded RAG responses.
- Engineered an asynchronous consultation booking pipeline using **BullMQ** and **Redis** (atomic Lua OTP verification, distributed locks, email workers) with real-time **SSE** token streaming.

</td>
      <td width="50%" valign="top">

**`Nov 2026`**  
`Nx` · `NestJS` · `React` · `Supabase` · `pgvector` · `LangGraph.js` · `Terraform`

- Architected a tenant-isolated **Nx monorepo** (**NestJS** + **React** + **Supabase**) enforcing user-scoped `pgvector` HNSW cosine similarity RPCs (`768-dim` Gemini embeddings).
- Offloaded PDF, DOCX, and TXT ingestion to serverless Deno **Supabase Edge Functions** (`<5 MB` presigned URLs, single-doc locks) and built a 3-iteration **Evaluator-Optimizer RAG** loop over **SSE** with OAuth 2.0, Redis OTP, BullMQ, and **Terraform** IaC.

</td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <th align="left" width="50%">Domain Scanner SaaS · <a href="https://domainscanner.vyshnavpc.com">Live</a> · <a href="https://github.com/vyshn4v/domainScannerModule">GitHub</a></th>
      <th align="left" width="50%">Headless CMS &amp; Template Engine · <a href="https://github.com/vyshn4v/CMS">GitHub</a></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td width="50%" valign="top">

**`Live Production SaaS`**  
`Node.js` · `Express.js` · `React` · `TypeScript` · `PostgreSQL` · `RabbitMQ` · `Razorpay` · `Docker`

- Independently built and deployed a multi-service SaaS for domain security assessment covering **SSO**, **RBAC**, subscription plans, usage quotas, and **Razorpay** billing.
- Built non-blocking scan pipelines with **RabbitMQ**, **Redis**, and **PostgreSQL** with retry handling, deployed via **Docker**, **GitHub Actions**, **PM2**, and **Nginx** on **Oracle Cloud**.

</td>
      <td width="50%" valign="top">

**`Oct 2026`**  
`NestJS` · `React` · `PostgreSQL` · `Prisma` · `Redis` · `Handlebars` · `Zod`

- Engineered a single-port monolith optimized for constrained **1GB RAM / 1 vCPU Oracle Cloud** VMs with universal JSONB schema modeling and dynamic **Zod** validation.
- Implemented Google OAuth / JWT multi-tenant RBAC, LRU-cached **Handlebars** compilation, and a Redis-cached delivery API (`POST /api/v1/render`) with audit logging.

</td>
    </tr>
  </tbody>
</table>

### Selected 2026 Builds

| Project | Stack | Summary | Links |
| :--- | :--- | :--- | :---: |
| **QStack** | `NestJS` · `React` · `PostgreSQL` · `Redis Streams` · `Pinecone` · `Gemini` | Stack Overflow-style Q&A platform with cached AI answers, Pinecone chat, Redis Streams activity feeds, and 4-tier RBAC. | [GitHub](https://github.com/vyshn4v/Q_STACK) |
| **TopicVault** | `React 19` · `Vite` · `Tailwind CSS` | Mastery vault with **296+ deep-dive guides** across 8 core disciplines (JS, React, Node.js, PostgreSQL, MongoDB, System Design, DSA, OOP) and a live JS sandbox. | [GitHub](https://github.com/vyshn4v/TopicVault) |
| **Developer Portfolio** | `React` · `TypeScript` · `Vite` | Personal portfolio featuring interactive architecture blueprints and live **Yoho AI-Agent** SSE chat + OTP consultation booking. | [Live](https://portfolio.vyshnavpc.com) · [GitHub](https://github.com/vyshn4v/portfolio) |

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Languages & Backend** | ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white) ![Express.js](https://img.shields.io/badge/Express.js-000000?style=flat-square&logo=express&logoColor=white) |
| **AI & Vector Search** | ![LangGraph.js](https://img.shields.io/badge/LangGraph.js-1C3C3C?style=flat-square&logo=langchain&logoColor=white) ![Google Gemini](https://img.shields.io/badge/Google_Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white) ![OpenRouter](https://img.shields.io/badge/OpenRouter-6366F1?style=flat-square) ![Pinecone](https://img.shields.io/badge/Pinecone-000000?style=flat-square) ![pgvector](https://img.shields.io/badge/pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white) |
| **Databases & Messaging** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white) ![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white) ![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white) ![BullMQ](https://img.shields.io/badge/BullMQ-E11D48?style=flat-square) |
| **Auth & Realtime** | ![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white) ![OAuth 2.0](https://img.shields.io/badge/OAuth_2.0-4285F4?style=flat-square&logo=google&logoColor=white) ![SSO & RBAC](https://img.shields.io/badge/SSO_%26_RBAC-1F2937?style=flat-square) ![SSE](https://img.shields.io/badge/SSE-059669?style=flat-square) ![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?style=flat-square&logo=socketdotio&logoColor=white) |
| **Cloud & DevOps** | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white) ![AWS EC2](https://img.shields.io/badge/AWS_EC2-232F3E?style=flat-square&logo=amazonaws&logoColor=white) ![Oracle Cloud](https://img.shields.io/badge/Oracle_Cloud-F80000?style=flat-square&logo=oracle&logoColor=white) ![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white) ![Azure DevOps](https://img.shields.io/badge/Azure_DevOps-0078D7?style=flat-square&logo=azuredevops&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white) ![PM2](https://img.shields.io/badge/PM2-2B037A?style=flat-square&logo=pm2&logoColor=white) |
| **Frontend & Tools** | ![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black) ![Redux Toolkit](https://img.shields.io/badge/Redux_Toolkit-764ABC?style=flat-square&logo=redux&logoColor=white) ![Lit](https://img.shields.io/badge/Lit-324FFF?style=flat-square&logo=lit&logoColor=white) ![Nx](https://img.shields.io/badge/Nx-143055?style=flat-square&logo=nx&logoColor=white) ![Razorpay](https://img.shields.io/badge/Razorpay-0C2451?style=flat-square&logo=razorpay&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) |

---

## Certifications & Education

<table>
  <thead>
    <tr>
      <th align="left" width="50%">Certifications</th>
      <th align="left" width="50%">Education</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td width="50%" valign="top">

- **Claude Code in Action** — Anthropic · [Verify](https://verify.skilljar.com/c/9a6yubtowdsk)
- **Learn DevOps (Docker, K8s, Terraform, Azure DevOps)** — Udemy · [Verify](https://www.udemy.com/certificate/UC-933697a4-c053-41f7-8f42-93b9907ce4e3/)
- **Namaste Node.js** — NamasteDev · [Verify](https://namastedev.com/vyshnavpcnaravoor/certificates/namaste-node)
- **Namaste JavaScript** — NamasteDev · [Verify](https://namastedev.com/vyshnavpcnaravoor/certificates/namaste-javascript)

</td>
      <td width="50%" valign="top">

- **BCA (Online)** — Manipal University Jaipur · *Enrolled, Jan 2027*
- **Full Stack Development (MERN)** — Brototype · *Dec 2022 – Nov 2023*
- **Diploma in Graphic Design** — Sree Sankaracharya Institute · *Dec 2018 – Nov 2020*
- **Electrical & Electronics Technology** — GVHSS Kadirur · *2017 – 2018*

</td>
    </tr>
  </tbody>
</table>

---

## GitHub & LeetCode Stats

<div align="center">

<img width="376" src="https://github-stats-extended.vercel.app/api?username=vyshn4v&show_icons=true&include_all_commits=true&rank_icon=github&bg_color=0D1117&title_color=00FF88&icon_color=00FF88&text_color=FFFFFF&border_color=1E293B&border_radius=8" alt="GitHub Stats" /> <img width="398" src="https://streak-stats.demolab.com/?user=vyshn4v&background=0D1117&border=1E293B&stroke=1E293B&ring=00FF88&fire=00FF88&currStreakNum=FFFFFF&sideNums=FFFFFF&currStreakLabel=00FF88&sideLabels=94A3B8&dates=64748B&border_radius=8" alt="GitHub Streak" />

<br/><br/>

<a href="https://leetcode.com/u/vyshnavpcnaravoor">
  <img width="500" src="https://leetcard.jacoblin.cool/vyshnavpcnaravoor?colors=0D1117,1E293B,FFFFFF,94A3B8,00FF88,00FF88,F59E0B,EF4444&font=JetBrains_Mono" alt="LeetCode Stats" />
</a>

<br/><br/>

**`"I build things that scale, ship fast, and stay reliable."`**

<br/>

![Profile Views](https://komarev.com/ghpvc/?username=vyshn4v&color=00FF88&style=flat-square&label=Profile+Views)

</div>
