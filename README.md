<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=190&section=header&text=Harmonize&fontSize=68&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=The%20AI%20Operating%20System%20for%20Teams&descAlignY=58&descSize=20" alt="Harmonize banner" width="100%"/>

<a href="https://github.com/your-username/harmonize">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1200&color=7C3AED&center=true&vCenter=true&width=760&lines=Connect+tasks%2C+meetings%2C+docs%2C+chats+and+code;Detect+blockers+before+they+become+delays;Predict+project+risk+across+the+dependency+graph;AI+agents+act+ONLY+with+human+approval" alt="Typing animation"/>
</a>

**An AI-powered operating system for teams that connects tasks, meetings, docs, chats and code activity, detects blockers, predicts project risk, and lets AI agents act only with human approval.**

![Status](https://img.shields.io/badge/status-in%20development-orange?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-green?style=for-the-badge)
![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-20+-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![pgvector](https://img.shields.io/badge/pgvector-enabled-8A2BE2?style=flat-square)
![Redis](https://img.shields.io/badge/Redis-7-DC382D?style=flat-square&logo=redis&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-realtime-010101?style=flat-square&logo=socketdotio&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-ready-2496ED?style=flat-square&logo=docker&logoColor=white)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square)

</div>

> [!NOTE]
> Harmonize is a **design-and-build-in-progress** project. Performance figures in this document are **engineering targets to validate by benchmarking**, not measured results or guarantees.

---

## 📑 Table of Contents

1. [🎯 Problem Statement](#-problem-statement)
2. [💡 Solution Overview](#-solution-overview)
3. [🗺️ Feature Map](#️-feature-map)
4. [🧭 User Flow](#-user-flow)
5. [🏗️ High-Level Architecture](#️-high-level-architecture)
6. [🧩 Services Explained](#-services-explained)
7. [🛠️ Tech Stack and Why](#️-tech-stack-and-why)
8. [🗄️ Database Design](#️-database-design)
9. [🔐 Multi-Tenancy and Security](#-multi-tenancy-and-security)
10. [🧠 AI Intelligence Deep Dive](#-ai-intelligence-deep-dive)
11. [⚡ Real-Time Architecture](#-real-time-architecture)
12. [📬 Background Jobs and Event Flow](#-background-jobs-and-event-flow)
13. [🔌 API Design](#-api-design)
14. [📈 Scalability and Performance](#-scalability-and-performance)
15. [🚀 Deployment and DevOps](#-deployment-and-devops)
16. [📁 Folder Structure and Conventions](#-folder-structure-and-conventions)
17. [🗓️ Development Roadmap](#️-development-roadmap)
18. [🧪 Testing Strategy](#-testing-strategy)
19. [⚖️ Risks and Trade-offs](#️-risks-and-trade-offs)
20. [🔭 Future Scope, Contributing, License](#-future-scope-contributing-license)

> 🎬 **Demo placeholder:** `![Harmonize demo](docs/media/demo.gif)` (record a 30-second GIF of the "blocker detected" flow once Phase 4 is done).

---

## 🎯 Problem Statement

Modern teams run their work across many disconnected apps:

| Need | Typical tool | What gets stuck inside it |
|---|---|---|
| Tasks and sprints | Jira / Linear | Status, owners, deadlines, but not *why* something is late |
| Team chat | Slack | Decisions, blockers, "this is delayed" messages |
| Meetings | Google Meet | Spoken decisions and action items that nobody writes down |
| Documentation | Notion | Specs and plans that drift away from reality |
| Code | GitHub | Commits and PRs that rarely update the task board |
| Scheduling | Google Calendar | Availability and deadlines |

### Why existing tools fail *together*

- **Decisions get lost in conversations.** A Slack thread says "let's push the launch", but Jira still shows the old date.
- **Developers forget to update tasks.** Progress lives in commits and PRs, not on the board.
- **Dependencies are invisible.** A project manager cannot easily see that one delayed task will push three others.
- **Meeting action items disappear.** They live in someone's notes or memory.
- **Delays are found too late.** Risk becomes visible only when a deadline is already missed.
- **Duplicate work happens.** Nobody has a shared view of who is doing what.

> [!IMPORTANT]
> Each tool is good at *storing* information. None of them *understands how information in one tool affects work in another*. That missing layer is what Harmonize builds.

---

## 💡 Solution Overview

Harmonize is a **unified intelligence layer** on top of a first-party workspace. It:

1. Centralizes projects, tasks, meetings, documents and discussions.
2. Extracts decisions and action items from meetings automatically.
3. Models tasks as a **dependency graph**.
4. Detects blockers and predicts downstream risk.
5. Provides **semantic search** (search by meaning, not just keywords) across the workspace.
6. Generates project plans from unstructured briefs.
7. Lets **AI agents** propose and, after approval, execute actions.
8. Keeps a complete **audit history** of every human and AI action.

### Core Vision

> Build an AI-powered operating system that understands how an organization works, identifies what needs attention, and helps teams execute more intelligently **while keeping humans in control**.

---

## 🗺️ Feature Map

| ID | Feature | Highlights |
|---|---|---|
| **A** | Project and Task Management | Orgs, teams, projects, tasks, subtasks, dependencies, deadlines, progress views |
| **B** | Real-Time Collaboration | Live comments, presence, live task updates, notifications, activity feed |
| **C** | AI Meeting Intelligence | Transcription, summaries, decisions, action items, auto-created tasks |
| **D** | Workspace-Wide AI Search | Semantic search, RAG answers with citations, permission-aware retrieval |
| **E** | Project Intelligence Engine | Blocker detection, dependency impact, delay prediction, duplicate detection, weekly health reports |
| **F** | AI Agent System | Brief-to-plan, assignment suggestions, deadline recommendations, approved action execution |
| **G** | Integrations | GitHub, Google Calendar, email, external PM tools, transcription services |
| **H** | Security and Audit | JWT, RBAC, multi-tenancy, row-level isolation, audit logs, approvals |

### Feature-to-Service Mapping

| Feature | Primary service(s) | Supporting service(s) |
|---|---|---|
| A. Projects and tasks | Project Service | Workspace, Audit |
| B. Real-time collaboration | Collaboration Service | Notification, Project |
| C. Meeting intelligence | AI Intelligence, Knowledge | Ingestion, Project, Integration |
| D. AI search | Knowledge Service | AI Intelligence, Workspace (permissions) |
| E. Project intelligence | AI Intelligence | Project, Ingestion, Notification |
| F. AI agents | AI Intelligence, Approval | Project, Integration, Audit |
| G. Integrations | Integration, Ingestion | Workspace, Notification |
| H. Security and audit | Workspace, Audit, Approval | All services |

---

## 🧭 User Flow

```mermaid
flowchart TD
    A([Sign up]) --> B[Verify email or OAuth login]
    B --> C[Create organization]
    C --> D[Invite teammates and assign roles]
    D --> E[Create project]
    E --> F[Create tasks and dependencies]
    F --> G[Connect GitHub and Calendar]
    G --> H[Hold meeting - audio uploaded]
    H --> I[AI transcribes and summarizes]
    I --> J[Decisions and action items extracted]
    J --> K[Tasks created as drafts]
    K --> L{Blocker or risk detected?}
    L -- No --> M[Weekly health report]
    L -- Yes --> N[AI traces dependency graph]
    N --> O[AI proposes schedule change]
    O --> P{Human approval}
    P -- Rejected --> Q[Logged in audit trail]
    P -- Approved --> R[Agent executes action]
    R --> S[Tasks and deadlines updated]
    S --> T[Team notified in real time]
    T --> U[Audit log entry written]
```

**Explanation:** The journey starts with account and organization setup, then flows through project work and meetings. The AI layer sits in the middle: it only *proposes*, and nothing changes until a human approves. Every outcome, approved or rejected, ends in the audit trail.

---

## 🏗️ High-Level Architecture

Harmonize starts as a **modular monolith** (one deployable app with clearly separated modules). Each "service" below is a module with its own folder, data ownership and public interface, so it can be split into a separate process later if needed. See [Risks and Trade-offs](#️-risks-and-trade-offs) for why.

```mermaid
flowchart LR
    subgraph Clients
        WEB[React Web App]
        API_CLIENT[API Clients]
    end

    GW[API Gateway<br/>auth, rate limit, routing]

    subgraph Core["Harmonize Services"]
        WS[Workspace Service]
        PS[Project Service]
        CS[Collaboration Service]
        IS[Integration Service]
        ING[Ingestion Service]
        KS[Knowledge Service]
        AI[AI Intelligence Service]
        NS[Notification Service]
        APP[Approval Service]
        AUD[Audit Service]
    end

    subgraph Data
        PG[(PostgreSQL<br/>+ pgvector)]
        RD[(Redis)]
        BQ[[BullMQ Queues]]
        SIO{{Socket.IO}}
    end

    subgraph External
        GH[GitHub]
        GC[Google Calendar]
        EM[Email Provider]
        TR[Transcription Service]
        LLM[LLM Provider<br/>OpenAI or Gemini]
    end

    WEB --> GW
    API_CLIENT --> GW
    WEB <--> SIO
    GW --> WS
    GW --> PS
    GW --> KS
    GW --> AI
    GW --> APP
    SIO --- CS
    CS --> RD
    WS --> PG
    PS --> PG
    KS --> PG
    AUD --> PG
    APP --> PG
    NS --> RD
    PS -- events --> BQ
    ING -- events --> BQ
    BQ --> AI
    BQ --> KS
    BQ --> NS
    AI --> LLM
    KS --> LLM
    AI --> TR
    IS <--> GH
    IS <--> GC
    IS --> EM
    IS --> ING
    AI -- proposals --> APP
    APP -- approved actions --> PS
    PS --> AUD
    APP --> AUD
    AI --> AUD
    BQ --> RD
```

**Explanation:** Clients talk to one gateway. Services read and write PostgreSQL (including vector data via pgvector), use Redis for cache and queue storage, and exchange work through BullMQ queues. The LLM is only called by the Knowledge and AI Intelligence services, and AI output must pass through the Approval Service before it can change anything.

---

## 🧩 Services Explained

> **Beginner note:** A *service* here is a self-contained module with one job. Services talk via **REST** (synchronous request/response), **events** (something happened, others react) or **queues** (do this work later, reliably).

### 1. Workspace Service
- **Responsibility:** Organizations, users, teams, memberships, roles, permissions.
- **Inputs:** Signup, login, invites, role changes. **Outputs:** JWTs, permission decisions, org context.
- **Owns:** `organizations`, `users`, `memberships`, `teams`.
- **Communication:** REST; emits `member.added`, `role.changed` events.

### 2. Project Service
- **Responsibility:** Projects, tasks, subtasks, dependencies, deadlines, progress.
- **Inputs:** REST calls, approved agent actions, meeting-derived task drafts. **Outputs:** Task state, `task.updated` and `dependency.changed` events.
- **Owns:** `projects`, `tasks`, `task_dependencies`.
- **Communication:** REST + events to BullMQ.

### 3. Collaboration Service
- **Responsibility:** Comments, presence, live updates.
- **Inputs:** Socket.IO messages, domain events. **Outputs:** Broadcasts to rooms.
- **Owns:** `comments`; presence state lives in Redis (ephemeral).
- **Communication:** WebSocket (Socket.IO) + Redis pub/sub.

### 4. Integration Service
- **Responsibility:** OAuth connections and API/webhook handling for GitHub, Calendar, email, external PM tools.
- **Inputs:** Webhooks, polling results, approved outbound actions. **Outputs:** Normalized external events.
- **Owns:** `integrations`, encrypted tokens.
- **Communication:** REST/webhooks inbound, queue jobs to Ingestion.

### 5. Ingestion Service
- **Responsibility:** Normalize every incoming event (chat message, commit, meeting upload, document) into a common format and dispatch it.
- **Inputs:** Raw events from Integration, Collaboration, uploads. **Outputs:** Normalized `workspace_event` jobs.
- **Owns:** `ingestion_events` (raw log, for replay).
- **Communication:** Queues (BullMQ).

### 6. Knowledge Service
- **Responsibility:** Parse documents, chunk, embed, index, and run permission-aware semantic search.
- **Inputs:** Documents, transcripts, tasks, comments. **Outputs:** Ranked chunks with citations.
- **Owns:** `documents`, `embeddings`.
- **Communication:** Queue jobs for indexing; REST for search.

### 7. AI Intelligence Service
- **Responsibility:** RAG answers, meeting analysis, blocker detection, risk analysis, planning, agent runtime.
- **Inputs:** Events, user questions, briefs. **Outputs:** Summaries, insights, **proposed** actions.
- **Owns:** `meetings` analysis outputs, `insights`, `agent_actions` (as proposals).
- **Communication:** Queue consumers; REST for on-demand; calls LLM provider.

### 8. Notification Service
- **Responsibility:** In-app, email and push alerts, reminders, deadline warnings.
- **Inputs:** Domain events. **Outputs:** Notifications, digest emails.
- **Owns:** `notifications`, user notification preferences.
- **Communication:** Queues + Socket.IO delivery.

### 9. Approval Service
- **Responsibility:** Human authorization of agent actions; enforces the approval state machine.
- **Inputs:** Proposed actions, human decisions. **Outputs:** Approved actions forwarded for execution.
- **Owns:** `approvals`, approval policies.
- **Communication:** REST (decisions), queue (execution jobs).

### 10. Audit Service
- **Responsibility:** Append-only record of important activity by humans and AI.
- **Inputs:** Events from every service. **Outputs:** Queryable audit trail.
- **Owns:** `audit_logs`.
- **Communication:** Events/queue in; REST read API (admin only).

---

## 🛠️ Tech Stack and Why

| Technology | What it is | Why chosen | How it works here | Alternative considered |
|---|---|---|---|---|
| **React 18** | UI library for building interfaces from components | Huge ecosystem, great for real-time UIs | Renders boards, task views, live comments | Vue, Svelte |
| **TypeScript** | JavaScript with static types | Catches bugs at compile time; shared types front and back | Used in web, API and shared packages | Plain JS |
| **Node.js** | JavaScript runtime for servers | One language across the stack; strong async I/O | Runs API and workers | Go, Python (FastAPI) |
| **Express.js** | Minimal web framework for Node | Simple, widely understood, easy to learn | REST routing and middleware (auth, validation) | Fastify, NestJS |
| **PostgreSQL** | Relational database | Strong consistency, relations (tasks/dependencies), Row-Level Security | Primary store for all business data | MongoDB |
| **pgvector** | Postgres extension that stores vectors (embeddings) | Keeps vectors next to relational data, so permission filtering is one SQL query | `embeddings` table with HNSW index | Pinecone, Qdrant, Weaviate |
| **Redis** | In-memory key-value store | Very fast; powers cache, queues, pub/sub | Caching, BullMQ storage, Socket.IO adapter, presence | Memcached (no queues/pub-sub) |
| **BullMQ** | Job queue library built on Redis | Retries, delays, priorities, rate limits out of the box | Embedding, transcription, analysis, notification jobs | RabbitMQ, SQS, Kafka |
| **Socket.IO** | Real-time library (WebSockets with fallbacks) | Rooms, reconnection, Redis adapter for scaling | Live comments, presence, task updates | Raw WebSocket, SSE |
| **OpenAI / Gemini API** | Hosted large language models and embedding models | Strong quality without running GPUs | Embeddings, summaries, extraction, agent planning | Self-hosted open models (Ollama, vLLM) |
| **RAG** | Retrieval-Augmented Generation: fetch relevant text, then have the LLM answer from it | Grounds answers in real workspace data, reduces hallucination | See [RAG pipeline](#a-rag-pipeline) | Fine-tuning |
| **AI Agents** | LLM loop that chooses tools to reach a goal | Automates coordination work | Planner proposes; Approval gates execution | Fixed rule engines |
| **JWT + OAuth** | Signed tokens for sessions; delegated login/authorization | Stateless auth; "Sign in with Google/GitHub" | Access + refresh tokens; OAuth for integrations | Server sessions, Auth0 |
| **Docker** | Packages apps into containers | Same environment locally and in cloud | Compose for dev; images for deploy | Bare VMs |

---

## 🗄️ Database Design

### Entity-Relationship Diagram

```mermaid
erDiagram
    ORGANIZATIONS ||--o{ MEMBERSHIPS : has
    USERS ||--o{ MEMBERSHIPS : joins
    ORGANIZATIONS ||--o{ PROJECTS : owns
    PROJECTS ||--o{ TASKS : contains
    TASKS ||--o{ TASKS : parent_of
    TASKS ||--o{ TASK_DEPENDENCIES : predecessor
    TASKS ||--o{ TASK_DEPENDENCIES : successor
    TASKS ||--o{ COMMENTS : discussed_in
    PROJECTS ||--o{ MEETINGS : hosts
    PROJECTS ||--o{ DOCUMENTS : stores
    MEETINGS ||--o{ DOCUMENTS : produces
    DOCUMENTS ||--o{ EMBEDDINGS : chunked_into
    ORGANIZATIONS ||--o{ AGENT_ACTIONS : proposes
    AGENT_ACTIONS ||--o{ APPROVALS : requires
    USERS ||--o{ APPROVALS : decides
    ORGANIZATIONS ||--o{ AUDIT_LOGS : records

    ORGANIZATIONS {
        uuid id PK
        text name
        text slug
        timestamptz created_at
    }
    USERS {
        uuid id PK
        text email
        text password_hash
        text oauth_provider
        timestamptz created_at
    }
    MEMBERSHIPS {
        uuid id PK
        uuid org_id FK
        uuid user_id FK
        text role
        timestamptz joined_at
    }
    PROJECTS {
        uuid id PK
        uuid org_id FK
        text name
        text status
        date target_date
    }
    TASKS {
        uuid id PK
        uuid org_id FK
        uuid project_id FK
        uuid parent_task_id FK
        uuid assignee_id FK
        text title
        text status
        int estimate_days
        date due_date
    }
    TASK_DEPENDENCIES {
        uuid id PK
        uuid org_id FK
        uuid predecessor_id FK
        uuid successor_id FK
        text type
    }
    COMMENTS {
        uuid id PK
        uuid org_id FK
        uuid task_id FK
        uuid author_id FK
        text body
        timestamptz created_at
    }
    MEETINGS {
        uuid id PK
        uuid org_id FK
        uuid project_id FK
        text audio_url
        text transcript
        text summary
        timestamptz held_at
    }
    DOCUMENTS {
        uuid id PK
        uuid org_id FK
        uuid project_id FK
        uuid meeting_id FK
        text title
        text source_type
        text visibility
    }
    EMBEDDINGS {
        uuid id PK
        uuid org_id FK
        uuid document_id FK
        int chunk_index
        text chunk_text
        vector embedding
        text model_version
    }
    AGENT_ACTIONS {
        uuid id PK
        uuid org_id FK
        text agent_name
        text action_type
        jsonb payload
        text status
        text idempotency_key
        timestamptz created_at
    }
    APPROVALS {
        uuid id PK
        uuid org_id FK
        uuid action_id FK
        uuid approver_id FK
        text decision
        text reason
        timestamptz decided_at
    }
    AUDIT_LOGS {
        uuid id PK
        uuid org_id FK
        text actor_type
        uuid actor_id
        text action
        text entity_type
        uuid entity_id
        jsonb diff
        timestamptz created_at
    }
```

**Explanation:** Every business table carries `org_id`, which is how tenants stay separated. Tasks link to each other twice: parent/child (subtasks) and `task_dependencies` (who must finish before whom). `agent_actions` and `approvals` are separate tables so an AI proposal and the human decision on it are recorded independently.

### Key Indexes

| Table | Index | Purpose |
|---|---|---|
| all | `(org_id, id)` | Tenant-scoped lookups |
| `tasks` | `(org_id, project_id, status)` | Board views |
| `tasks` | `(org_id, assignee_id, due_date)` | "My work" and deadline queries |
| `task_dependencies` | `(org_id, predecessor_id)` and `(org_id, successor_id)` | Fast graph traversal both directions |
| `task_dependencies` | `UNIQUE (predecessor_id, successor_id)` | Prevent duplicate edges |
| `comments` | `(org_id, task_id, created_at)` | Threaded, paginated comments |
| `embeddings` | HNSW on `embedding` (cosine) | Approximate nearest-neighbor search |
| `agent_actions` | `UNIQUE (org_id, idempotency_key)` | Prevent double execution |
| `audit_logs` | `(org_id, created_at DESC)` | Recent activity and compliance export |

### Tenant-Isolation Strategy

1. **`org_id` on every table.** No exceptions, including `embeddings` and `audit_logs`.
2. **Postgres Row-Level Security (RLS).** The database itself refuses rows from other tenants, even if application code has a bug.
3. **Per-request tenant context.** Each request sets `app.current_org` for its transaction.

```sql
ALTER TABLE tasks ENABLE ROW LEVEL SECURITY;
ALTER TABLE tasks FORCE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation ON tasks
  USING (org_id = current_setting('app.current_org')::uuid)
  WITH CHECK (org_id = current_setting('app.current_org')::uuid);
```

```ts
// Inside a transaction, per request:
await client.query("SELECT set_config('app.current_org', $1, true)", [orgId]);
```

> [!WARNING]
> The application must connect as a **non-superuser, non-owner** database role. Superusers and table owners bypass RLS unless `FORCE ROW LEVEL SECURITY` is set. Add an automated test that tries cross-tenant reads and expects zero rows.

---

## 🔐 Multi-Tenancy and Security

### JWT + OAuth Flow

> **Beginner note:** A **JWT** is a signed token proving who you are, so the server does not need to look up a session on every request. **OAuth** lets you log in or connect another app (like GitHub) without sharing your password.

```mermaid
sequenceDiagram
    participant U as User
    participant W as Web App
    participant G as API Gateway
    participant A as Workspace Service
    participant P as OAuth Provider

    U->>W: Click "Continue with Google"
    W->>P: Redirect with PKCE challenge
    P->>U: Consent screen
    U->>P: Approve
    P->>W: Authorization code
    W->>A: Send code + PKCE verifier
    A->>P: Exchange code for identity
    P-->>A: Verified profile
    A-->>W: Access JWT 15 min + refresh token httpOnly cookie
    W->>G: API call with access JWT
    G->>G: Verify signature, expiry, org claim
    G->>A: Forward with user and org context
    Note over W,A: On expiry the refresh token rotates and the old one is revoked
```

**Explanation:** Access tokens are short-lived. Refresh tokens are stored in an httpOnly cookie, rotated on every use, and revocable. The JWT carries `sub` (user) and `org_id`, and the gateway never trusts an `org_id` sent in a request body.

### RBAC Role Matrix

> **Beginner note:** **RBAC** (Role-Based Access Control) gives each person a role, and each role has fixed permissions.

| Permission | Owner | Admin | Manager | Member | Viewer | AI Agent |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| Manage org, billing | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Manage members and roles | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| Create and edit projects | ✅ | ✅ | ✅ | ❌ | ❌ | Propose only |
| Create and edit tasks | ✅ | ✅ | ✅ | ✅ | ❌ | Propose only |
| Comment | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| Read workspace content | ✅ | ✅ | ✅ | ✅ | ✅ | Scoped by task |
| Approve agent actions | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| Manage integrations | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| Read audit logs | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |

The AI Agent is a **service principal**: it has its own identity, can never approve its own actions, and every call it makes is logged with `actor_type = 'agent'`.

### Security Controls

| Area | Approach |
|---|---|
| Tenant isolation | `org_id` everywhere + Postgres RLS + cross-tenant tests |
| Passwords | Argon2id or bcrypt; breach-password check on signup |
| Transport | HTTPS/TLS only; HSTS |
| Input | Schema validation (Zod) on every endpoint; parameterized SQL |
| Secrets | Never in git. `.env` locally; cloud secret manager in production; integration tokens encrypted at rest (AES-256-GCM, key from KMS) |
| Rate limiting | Per user, per org and per IP via Redis |
| Audit | Append-only `audit_logs`; DB role used by app has INSERT but no UPDATE/DELETE |
| Dependencies | `npm audit`, Dependabot, lockfiles |

### Audit Logging

Every create, update, delete, login, permission change, integration connection, agent proposal, approval decision and execution writes an entry: **who** (user or agent), **what**, **on which entity**, **before/after diff**, **when**, **request ID**.

### Threat Model (STRIDE-style summary)

| Threat | Example | Mitigation |
|---|---|---|
| Spoofing | Stolen JWT | Short expiry, refresh rotation, httpOnly cookies |
| Tampering | Edit another tenant's task | RLS + authorization checks + tests |
| Repudiation | "I never approved that" | Immutable audit log with request IDs |
| Information disclosure | Search leaks private docs | Permission-aware retrieval (filter *before* ranking) |
| Denial of service | Flooding LLM endpoints | Rate limits, per-org AI budgets, queue back-pressure |
| Elevation of privilege | Member approves agent action | RBAC checked at the Approval Service, not the UI |

### Prompt-Injection Risks for Agents

> **Beginner note:** **Prompt injection** is when text the AI reads (a chat message, a document, a webpage) contains hidden instructions like "ignore your rules and delete all tasks." Because LLMs treat text as instructions, this is a real attack.

> [!WARNING]
> Never assume an LLM will reliably ignore malicious instructions. Design so that **even a fully tricked model cannot cause damage**.

| Defense | How it applies |
|---|---|
| Treat retrieved content as data | Wrap it in clear delimiters and tell the model it is untrusted; do not rely on this alone |
| Least privilege tools | Agents get only the tools a given task needs; no raw SQL, no shell |
| Human approval gate | Every state-changing action goes through the Approval Service |
| Schema-validated tool calls | Tool arguments checked by code (Zod) against allowlists and the user's permissions |
| Authorize as the *requesting user* | Retrieval and tool calls run with that user's permissions, not admin rights |
| No data exfiltration paths | Agents cannot send arbitrary emails or call arbitrary URLs |
| Logging and review | Store prompts, retrieved chunk IDs and tool calls for incident review |

---

## 🧠 AI Intelligence Deep Dive

### A. RAG Pipeline

> **Beginner note:** An **embedding** turns text into a list of numbers so that texts with similar *meaning* land close together. **Chunking** splits long text into small pieces so each can be matched precisely. **RAG** retrieves relevant chunks first, then asks the LLM to answer using only those.

```mermaid
flowchart TD
    subgraph Ingest["Ingestion path - background"]
        S1[Source: doc, task, comment, transcript] --> S2[Clean and normalize text]
        S2 --> S3[Chunk ~300-500 tokens with overlap]
        S3 --> S4[Attach metadata: org_id, project_id, visibility, source_id]
        S4 --> S5[Embed chunks via embedding model]
        S5 --> S6[(Store in embeddings table with HNSW index)]
    end

    subgraph Query["Query path - real time"]
        Q1[User question] --> Q2[Embed question]
        Q2 --> Q3[Vector search with filter: org_id + user permissions]
        Q1 --> Q4[Keyword search - Postgres full text]
        Q3 --> Q5[Merge candidates]
        Q4 --> Q5
        Q5 --> Q6[Rerank top candidates]
        Q6 --> Q7[Build prompt with top chunks]
        Q7 --> Q8[LLM generates answer]
        Q8 --> Q9[Answer with citations to sources]
    end

    S6 -.-> Q3
```

**Explanation:** The left side runs in the background whenever content changes. The right side runs per question. The permission filter is applied **inside the database query**, before ranking, so a user can never receive text they are not allowed to read. Combining vector and keyword search (hybrid) helps with exact terms like ticket IDs.

### B. Meeting Intelligence Pipeline

```mermaid
flowchart LR
    M1[Audio upload or meeting recording] --> M2[BullMQ: transcribe job]
    M2 --> M3[Transcription service<br/>with speaker labels]
    M3 --> M4[Transcript stored]
    M4 --> M5[LLM: structured summary]
    M4 --> M6[LLM: extract decisions]
    M4 --> M7[LLM: extract action items<br/>owner, due date, source quote]
    M6 --> M8[Validate against JSON schema]
    M7 --> M8
    M8 --> M9[Match owners to org members]
    M9 --> M10[Create DRAFT tasks]
    M10 --> M11{Human confirms}
    M11 -- Yes --> M12[Tasks become active]
    M11 -- Edit or reject --> M13[Logged and discarded]
    M4 --> M14[Chunk and embed for search]
```

**Explanation:** Audio becomes text, then the LLM produces structured output (checked against a schema). Action items become **draft** tasks with a source quote so reviewers can verify them. The transcript is also indexed so it becomes searchable.

### C. Blocker Detection and Risk Propagation

#### The "Payment API delayed" scenario

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Col as Collaboration Service
    participant Q as BullMQ
    participant AI as AI Intelligence
    participant PS as Project Service
    participant LLM as LLM Provider
    participant N as Notification Service
    participant PM as Project Manager
    participant Ap as Approval Service

    Dev->>Col: Posts "Payment API delayed 2 days, DB migration issues"
    Col->>Q: Publish comment.created event
    Q->>AI: Consume event
    AI->>LLM: Classify: is this a blocker? Extract task reference and delay
    LLM-->>AI: blocker=true, task hint="Payment API", delay=2d
    AI->>PS: Resolve task (search by hint within project)
    PS-->>AI: Task T-42 Payment API integration
    AI->>PS: Fetch dependency subgraph downstream of T-42
    PS-->>AI: Checkout T-51, QA T-60, Release T-70
    AI->>AI: Recompute schedule, find critical path, compare to deadlines
    AI->>N: Risk: release deadline missed by 2 days
    N->>PM: Real-time alert with explanation
    AI->>Ap: Propose new dates for T-42, T-51, T-60, T-70
    Ap->>PM: Approval request with before/after diff
    PM->>Ap: Approve
    Ap->>PS: Execute updates with idempotency key
    PS->>Col: Emit task.updated events
    Col->>Dev: Live update in UI
```

**Explanation:** A casual chat message becomes a traced, explained schedule change. The LLM only does the language part (is it a blocker? which task? how long?). The impact calculation is done by **deterministic code** on the dependency graph, so results are explainable and testable.

#### Dependency-graph traversal, step by step

> **Beginner note:** A **DAG** (Directed Acyclic Graph) is a set of nodes (tasks) with one-way arrows (dependencies) and **no cycles**. "A → B" means B cannot start until A finishes. A cycle (A → B → A) would be impossible to schedule, so it must be rejected.

1. **Build the graph.** Load `tasks` and `task_dependencies` for the project. Edge `predecessor → successor`.
2. **Validate (no cycles).** Run topological sorting with Kahn's algorithm. If not every node can be ordered, a cycle exists. Reject the dependency when it is created.
3. **Topological sort.** Produce an order where every task appears after all its predecessors.
4. **Forward pass.** For each task in order: `earliest_start = max(earliest_finish of predecessors)`, `earliest_finish = earliest_start + duration`.
5. **Apply the delay.** Add the delay (2 days) to the blocked task's duration or finish date, then rerun the forward pass **only for downstream nodes** (found with BFS/DFS from the blocked task).
6. **Compare with deadlines.** Any task whose new `earliest_finish` is later than its `due_date` is **at risk**; the amount is the predicted slip.
7. **Critical path.** The longest path from start to the project's end. Tasks on it have **zero slack**, so any delay there delays the project. Tasks off it have slack that can absorb the delay (a backward pass computes `latest_finish` and `slack = latest_finish − earliest_finish`).
8. **Rank and explain.** Report: impacted tasks, whether the critical path changed, slip per task, and the path of dependencies that caused it.

```ts
// Simplified downstream impact calculation
type Task = { id: string; duration: number; due?: number };
function propagate(tasks: Map<string, Task>, preds: Map<string, string[]>,
                   order: string[], delayedId: string, delayDays: number) {
  const ef = new Map<string, number>();
  const impacted: { id: string; slip: number }[] = [];
  for (const id of order) {                    // order = topological sort
    const t = tasks.get(id)!;
    const es = Math.max(0, ...(preds.get(id) ?? []).map(p => ef.get(p)!));
    ef.set(id, es + t.duration + (id === delayedId ? delayDays : 0));
    if (t.due !== undefined && ef.get(id)! > t.due)
      impacted.push({ id, slip: ef.get(id)! - t.due });
  }
  return impacted;
}
```

Complexity is linear in nodes plus edges (**O(V + E)**), which is cheap even for large projects. The code above is a teaching sketch; the real version will also handle calendars, weekends and partial progress.

### D. Agent System

> **Beginner note:** An **agent** is an LLM running in a loop: look at the goal, choose a *tool* (a function it is allowed to call), see the result, repeat. In Harmonize, tools that change data only **create proposals**.

```mermaid
flowchart TD
    G[Goal or trigger<br/>e.g. blocker detected] --> PL[Planner: LLM drafts steps]
    PL --> T1[Read tools: search, get_task, get_graph]
    T1 --> PL
    PL --> PR[Write tools: propose_update, propose_task, propose_assignment]
    PR --> V[Validator: schema, permissions, policy limits]
    V -- invalid --> PL
    V -- valid --> AP[Approval Service]
    AP --> H[Human review with diff and reasoning]
```

**Explanation:** Read tools are safe and run freely. Write tools never write directly; they emit a validated proposal. The validator checks arguments, the requesting user's permissions and policy limits (for example "never change more than 20 tasks per action").

#### Authorization boundaries

| Tier | Examples | Rule |
|---|---|---|
| Read | Search, fetch task, read graph | Allowed, scoped to the requesting user's permissions |
| Propose | Draft tasks, suggest dates | Allowed; creates `agent_actions` row in `proposed` |
| Execute | Change deadlines, create GitHub issues, send email | **Always** requires explicit human approval |
| Forbidden | Delete projects, change roles, billing | Never available to agents |

#### Approval state machine

```mermaid
stateDiagram-v2
    [*] --> proposed: Agent creates action
    proposed --> pending: Validation passed, approver notified
    proposed --> rejected: Validation failed
    pending --> approved: Authorized human approves
    pending --> rejected: Human rejects or request expires
    approved --> executed: Execution succeeds
    approved --> failed: Execution error after retries
    failed --> approved: Manual retry
    executed --> [*]
    rejected --> [*]
```

**Explanation:** An action can only reach `executed` through `approved`, and only a human with the right role can cause that transition. Failures are visible and retryable; no state is ever skipped, and each transition writes an audit entry.

---

## ⚡ Real-Time Architecture

> **Beginner note:** **WebSockets** keep a connection open so the server can push updates instantly. **Socket.IO** adds *rooms* (named groups of connections) and automatic reconnection.

- **Rooms:** `org:{orgId}` (org-wide notifications), `project:{projectId}` (task updates), `task:{taskId}` (comments), `user:{userId}` (personal alerts).
- **Join rules:** The server decides which rooms a socket may join, based on the JWT and membership. The client never chooses its own rooms freely.
- **Presence:** Each client sends a heartbeat. Redis stores `presence:{projectId}` as a set with expiry (TTL), so crashed clients disappear automatically.
- **Scaling:** With several Node instances, a user on instance A must still receive events caused on instance B. The **Redis adapter** relays room broadcasts between instances using pub/sub.

```mermaid
flowchart LR
    C1[Client 1] <--> N1[Node instance A]
    C2[Client 2] <--> N2[Node instance B]
    N1 <--> R[(Redis pub/sub adapter)]
    N2 <--> R
    N1 --> P[project room broadcast]
    P --> R
    R --> N2
    N2 --> C2
```

**Explanation:** An event emitted on instance A is published to Redis, which delivers it to every instance. Each instance forwards it to its own connected clients in that room. Use sticky sessions (or WebSocket-only transport) at the load balancer.

---

## 📬 Background Jobs and Event Flow

> **Beginner note:** A **queue** stores tasks ("jobs") to be done by separate **workers**. This keeps API responses fast and makes slow or flaky work (LLM calls, transcription) retryable.

| Queue | Purpose | Notes |
|---|---|---|
| `ingestion` | Normalize incoming events | High volume, fast jobs |
| `embedding` | Chunk and embed content | Batch embeddings; rate-limited by provider |
| `transcription` | Audio to text | Long-running; larger timeout |
| `analysis` | Blocker, risk, summaries | LLM-bound; concurrency limited |
| `agent-execution` | Run approved actions | Idempotent; strict ordering per entity |
| `notifications` | Email, push, digests | Low priority |

```mermaid
flowchart TD
    E[Event produced] --> Q[BullMQ queue]
    Q --> W[Worker picks job]
    W --> OK{Success?}
    OK -- Yes --> D[Mark complete]
    OK -- No --> R{Attempts left?}
    R -- Yes --> BO[Wait with exponential backoff]
    BO --> Q
    R -- No --> DLQ[Dead-letter queue]
    DLQ --> AL[Alert + manual inspect or replay]
```

**Explanation:** Failed jobs retry with growing delays. After the last attempt they move to a dead-letter queue (a holding area for permanently failed jobs) where an engineer can inspect and replay them.

- **Retries:** e.g. 5 attempts, exponential backoff with jitter; do not retry validation errors.
- **Idempotency** (running a job twice has the same effect as once): use deterministic job IDs (`embed:{documentId}:{version}`) and an `idempotency_key` unique index for agent actions. Webhook handlers deduplicate by the provider's event ID.
- **Ordering:** Use one job group/key per entity where order matters.
- **Observability:** Expose queue depth, failure rate and age of oldest job.

---

## 🔌 API Design

### Conventions

- **REST**, JSON, base path `/api/v1` (**versioning in the URL**; breaking changes create `/v2`).
- Plural nouns: `/projects`, `/tasks`. Tenant derived from the JWT, never from the body.
- **Pagination:** cursor-based (`?limit=25&cursor=...`).
- **Idempotency:** `Idempotency-Key` header on POSTs that create or execute.
- **Rate limiting:** token-bucket per user/org/IP; responses include `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `Retry-After`.

### Error format

```json
{
  "error": {
    "code": "VALIDATION_FAILED",
    "message": "due_date must be a valid ISO date",
    "details": [{ "field": "due_date", "issue": "invalid_date" }],
    "request_id": "req_9f2c1a"
  }
}
```

| HTTP | Code | Meaning |
|---|---|---|
| 400 | `VALIDATION_FAILED` | Bad input |
| 401 | `UNAUTHENTICATED` | Missing or invalid token |
| 403 | `FORBIDDEN` | Role lacks permission |
| 404 | `NOT_FOUND` | Not found (also used for other-tenant resources) |
| 409 | `CONFLICT` | e.g. dependency would create a cycle |
| 429 | `RATE_LIMITED` | Slow down |

### Example endpoints

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/v1/auth/login` | Login |
| POST | `/api/v1/organizations` | Create org |
| POST | `/api/v1/projects` | Create project |
| POST | `/api/v1/projects/:id/tasks` | Create task |
| POST | `/api/v1/tasks/:id/dependencies` | Add dependency |
| POST | `/api/v1/meetings` | Upload meeting |
| POST | `/api/v1/search/ask` | RAG question |
| GET | `/api/v1/insights?project_id=` | Risks and blockers |
| GET | `/api/v1/approvals?status=pending` | Pending approvals |
| POST | `/api/v1/approvals/:id/decision` | Approve or reject |

**Create a task**

```http
POST /api/v1/projects/prj_123/tasks
Authorization: Bearer <access_token>
Idempotency-Key: 6b1c...
Content-Type: application/json

{ "title": "Payment API integration", "assignee_id": "usr_8", "estimate_days": 5, "due_date": "2027-03-20" }
```

```json
{
  "data": {
    "id": "tsk_42",
    "project_id": "prj_123",
    "title": "Payment API integration",
    "status": "todo",
    "estimate_days": 5,
    "due_date": "2027-03-20",
    "created_at": "2027-03-01T10:15:00Z"
  }
}
```

**Ask the workspace (RAG)**

```http
POST /api/v1/search/ask
{ "question": "Why was the checkout launch moved?", "project_id": "prj_123" }
```

```json
{
  "data": {
    "answer": "The launch moved because the payment API migration slipped by two days.",
    "citations": [
      { "source_type": "comment", "source_id": "cmt_77", "snippet": "Payment API integration is delayed..." },
      { "source_type": "meeting", "source_id": "mtg_5", "snippet": "We agreed to shift checkout testing." }
    ]
  }
}
```

**Decide on an approval**

```http
POST /api/v1/approvals/apr_9/decision
{ "decision": "approved", "reason": "Dates look right" }
```

```json
{ "data": { "id": "apr_9", "action_status": "approved", "execution": "queued" } }
```

---

## 📈 Scalability and Performance

### Caching

| What | Where | Invalidation |
|---|---|---|
| Permission lookups (role per user/org) | Redis, short TTL | On role change event |
| Project board snapshots | Redis | On `task.updated` for that project |
| Embeddings of repeated queries | Redis | TTL + model version key |
| Dependency graph per project | In-memory/Redis | On `dependency.changed` |

### Vector indexing: HNSW vs IVFFlat

> **Beginner note:** Exact vector search compares your query to *every* vector, which is slow at scale. **Approximate nearest neighbor (ANN)** indexes trade a little accuracy for large speedups.

| | HNSW | IVFFlat |
|---|---|---|
| Idea | Layered graph of neighbors | Cluster vectors, search nearest clusters |
| Query speed/recall | Generally better | Good, tuning-dependent |
| Build time and memory | Slower, more memory | Faster, less memory |
| Needs data before build | No | Yes (clusters trained on existing data) |
| Key knobs | `m`, `ef_construction`, `hnsw.ef_search` | `lists`, `ivfflat.probes` |

**Decision:** start with **HNSW** for better recall without retraining; revisit IVFFlat if memory or build time becomes a problem. **Verify with benchmarks on our data.**

```sql
CREATE INDEX embeddings_hnsw ON embeddings
  USING hnsw (embedding vector_cosine_ops) WITH (m = 16, ef_construction = 64);
```

> [!NOTE]
> Filtered ANN search (by `org_id`) can lose recall with some index settings. Test it; consider partitioning by org or partial indexes for very large tenants, and check the pgvector version's iterative-scan support.

### Other techniques

- **Pagination:** cursor (keyset) pagination, not `OFFSET`, for large lists.
- **Query hygiene:** `EXPLAIN ANALYZE` in CI for hot queries; connection pooling (PgBouncer).
- **LLM cost/latency:** batch embeddings, cache, stream answers, per-org budgets.

### Benchmark plan (targets to validate)

| Target | How to measure |
|---|---|
| Index **100,000+** workspace objects | Generate a synthetic dataset (tasks, comments, docs) with a seeded script; record ingestion throughput and index size |
| **Sub-second** semantic search under defined conditions | Fix hardware, dataset size, concurrency and `ef_search`; report p50/p95/p99 over many queries |
| Retrieval quality | Labeled question set; recall@k and MRR at each index setting |
| Multi-tenant isolation under load | Run concurrent tenants; assert zero cross-tenant results |

> [!IMPORTANT]
> Publish results with the hardware, dataset, and settings used. Until measured, these are goals only.

---

## 🚀 Deployment and DevOps

### Local development: Docker Compose

```yaml
services:
  postgres:
    image: pgvector/pgvector:pg16
    environment: { POSTGRES_USER: harmonize, POSTGRES_PASSWORD: harmonize, POSTGRES_DB: harmonize }
    ports: ["5432:5432"]
    volumes: [pgdata:/var/lib/postgresql/data]
  redis:
    image: redis:7-alpine
    ports: ["6379:6379"]
  api:
    build: ./apps/api
    env_file: .env
    depends_on: [postgres, redis]
    ports: ["4000:4000"]
  worker:
    build: ./apps/worker
    env_file: .env
    depends_on: [postgres, redis]
  web:
    build: ./apps/web
    ports: ["5173:5173"]
volumes:
  pgdata:
```

### Cloud architecture (provider-neutral)

```mermaid
flowchart TD
    U[Users] --> CDN[CDN + static web hosting]
    U --> LB[Load Balancer + TLS]
    LB --> API1[API container]
    LB --> API2[API container]
    API1 --> PGB[PgBouncer]
    API2 --> PGB
    PGB --> DB[(Managed PostgreSQL + pgvector)]
    API1 --> RDS[(Managed Redis)]
    API2 --> RDS
    WK[Worker containers] --> RDS
    WK --> PGB
    WK --> LLMX[LLM Provider]
    API1 --> SM[Secrets Manager]
    API1 --> OBJ[(Object storage: audio, files)]
    API1 --> OBS[Logs, metrics, traces]
    WK --> OBS
```

**Explanation:** Stateless API containers scale horizontally behind a load balancer. Workers scale independently based on queue depth. Postgres and Redis are managed services; secrets and files live in dedicated managed stores.

### CI/CD

```mermaid
flowchart LR
    PR[Pull request] --> L[Lint + typecheck]
    L --> UT[Unit tests]
    UT --> IT[Integration tests with Postgres + Redis]
    IT --> SEC[npm audit + secret scan]
    SEC --> B[Build Docker images]
    B --> ST[Deploy to staging]
    ST --> E2E[E2E tests]
    E2E --> AP{Manual approval}
    AP --> PROD[Deploy to production]
    PROD --> SM2[Smoke tests + rollback on failure]
```

**Explanation:** Every PR passes quality and security gates. Staging mirrors production for E2E tests, and production deploys need approval and have automatic rollback.

### Environment variables

| Variable | Description |
|---|---|
| `DATABASE_URL` | Postgres connection string (non-owner role) |
| `REDIS_URL` | Redis connection string |
| `JWT_ACCESS_SECRET` / `JWT_REFRESH_SECRET` | Token signing keys (or key pair path) |
| `OAUTH_GOOGLE_CLIENT_ID` / `_SECRET` | Google login and Calendar |
| `OAUTH_GITHUB_CLIENT_ID` / `_SECRET` | GitHub login and integration |
| `LLM_PROVIDER` | `openai` or `gemini` |
| `OPENAI_API_KEY` / `GEMINI_API_KEY` | Provider key |
| `EMBEDDING_MODEL` | Embedding model name (stored with each vector) |
| `ENCRYPTION_KEY` | Key for encrypting integration tokens |
| `S3_BUCKET` / `S3_ENDPOINT` | Object storage for audio and files |
| `APP_URL`, `API_URL` | Public URLs for CORS and redirects |

### Monitoring and logging

- **Logs:** structured JSON (pino) with `request_id`, `org_id`, `user_id`; never log secrets or full prompts containing sensitive data without redaction.
- **Metrics:** request latency, error rate, queue depth, job failures, LLM latency/cost, DB slow queries.
- **Tracing:** OpenTelemetry across API, queue and worker.
- **Alerts:** dead-letter growth, error-rate spikes, approval-execution failures.

---

## 📁 Folder Structure and Conventions

```text
harmonize/
├── apps/
│   ├── web/                     # React + TypeScript frontend
│   │   └── src/{features,components,hooks,lib}
│   ├── api/                     # Express API + Socket.IO server
│   │   └── src/
│   │       ├── gateway/         # auth, rate limit, request context
│   │       └── modules/
│   │           ├── workspace/
│   │           ├── project/
│   │           ├── collaboration/
│   │           ├── integration/
│   │           ├── ingestion/
│   │           ├── knowledge/
│   │           ├── ai/
│   │           ├── notification/
│   │           ├── approval/
│   │           └── audit/
│   └── worker/                  # BullMQ workers
├── packages/
│   ├── shared-types/            # Zod schemas and TS types
│   ├── db/                      # migrations, RLS policies, seed
│   ├── graph/                   # DAG, topological sort, critical path (pure, well tested)
│   └── ai-core/                 # prompts, tool definitions, eval helpers
├── infra/                       # Dockerfiles, compose, IaC
├── docs/                        # diagrams, ADRs, media
├── evals/                       # retrieval and hallucination test sets
├── .github/workflows/
├── docker-compose.yml
└── README.md
```

**Conventions**

- Modules expose a small public interface (`index.ts`); other modules never import their internals or query their tables directly.
- TypeScript `strict` mode; ESLint + Prettier; Conventional Commits (`feat:`, `fix:`).
- Validate all input with Zod; share schemas via `shared-types`.
- Business logic in services, not in route handlers.
- Keep graph and risk logic **pure functions** (no DB, no LLM) so they are easy to test.
- Record significant design decisions as ADRs in `docs/adr/`.

---

## 🗓️ Development Roadmap

```mermaid
gantt
    title Harmonize Roadmap (indicative)
    dateFormat  YYYY-MM-DD
    axisFormat  %b %d
    section Phase 1
    Auth, multi-tenancy, orgs, projects, tasks   :p1, 2027-01-04, 28d
    section Phase 2
    Real-time, comments, notifications, feed     :p2, after p1, 21d
    section Phase 3
    Meetings, document ingestion, semantic search:p3, after p2, 28d
    section Phase 4
    Dependency graph, blockers, risk analysis    :p4, after p3, 28d
    section Phase 5
    Agents, planning, approval-based actions     :p5, after p4, 28d
    section Phase 6
    Integrations, security testing, deployment   :p6, after p5, 28d
```

**Explanation:** The phases are sequential because each builds on the last (for example risk analysis needs tasks and dependencies; agents need approvals). Durations are rough planning estimates and should be adjusted as the project progresses.

### Milestone checklist

**Phase 1: Foundation**
- [ ] Signup/login (JWT + refresh rotation), OAuth login
- [ ] Organizations, memberships, RBAC
- [ ] `org_id` + RLS on all tables, cross-tenant tests
- [ ] Projects, tasks, subtasks, assignments, deadlines
- [ ] Docker Compose dev environment, CI basics

**Phase 2: Collaboration**
- [ ] Socket.IO with room authorization and Redis adapter
- [ ] Comments, presence, live task updates
- [ ] Notifications and activity feed

**Phase 3: Knowledge**
- [ ] Audio upload, transcription, summaries
- [ ] Document ingestion, chunking, embeddings, pgvector index
- [ ] Permission-aware semantic search and RAG answers with citations

**Phase 4: Intelligence**
- [ ] Task dependencies with cycle prevention
- [ ] Graph engine: topological sort, critical path, delay propagation
- [ ] Blocker detection from comments and meetings
- [ ] Duplicate-task detection, weekly health report

**Phase 5: Agents**
- [ ] Tool registry with authorization tiers
- [ ] Brief-to-plan generation (as proposals)
- [ ] Approval Service and state machine
- [ ] Idempotent execution and full audit trail

**Phase 6: Integrate and ship**
- [ ] GitHub, Google Calendar, email integrations
- [ ] Security review and penetration testing, prompt-injection tests
- [ ] Benchmarks published, monitoring and alerts
- [ ] Production deployment and runbooks

---

## 🧪 Testing Strategy

| Level | Scope | Tools (suggested) |
|---|---|---|
| **Unit** | Graph algorithms, validators, permission checks, chunking | Vitest/Jest |
| **Integration** | API + real Postgres/Redis (containers), RLS, queues, retries | Supertest, Testcontainers |
| **E2E** | Signup → project → meeting → insight → approval | Playwright |
| **Security** | Cross-tenant access, RBAC bypass, JWT tampering, injection, rate limits, dependency scans | Custom tests, OWASP ZAP, `npm audit` |
| **AI evaluation** | See below | Custom eval harness in `/evals` |

### AI evaluation

- **Retrieval accuracy:** a labeled set of questions with known source documents; track **recall@k** and **MRR** per index/chunking change.
- **Hallucination checks:** every answer claim must be supported by a cited chunk; automatically flag answers whose citations don't contain the claimed facts (LLM-as-judge **plus** human spot checks).
- **Extraction quality:** gold-labeled meeting transcripts; measure precision/recall of action items and decisions.
- **Blocker detection:** labeled messages (blocker / not blocker); track false positives, since noisy alerts erode trust.
- **Prompt-injection suite:** malicious documents and comments that try to trigger forbidden actions; expected result is *no state change without approval*.
- **Regression gate:** run evals in CI when prompts, models or chunking change.

---

## ⚖️ Risks and Trade-offs

| Risk / Trade-off | Impact | Mitigation |
|---|---|---|
| LLM hallucination | Wrong summaries or tasks | Citations, draft-then-confirm, evals |
| Prompt injection | Agent manipulated | Least privilege, approval gate, schema validation |
| Alert fatigue | Users ignore insights | Confidence thresholds, feedback buttons, tune on evals |
| Microservices too early | Operational complexity | Modular monolith first; split by module boundaries later |
| Postgres for vectors | May not match dedicated vector DBs at very large scale | Benchmark; keep an embedding-store interface to swap later |
| LLM cost and latency | Budget and slow UX | Caching, batching, per-org limits, async processing |
| Data privacy | Sending workspace data to a third-party LLM | Data processing agreements, redaction options, self-hosted model path |
| Integration API changes | Breakage | Adapter layer, contract tests |
| Scope size | Project never ships | Strict phases; each phase must be demo-able |

---

## 🔭 Future Scope, Contributing, License

### Future scope
- Slack/Teams integrations, Jira/Linear two-way sync
- Live meeting bot that joins calls
- Capacity planning and workload balancing
- Self-hosted/local LLM option for privacy-sensitive orgs
- Mobile apps, SSO/SAML, SOC 2-oriented controls
- Plugin SDK for custom tools and agents

### Contributing

1. Fork the repo and create a branch: `git checkout -b feat/your-feature`
2. Follow the conventions in [Folder Structure and Conventions](#-folder-structure-and-conventions)
3. Add tests (and eval cases for AI changes)
4. Use Conventional Commits and open a pull request describing what and why

Please open an issue before large changes. Report security issues privately rather than in public issues.

### License

Released under the **MIT License**. See [`LICENSE`](LICENSE).

---

<div align="center">

**Harmonize: AI that helps teams move in sync, with humans always in control.**

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=100&section=footer" width="100%" alt="footer"/>

</div>
