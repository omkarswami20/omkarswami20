<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=210&color=0:0d1117,50:1f6feb,100:58a6ff&text=Omkar%20Swami&fontColor=ffffff&fontSize=60&fontAlignY=36&desc=Full%20Stack%20Engineer%20%E2%80%A2%20Backend-minded%20%E2%80%A2%20Security-first&descAlignY=58&descSize=18&animation=fadeIn" width="100%" alt="Omkar Swami banner"/>

[![Typing SVG](https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=22&duration=2600&pause=900&color=58A6FF&center=true&vCenter=true&width=760&lines=I+build+secure+backends+and+fast+React+UIs;Sessions+%E2%80%A2+RBAC+%E2%80%A2+CORS+%E2%80%A2+Swagger+%E2%80%A2+Tests;Node.js+%E2%80%A2+TypeScript+%E2%80%A2+Java+%E2%80%A2+Spring+Boot;Mumbai+%E2%86%92+World)](https://git.io/typing-svg)

<br/>

<a href="https://linkedin.com/in/omkarswami20"><img src="https://img.shields.io/badge/-LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
<a href="mailto:omkarswami0420@gmail.com"><img src="https://img.shields.io/badge/-Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/></a>
<a href="https://github.com/omkarswami20"><img src="https://img.shields.io/badge/-GitHub-171515?style=for-the-badge&logo=github&logoColor=white"/></a>
<img src="https://komarev.com/ghpvc/?username=omkarswami20&color=58a6ff&style=for-the-badge&label=PROFILE+VIEWS"/>

</div>

<br/>

## 👋 About me

Full stack developer from Mumbai with ~1.5 years of experience shipping web and mobile features. I enjoy the backend side most: authentication, access control, data integrity, and APIs that are documented and tested. Currently going deeper into **system design, Docker and cloud**, and open to roles abroad.

```ts
const omkar = {
  role: "Full Stack Engineer",
  location: "Mumbai, India 🇮🇳",
  strongest: ["Node.js", "TypeScript", "React + RTK Query", "Java / Spring Boot"],
  caresAbout: ["secure sessions", "RBAC", "tests", "readable logs", "honest docs"],
  learningNow: ["Docker", "System Design", "AWS Cloud Practitioner"],
  openTo: ["Netherlands 🇳🇱", "Australia 🇦🇺", "Finland 🇫🇮"],
  motto: "Clean architecture > clever hacks. If it ain't got RBAC, is it even a backend?",
};
```

---

## ⭐ Featured: SlotSync — secure consultant booking platform

<table>
<tr>
<td width="60%" valign="top">

Two repos, one product: a **React + Redux Toolkit Query** frontend talking to a **Node.js / Express 5 / TypeScript** API over CORS with HttpOnly session cookies.

|  | What's built today |
| :-- | :-- |
| 🔐 **Auth** | Argon2id passwords, server-side sessions (only SHA-256 token hash stored), new session per login, instant revocation |
| 🛡️ **RBAC** | `customer` / `consultant` / `admin`, permission map, consultant application → admin approval in one DB transaction |
| 🧱 **Hardening** | Helmet + CSP, CORS allow-list, Origin check (CSRF), rate limits, Zod validation, parameterised SQL |
| 📖 **Docs** | Swagger UI + OpenAPI generated from the same Zod schemas, with a test that fails if a route is undocumented |
| ✅ **Tests** | 33 integration tests (Vitest + Supertest) on a real SQLite DB, plus CI |
| 🔎 **Ops** | Request IDs, one-line logs, `/health` and `/ready` |

🚧 **Next milestone:** availability + bookings with database-enforced double-booking protection.

</td>
<td width="40%" valign="top">

```mermaid
flowchart LR
  B[React + RTK Query] -- "cookie sid + CORS" --> A[Express 5 API]
  A --> S[Service layer]
  S --> R[Repository]
  R --> D[(SQLite / Turso)]
  A -.-> W[Swagger /docs]
```

**Stack**
`TypeScript` `Express 5` `libSQL` `Zod` `Argon2` `Vitest` `React 19` `Redux Toolkit Query` `Vite`

</td>
</tr>
</table>

[![API repo](https://img.shields.io/badge/API_repo-SlotSyncAPI-171515?style=for-the-badge&logo=github&logoColor=white)](https://github.com/omkarswami20/SlotSyncAPI)
[![Web repo](https://img.shields.io/badge/Web_repo-slotsyncWeb-171515?style=for-the-badge&logo=github&logoColor=white)](https://github.com/omkarswami20/slotsyncWeb)

---

## 🛠️ Tech stack

<table>
<tr>
<td valign="top" width="33%">

**⚙️ Backend**

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Express.js](https://img.shields.io/badge/Express-404040?style=flat-square&logo=express&logoColor=white)
![Fastify](https://img.shields.io/badge/Fastify-000000?style=flat-square&logo=fastify&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white)
![WebSocket](https://img.shields.io/badge/WebSocket-010101?style=flat-square&logo=socket.io&logoColor=white)
![Zod](https://img.shields.io/badge/Zod-3E67B1?style=flat-square&logo=zod&logoColor=white)

</td>
<td valign="top" width="33%">

**🎨 Frontend**

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Redux Toolkit](https://img.shields.io/badge/Redux_Toolkit-764ABC?style=flat-square&logo=redux&logoColor=white)
![RTK Query](https://img.shields.io/badge/RTK_Query-764ABC?style=flat-square&logo=redux&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=flat-square&logo=tailwindcss&logoColor=white)
![MUI](https://img.shields.io/badge/MUI-007FFF?style=flat-square&logo=mui&logoColor=white)

**🗄️ Data**

![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat-square&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=flat-square&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)

</td>
<td valign="top" width="33%">

**🔐 Security**

![Sessions](https://img.shields.io/badge/HttpOnly_Sessions-0A66C2?style=flat-square)
![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)
![RBAC](https://img.shields.io/badge/RBAC-CC0000?style=flat-square)
![Argon2](https://img.shields.io/badge/Argon2id-5B2C83?style=flat-square)
![BCrypt](https://img.shields.io/badge/BCrypt-0052CC?style=flat-square)

**🧰 Tools**

![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=flat-square&logo=swagger&logoColor=black)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

</td>
</tr>
</table>

---

## 🚀 More projects

<details open>
<summary><b>🛒 NexaShop — multi-role e-commerce backend</b> &nbsp;<code>Java</code> <code>Spring Boot</code> <code>Spring Security</code> <code>MySQL</code> <code>Redis</code> <code>JWT</code></summary>

<br/>

```mermaid
flowchart TB
  subgraph RBAC["Role-based access (hasAuthority per endpoint)"]
    A["👑 Admin: users, platform ops"]
    S["🏪 Seller: product CRUD, own store orders"]
    C["🛍️ Customer: browse, cart, own orders"]
  end
  L[Login] --> T["Short-lived access JWT"]
  T -- expires --> R["Refresh flow + Redis TTL OTP"]
```

- 🔐 **Dual-token JWT** (access + refresh) with Redis-backed, TTL-limited OTPs
- 🏦 **Transactional checkout** with atomic stock validation to prevent overselling
- ⚡ **Async emails** with Spring `@Async` so checkout stays fast
- 🔒 **Granular RBAC** per endpoint for Admin, Seller and Customer

[![Repo](https://img.shields.io/badge/Source_Code-171515?style=for-the-badge&logo=github&logoColor=white)](https://github.com/omkarswami20/nexxa)

</details>

<details open>
<summary><b>🍽️ MealSync — real-time food ordering</b> &nbsp;<code>Node.js</code> <code>Fastify</code> <code>MySQL</code> <code>React</code> <code>RTK Query</code> <code>WebSocket</code></summary>

<br/>

```mermaid
flowchart LR
  UI["React + RTK Query<br/>optimistic UI"] -- REST --> API[Fastify REST]
  API --> DB[(MySQL)]
  API -- WebSocket broadcast --> UI
```

- 🔌 **Live order tracking** through WebSocket broadcasts to all connected clients
- ⚡ **Optimistic UI** updates before the server confirms
- 🏗️ **Container / presentational components** for reusable UI
- 🚀 Deployed on Vercel (frontend) and Render (backend)

[![Repo](https://img.shields.io/badge/Source_Code-171515?style=for-the-badge&logo=github&logoColor=white)](https://github.com/omkarswami20/mealsync)
[![Live Demo](https://img.shields.io/badge/Live_Demo-00C7B7?style=for-the-badge&logo=vercel&logoColor=white)](https://mealsync-red.vercel.app)

</details>

<details>
<summary><b>🔔 Notiflow — notification microservice</b> &nbsp;🚧 in progress &nbsp;<code>Fastify</code> <code>PostgreSQL</code> <code>Redis</code> <code>JWT</code> <code>Swagger</code></summary>

<br/>

- ✅ Auth layer: register, login, protected routes with `@fastify/jwt` + BCrypt
- ✅ API documented with `@fastify/swagger` + Swagger UI
- 🚧 Next: Redis notification queue and Nodemailer dispatch

[![Repo](https://img.shields.io/badge/Source_Code-171515?style=for-the-badge&logo=github&logoColor=white)](https://github.com/omkarswami20/notiflow)

</details>

---

## 📊 GitHub stats

<div align="center">

<img width="49%" src="https://github-readme-stats.vercel.app/api?username=omkarswami20&show_icons=true&theme=github_dark&hide_border=true&count_private=true&bg_color=0d1117&title_color=58a6ff&icon_color=58a6ff&text_color=c9d1d9&ring_color=58a6ff" />
<img width="49%" src="https://github-readme-stats.vercel.app/api/top-langs/?username=omkarswami20&layout=compact&theme=github_dark&hide_border=true&bg_color=0d1117&title_color=58a6ff&text_color=c9d1d9&langs_count=8" />

<img width="70%" src="https://streak-stats.demolab.com?user=omkarswami20&theme=github-dark-blue&hide_border=true&background=0d1117&stroke=58a6ff&ring=58a6ff&fire=ff6b6b&currStreakLabel=58a6ff&sideLabels=c9d1d9&dates=8b949e" />

[![Activity Graph](https://github-readme-activity-graph.vercel.app/graph?username=omkarswami20&theme=github-compact&hide_border=true&bg_color=0d1117&color=58a6ff&line=58a6ff&point=ffffff&area=true&area_color=58a6ff)](https://github.com/ashutosh00710/github-readme-activity-graph)

</div>

---

## 🎯 Roadmap

| Status | Goal | Proof |
| :-: | :-- | :-- |
| ✅ | Multi-role production-style backend | NexaShop |
| ✅ | Real-time systems (WebSocket) | MealSync |
| ✅ | Secure sessions, RBAC, docs and tests | SlotSync foundation |
| 🔄 | Booking engine with double-booking protection | SlotSync next milestone |
| 🔄 | Notification pipeline | Notiflow |
| 🔄 | Docker and containerised deploys | in progress |
| 🔄 | System design patterns | in progress |
| ⏳ | AWS Cloud Practitioner | queued |
| 🌍 | Engineering role abroad (NL, AU, FI) | the mission |

---

## 🌐 Let's connect

<div align="center">

Looking for **backend / full stack** roles, locally or abroad.
<br/>Building something interesting? I'd love to hear about it.

<br/>

[![LinkedIn](https://img.shields.io/badge/Connect_on_LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/omkarswami20)
&nbsp;
[![Email](https://img.shields.io/badge/Drop_a_Mail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:omkarswami0420@gmail.com)

<br/>

<img src="https://raw.githubusercontent.com/omkarswami20/omkarswami20/output/github-contribution-grid-snake-dark.svg" alt="contribution graph snake animation"/>

<img src="https://capsule-render.vercel.app/api?type=waving&height=110&color=0:58a6ff,50:1f6feb,100:0d1117&section=footer" width="100%" alt=""/>

</div>
