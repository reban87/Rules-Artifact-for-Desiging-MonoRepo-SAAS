# Rules-Artifact-for-Desiging-MonoRepo-SAAS

# The Complete SaaS Architecture Blueprint
## FastAPI + PostgreSQL + AI Agents — Solo Developer Edition

Everything you need to decide **before writing a single line of code**.

---

## Table of Contents

1. [Project Structure & Monorepo Layout](#1-project-structure--monorepo-layout)
2. [Database Design & ORM Strategy](#2-database-design--orm-strategy)
3. [Authentication & Authorization](#3-authentication--authorization)
4. [Multi-Tenancy Architecture](#4-multi-tenancy-architecture)
5. [API Design & Versioning](#5-api-design--versioning)
6. [Service Layer & Domain Organization](#6-service-layer--domain-organization)
7. [AI / Agent Architecture](#7-ai--agent-architecture)
8. [Background Jobs & Task Queue](#8-background-jobs--task-queue)
9. [Billing & Subscription System](#9-billing--subscription-system)
10. [Email & Notification System](#10-email--notification-system)
11. [Frontend Integration Contract](#11-frontend-integration-contract)
12. [Configuration & Environment Management](#12-configuration--environment-management)
13. [Observability: Logging, Monitoring, Error Tracking](#13-observability-logging-monitoring-error-tracking)
14. [Security Hardening](#14-security-hardening)
15. [Deployment & Infrastructure](#15-deployment--infrastructure)
16. [Developer Experience & Tooling](#16-developer-experience--tooling)
17. [Pre-Code Checklist](#17-pre-code-checklist)

---

## 1. Project Structure & Monorepo Layout

### 1.1 Top-Level Structure

```
your-saas/
├── backend/                  # FastAPI application
│   ├── app/
│   │   ├── api/              # HTTP layer (routes only)
│   │   ├── services/         # Business logic (grouped by domain)
│   │   ├── models/           # SQLAlchemy ORM models
│   │   ├── schemas/          # Pydantic request/response schemas
│   │   ├── core/             # App-wide setup (config, db, security)
│   │   ├── middleware/       # Custom middleware
│   │   ├── dependencies/     # FastAPI dependency injection
│   │   ├── tasks/            # Celery/background task definitions
│   │   ├── agents/           # AI agent definitions & tools
│   │   ├── utils/            # Pure utility functions
│   │   ├── tests/            # Test suite (mirrors app/ structure)
│   │   ├── alembic/          # Database migrations
│   │   ├── main.py           # App factory & lifespan
│   │   └── __init__.py
│   ├── alembic.ini
│   ├── pyproject.toml        # Single dependency/tool config file
│   ├── Dockerfile
│   └── .env.example
├── frontend/                 # Next.js / React app
│   ├── app/                  # Pages (App Router)
│   ├── components/           # Shared UI components
│   ├── lib/                  # API clients, types, utils
│   └── package.json
├── docker-compose.yml        # Local dev: Postgres + Redis + backend + frontend
├── Makefile                  # Developer commands
├── .github/workflows/        # CI/CD
├── .env.example              # Root-level env template
├── .gitignore
└── README.md
```

### 1.2 Key Decisions

| Decision | Recommendation | Why |
|---|---|---|
| Mono vs multi-repo | **Monorepo** | One PR, one CI run, one deploy. Critical for solo dev. |
| `models/` vs `schemas/` | **Separate them** | `models/` = SQLAlchemy ORM (database shape). `schemas/` = Pydantic (API shape). Mixing them always leads to pain. |
| Flat vs nested services | **Nested by domain** | Any directory with 10+ files needs subdirectories. Start grouped from day 1. |
| `pyproject.toml` vs `requirements.txt` | **pyproject.toml** | Single file for deps, tool config (black, ruff, pytest, mypy). Modern standard. |
| App factory pattern | **Yes** | Create the `FastAPI()` app in a function, not module-level. Makes testing possible. |

### 1.3 What NOT to Have

- ❌ No `utils.py` mega-file — split into `utils/dates.py`, `utils/crypto.py`, etc.
- ❌ No `helpers.py` — vague name, becomes a dumping ground
- ❌ No `.backup` files — use git branches
- ❌ No duplicate `database/` directories at different levels
- ❌ No `config.py` AND `.env` AND `settings.py` — pick ONE config approach

---

## 2. Database Design & ORM Strategy

### 2.1 ORM vs Raw SQL — Choose Upfront

| Approach | Pros | Cons | Solo Dev Verdict |
|---|---|---|---|
| **SQLAlchemy ORM models** | Type safety, relationships, Alembic auto-migrations | Learning curve, more boilerplate | ✅ **Use this** |
| Raw SQL via `text()` | Fast to start, full control | No type safety, manual migrations, schema drift | ❌ Avoid |
| Hybrid (ORM for writes, raw for reads) | Best of both | Mental overhead | 🟡 OK for complex queries |

### 2.2 Core SaaS Tables (design these FIRST)

```
┌─────────────────────────────────────────────────────┐
│                    IDENTITY LAYER                    │
├─────────────────────────────────────────────────────┤
│  users              │ Core user identity             │
│  organizations      │ Tenant (the billable entity)   │
│  memberships        │ User ↔ Org with role           │
│  invitations        │ Pending org invites            │
└─────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────┐
│                    BILLING LAYER                     │
├─────────────────────────────────────────────────────┤
│  subscriptions      │ Stripe sub mirror              │
│  subscription_plans │ Plan definitions (tiers)       │
│  usage_records      │ Metered billing events         │
│  invoices           │ Stripe invoice mirror          │
└─────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────┐
│                   PRODUCT LAYER                      │
├─────────────────────────────────────────────────────┤
│  [your domain tables]                                │
│  conversations      │ AI chat sessions               │
│  messages           │ Chat messages                  │
│  agent_runs         │ Agent execution logs           │
│  agent_tool_calls   │ Individual tool invocations    │
└─────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────┐
│                   SYSTEM LAYER                       │
├─────────────────────────────────────────────────────┤
│  audit_logs         │ Who did what when              │
│  feature_flags      │ Per-org feature toggles        │
│  api_keys           │ Programmatic access            │
│  webhook_endpoints  │ Outbound webhook configs       │
└─────────────────────────────────────────────────────┘
```

### 2.3 Column Conventions — Decide Once

| Convention | Standard | Notes |
|---|---|---|
| Primary keys | `UUID` via `uuid_generate_v4()` or `gen_random_uuid()` | Never expose sequential IDs |
| Timestamps | `created_at`, `updated_at` with `TIMESTAMP WITH TIME ZONE` | Always use timezone-aware |
| Soft delete | `deleted_at TIMESTAMPTZ NULL` | Never hard-delete user data. Add `is_deleted` computed column if needed. |
| Tenant column | `org_id UUID NOT NULL REFERENCES organizations(org_id)` | On EVERY product table |
| Naming | `snake_case`, plural table names | `users`, `agent_runs`, not `User`, `AgentRun` |
| JSON columns | `JSONB` not `JSON` | JSONB is indexable, JSON is not |
| Enums | `VARCHAR` with `CHECK` constraint, or Postgres `ENUM` type | Prefer CHECK constraints — enums can't be altered easily |

### 2.4 Indexing Strategy

```sql
-- Always index the tenant column
CREATE INDEX idx_tablename_org_id ON tablename(org_id);

-- Composite indexes for common queries
CREATE INDEX idx_messages_conversation_created 
    ON messages(conversation_id, created_at DESC);

-- Partial indexes for active records (if using soft delete)
CREATE INDEX idx_users_active_email 
    ON users(email) WHERE deleted_at IS NULL;

-- GIN index for JSONB columns you query
CREATE INDEX idx_agent_runs_metadata 
    ON agent_runs USING GIN(metadata);
```

### 2.5 Migration Strategy

| Tool | Setup | Why |
|---|---|---|
| **Alembic** | `alembic init alembic` inside `backend/app/` | Auto-generates migrations from ORM model changes. Versioned. Reversible. |

**Migration rules:**
- Every migration must have a `downgrade()` function
- Never modify a deployed migration — create a new one
- Name migrations descriptively: `add_agent_runs_table`, not `update_001`
- Run migrations in CI before deploying

### 2.6 Connection Pooling

```python
# For Neon/Supabase (serverless Postgres):
pool_size=2, max_overflow=3, pool_recycle=60

# For self-hosted/dedicated Postgres:
pool_size=5, max_overflow=10, pool_recycle=300

# ALWAYS set:
pool_pre_ping=True  # Verify connections before use
```

> [!WARNING]
> If you use Neon, Supabase, or any serverless Postgres, keep pool sizes small. They have aggressive idle connection timeouts. Set `pool_recycle` to 60 seconds.

---

## 3. Authentication & Authorization

### 3.1 Auth Strategy Decision Tree

```mermaid
graph TD
    A[Auth Strategy?] --> B{Solo dev, launching fast?}
    B -->|Yes| C[Use a managed auth provider]
    B -->|No, want full control| D[Build your own JWT auth]
    C --> E[Clerk / Auth0 / Supabase Auth / Firebase Auth]
    D --> F[JWT access + refresh tokens]
    D --> G[Session-based with httpOnly cookies]
```

### 3.2 If Building Your Own JWT Auth

**Token architecture:**
```
Access Token:  Short-lived (15-60 min), in Authorization header
Refresh Token: Long-lived (7-30 days), in httpOnly cookie
```

**JWT payload — include the minimum:**
```json
{
  "sub": "user-uuid",
  "org_id": "org-uuid",
  "role": "admin",
  "email": "user@example.com",
  "exp": 1234567890,
  "iat": 1234567890,
  "type": "access"
}
```

**Things to decide:**
| Decision | Options | Recommendation |
|---|---|---|
| Token storage (frontend) | localStorage vs httpOnly cookie | **httpOnly cookie** for refresh, memory for access |
| Password hashing | bcrypt vs argon2 | **bcrypt** (simpler, well-supported) |
| Email verification | Required vs optional | **Required** before org creation |
| Password reset flow | Token via email | Use time-limited signed tokens (30 min expiry) |
| OAuth / social login | Google, GitHub, etc. | Add later, not MVP |
| MFA / 2FA | TOTP | Add later, not MVP |

### 3.3 Authorization Model

```python
# Role hierarchy
ROLES = {
    "owner": ["admin", "member", "viewer"],  # Can do everything + transfer ownership
    "admin": ["member", "viewer"],           # Can manage users, billing
    "member": ["viewer"],                    # Can use product features
    "viewer": []                             # Read-only access
}
```

**Enforce at two levels:**
1. **Middleware** — Validate JWT, attach `user_id` and `org_id` to `request.state`
2. **Dependency** — `Depends(require_role("admin"))` on specific routes

### 3.4 API Key Authentication (for programmatic access)

```
Table: api_keys
- id UUID
- org_id UUID (FK)
- key_hash VARCHAR        -- bcrypt hash of the key
- key_prefix VARCHAR(8)   -- "av_live_" for display
- name VARCHAR            -- "Production webhook"
- scopes VARCHAR[]        -- ["read:data", "write:data"]
- last_used_at TIMESTAMP
- expires_at TIMESTAMP
- created_by UUID (FK)
```

> [!TIP]
> Show the full API key only once at creation. Store only the hash. Display the prefix (`av_live_abc1...`) for identification.

---

## 4. Multi-Tenancy Architecture

### 4.1 Tenancy Model Options

| Model | How It Works | Solo Dev Fit |
|---|---|---|
| **Shared DB, shared schema** (row-level isolation) | Every table has `org_id`, filter on every query | ✅ **Use this** |
| Shared DB, separate schemas | One Postgres schema per tenant | ❌ Migration nightmare |
| Separate databases | One DB per tenant | ❌ Extreme ops overhead |

### 4.2 Row-Level Isolation Checklist

- [ ] Every product table has `org_id NOT NULL`
- [ ] Every `SELECT` query includes `WHERE org_id = :org_id`
- [ ] Middleware extracts `org_id` from JWT and sets `request.state.org_id`
- [ ] Services receive `org_id` as a parameter — never read it from globals
- [ ] Foreign keys between tenant tables include `org_id` in the composite key (or validate in code)
- [ ] Database indexes include `org_id` as the first column

### 4.3 Postgres Row-Level Security (Optional but Powerful)

```sql
-- Enable RLS on tenant tables
ALTER TABLE conversations ENABLE ROW LEVEL SECURITY;

-- Policy: users can only see their org's data
CREATE POLICY tenant_isolation ON conversations
    USING (org_id = current_setting('app.current_org_id')::uuid);

-- Set the org_id at the start of each request
SET app.current_org_id = 'org-uuid-here';
```

> [!NOTE]
> RLS is a safety net, not a replacement for application-level filtering. Use both.

### 4.4 Cross-Tenant Data Leaks — Common Mistakes

| Mistake | How It Happens | Prevention |
|---|---|---|
| Missing `WHERE org_id` | Developer forgets in one query | Use a base query builder that auto-adds org_id |
| Joining without org_id | `JOIN other_table ON id = other_id` without checking org | Always include `AND o.org_id = :org_id` in joins |
| Cached data leaking | Redis key without org_id prefix | Key format: `{org_id}:{resource}:{id}` |
| Error messages | Stack trace exposes other tenant's data | Sanitize all error responses |
| Bulk operations | Admin endpoint that processes all orgs | Explicitly scope every admin operation |

---

## 5. API Design & Versioning

### 5.1 URL Structure

```
/api/v1/auth/login
/api/v1/auth/register
/api/v1/auth/refresh

/api/v1/organizations
/api/v1/organizations/{org_id}/members

/api/v1/connections
/api/v1/connections/{id}
/api/v1/connections/{id}/schema

/api/v1/conversations
/api/v1/conversations/{id}/messages

/api/v1/agents/runs
/api/v1/agents/runs/{id}
/api/v1/agents/runs/{id}/steps

/api/v1/billing/subscription
/api/v1/billing/checkout
/api/v1/billing/portal

/api/v1/webhooks                  # Incoming (from Stripe, etc.)
/health                          # No versioning, no auth
```

### 5.2 Request/Response Conventions

```python
# Standard success response
{
    "data": { ... },           # The actual payload
    "meta": {                  # Pagination, timing, etc.
        "page": 1,
        "per_page": 20,
        "total": 142,
        "request_id": "req_abc123"
    }
}

# Standard error response
{
    "error": {
        "code": "VALIDATION_ERROR",
        "message": "Human-readable message",
        "details": [           # Optional, field-level errors
            {"field": "email", "message": "Invalid email format"}
        ],
        "request_id": "req_abc123"
    }
}
```

### 5.3 Pagination — Choose One Pattern

| Pattern | How | When |
|---|---|---|
| **Offset-based** | `?page=2&per_page=20` | Simple lists, dashboards |
| **Cursor-based** | `?cursor=eyJpZCI6MTIz&limit=20` | Chat messages, feeds, large datasets |

> [!TIP]
> Start with offset pagination. Switch to cursor for specific endpoints later (like message history).

### 5.4 API Router Organization

```python
# backend/app/api/__init__.py
from fastapi import APIRouter
from app.api.routes import auth, connections, conversations, agents, billing

api_router = APIRouter(prefix="/api/v1")
api_router.include_router(auth.router, prefix="/auth", tags=["Auth"])
api_router.include_router(connections.router, prefix="/connections", tags=["Connections"])
api_router.include_router(conversations.router, prefix="/conversations", tags=["Conversations"])
api_router.include_router(agents.router, prefix="/agents", tags=["Agents"])
api_router.include_router(billing.router, prefix="/billing", tags=["Billing"])
```

**Rule: Each route file should be < 300 lines.** If it's bigger, you have logic in your routes that belongs in services.

### 5.5 Versioning Strategy

- Use URL prefix versioning (`/api/v1/`, `/api/v2/`)
- Don't create v2 until you have breaking changes
- When you do v2, keep v1 running for at least 6 months with deprecation headers
- Internal/admin endpoints: `/api/internal/` (no versioning needed)

---

## 6. Service Layer & Domain Organization

### 6.1 Grouped by Domain (not by type)

```
services/
├── auth/
│   ├── __init__.py
│   ├── login_service.py
│   ├── signup_service.py
│   ├── token_service.py
│   └── verification_service.py
├── connections/
│   ├── __init__.py
│   ├── connection_service.py
│   ├── connection_pool.py
│   ├── connector_factory.py
│   └── schema_service.py
├── conversations/
│   ├── __init__.py
│   ├── conversation_service.py
│   └── message_service.py
├── agents/
│   ├── __init__.py
│   ├── orchestrator.py
│   ├── tool_registry.py
│   └── execution_service.py
├── billing/
│   ├── __init__.py
│   ├── stripe_service.py
│   ├── subscription_service.py
│   └── usage_service.py
├── notifications/
│   ├── __init__.py
│   ├── email_service.py
│   └── webhook_service.py
└── shared/
    ├── __init__.py
    ├── llm_client.py
    └── cache_service.py
```

### 6.2 Service Design Rules

```python
# GOOD: Service receives dependencies explicitly
class ConnectionService:
    def __init__(self, db: AsyncSession, org_id: str):
        self.db = db
        self.org_id = org_id

    async def list_connections(self) -> list[Connection]:
        # org_id is always scoped
        ...

# BAD: Service reads from globals or request context
class ConnectionService:
    async def list_connections(self):
        org_id = get_current_org()  # Hidden dependency!
        db = get_db()               # Hidden dependency!
```

**Rules:**
- Services receive `db_session` and `org_id` as constructor or method parameters
- Services return domain objects or Pydantic schemas — never raw dicts
- Services never import from `api/` (no circular dependencies)
- Services can call other services — but prefer keeping it shallow (max 2 levels deep)
- **Max 500 lines per service file** — split if larger

### 6.3 Dependency Injection Pattern

```python
# backend/app/dependencies/services.py
from fastapi import Depends
from app.core.database import get_db_session
from app.dependencies.auth import get_current_org
from app.services.connections.connection_service import ConnectionService

async def get_connection_service(
    db: AsyncSession = Depends(get_db_session),
    org_id: str = Depends(get_current_org),
) -> ConnectionService:
    return ConnectionService(db=db, org_id=org_id)

# In routes:
@router.get("/")
async def list_connections(
    service: ConnectionService = Depends(get_connection_service)
):
    return await service.list_connections()
```

---

## 7. AI / Agent Architecture

### 7.1 Core Concepts to Model

```mermaid
graph TD
    User -->|sends message| Conversation
    Conversation -->|creates| AgentRun
    AgentRun -->|executes| Steps
    Steps -->|may call| Tools
    Tools -->|return| ToolResults
    AgentRun -->|produces| FinalResponse
    FinalResponse -->|stored as| Message
```

### 7.2 Database Tables for Agent Features

```sql
-- Conversations (chat sessions)
CREATE TABLE conversations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id UUID NOT NULL REFERENCES organizations(org_id),
    user_id UUID NOT NULL REFERENCES users(user_id),
    title VARCHAR(255),
    metadata JSONB DEFAULT '{}',
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Messages (user + assistant messages)
CREATE TABLE messages (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    conversation_id UUID NOT NULL REFERENCES conversations(id) ON DELETE CASCADE,
    role VARCHAR(20) NOT NULL,           -- 'user', 'assistant', 'system', 'tool'
    content TEXT,
    metadata JSONB DEFAULT '{}',         -- model, tokens, cost, etc.
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Agent Runs (one per user request that triggers agent)
CREATE TABLE agent_runs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    conversation_id UUID NOT NULL REFERENCES conversations(id),
    org_id UUID NOT NULL,
    status VARCHAR(20) NOT NULL DEFAULT 'pending',  -- pending, running, completed, failed, cancelled
    model VARCHAR(100),
    input_tokens INTEGER,
    output_tokens INTEGER,
    total_cost_cents INTEGER,             -- Track cost in cents
    error_message TEXT,
    started_at TIMESTAMPTZ,
    completed_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Tool Calls (individual tool invocations within a run)
CREATE TABLE agent_tool_calls (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    agent_run_id UUID NOT NULL REFERENCES agent_runs(id) ON DELETE CASCADE,
    tool_name VARCHAR(100) NOT NULL,
    tool_input JSONB NOT NULL,
    tool_output JSONB,
    status VARCHAR(20) NOT NULL DEFAULT 'pending',  -- pending, running, completed, failed
    duration_ms INTEGER,
    created_at TIMESTAMPTZ DEFAULT NOW()
);
```

### 7.3 LLM Provider Abstraction

```python
# agents/llm_client.py — Unified interface
class LLMClient(Protocol):
    async def chat(
        self,
        messages: list[Message],
        model: str,
        temperature: float = 0.0,
        max_tokens: int = 4096,
        tools: list[Tool] | None = None,
    ) -> LLMResponse: ...

# agents/providers/anthropic_client.py
class AnthropicClient(LLMClient):
    ...

# agents/providers/openai_client.py  
class OpenAIClient(LLMClient):
    ...

# agents/providers/gemini_client.py
class GeminiClient(LLMClient):
    ...
```

**Decide upfront:**
| Decision | Options | Recommendation |
|---|---|---|
| Primary LLM | Claude, GPT-4, Gemini | Pick one as primary, abstract for easy switching |
| Streaming | SSE vs WebSocket | **SSE** (Server-Sent Events) — simpler, works with FastAPI's `StreamingResponse` |
| Token tracking | Per-request vs aggregated | **Per-request** — store in `agent_runs` table |
| Cost tracking | Calculated vs from API response | **Calculated** from token counts × model pricing |
| Context window | Fixed vs dynamic | **Dynamic** — trim old messages when approaching limit |
| Retry strategy | Exponential backoff | 3 retries, 1s → 2s → 4s, with jitter |

### 7.4 Agent / Tool Architecture

```python
# agents/tools/base.py
class Tool(ABC):
    name: str
    description: str
    parameters: dict  # JSON Schema

    @abstractmethod
    async def execute(self, params: dict, context: ToolContext) -> ToolResult:
        ...

# agents/tools/sql_query.py
class SQLQueryTool(Tool):
    name = "execute_sql"
    description = "Run a read-only SQL query against the user's database"
    
    async def execute(self, params, context):
        # Validate SQL is read-only
        # Execute against user's connection
        # Return formatted results
        ...

# agents/tool_registry.py
class ToolRegistry:
    def __init__(self):
        self._tools: dict[str, Tool] = {}
    
    def register(self, tool: Tool):
        self._tools[tool.name] = tool
    
    def get_tools_for_model(self) -> list[dict]:
        """Return tools in the LLM provider's expected format"""
        ...
```

### 7.5 Agent Execution — Design Decisions

| Decision | Options | Notes |
|---|---|---|
| Agent loop | ReAct (reason → act → observe) | Standard for tool-using agents |
| Max iterations | 5–10 tool calls per run | Prevent runaway loops and cost explosion |
| Timeout | 60–120 seconds per run | Kill long-running agents |
| Sandboxing | SQL read-only, no destructive ops | **Critical** — agents should never write/delete data |
| Context injection | System prompt per org/connection | Include schema, business context, examples |
| Conversation memory | Last N messages + summary | Don't send full history — summarize old context |
| Guardrails | Input/output validation | Check for prompt injection, PII leakage |

### 7.6 Streaming Architecture (SSE)

```python
# Route
@router.post("/conversations/{id}/messages")
async def send_message(id: UUID, body: SendMessageRequest, ...):
    return StreamingResponse(
        agent_service.stream_response(conversation_id=id, message=body.content),
        media_type="text/event-stream"
    )

# SSE event format
event: message_start
data: {"run_id": "uuid", "status": "running"}

event: tool_call
data: {"tool": "execute_sql", "input": {"query": "SELECT ..."}}

event: tool_result  
data: {"tool": "execute_sql", "output": {"rows": [...], "row_count": 42}}

event: text_delta
data: {"delta": "Based on the query results, "}

event: text_delta
data: {"delta": "your revenue grew 23% last quarter."}

event: message_end
data: {"run_id": "uuid", "status": "completed", "tokens": {"input": 1200, "output": 340}}
```

### 7.7 LLM Cost Control

| Control | Implementation |
|---|---|
| Per-org monthly budget | `settings` JSONB column on `organizations` with `llm_budget_cents` |
| Per-request cost cap | Middleware checks cumulative monthly cost before allowing agent run |
| Model tiering by plan | Free = small model, Pro = large model |
| Token limits | `max_tokens` per request, configurable per plan |
| Rate limiting | X agent runs per minute per org |
| Circuit breaker | If LLM provider errors 5x in 60s, pause and return fallback |

---

## 8. Background Jobs & Task Queue

### 8.1 When to Use What

| Need | Solution |
|---|---|
| Fire-and-forget (< 30s) | `FastAPI BackgroundTasks` |
| Scheduled / periodic jobs | **Celery Beat** or **APScheduler** |
| Long-running (> 30s) | **Celery Worker** |
| Real-time updates on job status | Celery + Redis pub/sub or polling endpoint |

### 8.2 Solo Dev Recommendation

> [!IMPORTANT]
> **If your only background jobs are email sending and simple scheduled tasks, skip Celery entirely.** Use `FastAPI BackgroundTasks` + `APScheduler`. Celery adds a full Redis dependency + a separate worker process to keep running.
> 
> Use Celery only when you need: reliable retry, task chaining, priority queues, or very long-running tasks.

### 8.3 Task File Organization (if using Celery)

```
tasks/
├── __init__.py            # Celery app creation & config
├── scheduling.py          # Beat schedule definitions
├── email_tasks.py         # Email delivery tasks
├── agent_tasks.py         # Async agent execution
├── billing_tasks.py       # Usage aggregation, invoice sync
├── maintenance_tasks.py   # Cleanup, data archival
└── helpers.py             # run_async, session management
```

**Never put all tasks in one file.** This is a common mistake that leads to 2000+ line files.

### 8.4 Task Design Rules

- Every task must be **idempotent** (safe to retry)
- Every task must have a **timeout** (`time_limit`)
- Every task must **log its execution** (start, end, error)
- Use `task_id` based on the entity: `f"send-email-{email_id}"` — prevents duplicates
- Store task results in the database, not just Redis (Redis is ephemeral)

---

## 9. Billing & Subscription System

### 9.1 Payment Provider

| Provider | Recommendation |
|---|---|
| **Stripe** | ✅ Industry standard, best docs, webhook-driven |
| Paddle | Good for international tax handling |
| LemonSqueezy | Simpler but fewer features |

### 9.2 Billing Architecture

```mermaid
graph LR
    Frontend -->|"Create checkout"| Backend
    Backend -->|"Create session"| Stripe
    Stripe -->|"Redirect"| StripeCheckout[Stripe Hosted Checkout]
    StripeCheckout -->|"Webhook"| Backend
    Backend -->|"Update subscription"| Database
    Backend -->|"Notify"| Frontend
```

**Key principle: Stripe is the source of truth. Your database is a mirror.**

### 9.3 What to Store Locally

```sql
CREATE TABLE subscriptions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id UUID UNIQUE NOT NULL REFERENCES organizations(org_id),
    stripe_customer_id VARCHAR(255) NOT NULL,
    stripe_subscription_id VARCHAR(255),
    plan_id VARCHAR(50) NOT NULL,          -- 'free', 'starter', 'pro', 'enterprise'
    status VARCHAR(20) NOT NULL,           -- 'active', 'past_due', 'canceled', 'trialing'
    current_period_start TIMESTAMPTZ,
    current_period_end TIMESTAMPTZ,
    cancel_at_period_end BOOLEAN DEFAULT FALSE,
    trial_end TIMESTAMPTZ,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);
```

### 9.4 Subscription Tier Enforcement

```python
# middleware/subscription_middleware.py
PLAN_LIMITS = {
    "free":    {"connections": 1, "agent_runs_per_month": 50,  "members": 1},
    "starter": {"connections": 3, "agent_runs_per_month": 500, "members": 5},
    "pro":     {"connections": 10, "agent_runs_per_month": 5000, "members": 20},
    "enterprise": {"connections": -1, "agent_runs_per_month": -1, "members": -1},  # -1 = unlimited
}
```

### 9.5 Webhook Events to Handle

| Event | Action |
|---|---|
| `checkout.session.completed` | Create subscription record |
| `customer.subscription.updated` | Update plan, status, period dates |
| `customer.subscription.deleted` | Mark as canceled, downgrade access |
| `invoice.payment_succeeded` | Record payment, reset usage counters |
| `invoice.payment_failed` | Mark as `past_due`, send dunning email |
| `customer.subscription.trial_will_end` | Send "trial ending" email (3 days before) |

> [!CAUTION]
> **Webhook security:** Always verify the Stripe signature. Always use idempotent webhook handlers (process the same event twice without side effects). Always respond with 200 quickly and process asynchronously if needed.

### 9.6 Free Tier vs Trial

| Model | How It Works | When to Use |
|---|---|---|
| **Freemium** | Free plan forever, limited features | When you want viral growth |
| **Free trial** | Full features for N days, then pay or lose access | When your product needs time to demonstrate value |
| **Reverse trial** | Start on Pro for 14 days, then downgrade to Free | Best of both — users experience full product |

---

## 10. Email & Notification System

### 10.1 Email Provider

| Provider | Cost | Recommendation |
|---|---|---|
| **Resend** | Free up to 3k/month | ✅ Best DX, simple API |
| SendGrid | Free up to 100/day | More features, worse DX |
| AWS SES | \$0.10/1000 | Cheapest at scale, most setup |
| Postmark | \$1.25/1000 | Best deliverability |

### 10.2 Transactional Emails to Build

| Email | Trigger | Priority |
|---|---|---|
| Welcome / verification | User signs up | **MVP** |
| Password reset | User requests reset | **MVP** |
| Invitation to org | Admin invites user | **MVP** |
| Trial ending soon | 3 days before trial ends | **Post-launch** |
| Payment failed | Stripe webhook | **Post-launch** |
| Weekly digest | Scheduled job | **Post-launch** |

### 10.3 Email Architecture

```python
# services/notifications/email_service.py
class EmailService:
    async def send(self, to: str, template: str, context: dict):
        """Send a transactional email"""
        html = self.render_template(template, context)
        await self.provider.send(to=to, subject=..., html=html)

# Use background tasks for sending — never block the request
@router.post("/auth/register")
async def register(body: RegisterRequest, background_tasks: BackgroundTasks):
    user = await auth_service.register(body)
    background_tasks.add_task(email_service.send_verification, user.email, user.verification_token)
    return {"message": "Check your email"}
```

---

## 11. Frontend Integration Contract

### 11.1 API Client Pattern

```typescript
// lib/api/client.ts
class APIClient {
  private baseUrl: string;
  private token: string | null;

  async request<T>(method: string, path: string, body?: unknown): Promise<T> {
    const res = await fetch(`${this.baseUrl}${path}`, {
      method,
      headers: {
        'Content-Type': 'application/json',
        'Authorization': this.token ? `Bearer ${this.token}` : '',
        'X-Org-ID': this.orgId,
      },
      body: body ? JSON.stringify(body) : undefined,
    });

    if (res.status === 401) {
      // Try refresh, then retry
      await this.refreshToken();
      return this.request(method, path, body);
    }

    if (!res.ok) {
      const error = await res.json();
      throw new APIError(error);
    }

    return res.json();
  }
}
```

### 11.2 Auth State Management

| Approach | Recommendation |
|---|---|
| Where to store tokens | Access token in memory (React state/context), refresh token in httpOnly cookie |
| When to refresh | On 401 response, with automatic retry |
| Org switching | Re-fetch token with new `org_id`, clear all cached data |
| Logout | Clear tokens, redirect to `/login` |

### 11.3 SSE (Streaming) Consumption

```typescript
// lib/api/streaming.ts
async function* streamAgentResponse(conversationId: string, message: string) {
  const response = await fetch(`/api/v1/conversations/${conversationId}/messages`, {
    method: 'POST',
    body: JSON.stringify({ content: message }),
    headers: { 'Authorization': `Bearer ${token}` },
  });

  const reader = response.body!.getReader();
  const decoder = new TextDecoder();

  while (true) {
    const { done, value } = await reader.read();
    if (done) break;
    
    const chunk = decoder.decode(value);
    // Parse SSE events
    for (const event of parseSSE(chunk)) {
      yield event;
    }
  }
}
```

### 11.4 Frontend Folder Conventions

```
frontend/
├── app/                     # Next.js App Router pages
│   ├── (auth)/              # Route group: login, signup, verify
│   ├── (dashboard)/         # Route group: authenticated pages
│   │   ├── layout.tsx       # Sidebar + topbar wrapper
│   │   ├── conversations/
│   │   ├── connections/
│   │   ├── settings/
│   │   └── billing/
│   └── (marketing)/         # Route group: landing, pricing, docs
├── components/
│   ├── ui/                  # Primitives (Button, Input, Dialog)
│   └── features/            # Feature components (ConversationPanel, ConnectionForm)
├── lib/
│   ├── api/                 # API client + per-resource API functions
│   ├── hooks/               # Custom React hooks
│   ├── contexts/            # React contexts (auth, subscription, theme)
│   ├── types/               # TypeScript types mirroring API schemas
│   └── utils/               # Date formatting, string helpers
```

---

## 12. Configuration & Environment Management

### 12.1 Layered Config Strategy

```
Priority (highest → lowest):
1. Environment variables (set by deployment platform)
2. .env file (local development)
3. Default values in Settings class
```

### 12.2 Config File Structure

```python
# core/config.py
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    # -- App --
    APP_NAME: str = "YourSaaS"
    ENVIRONMENT: str = "development"  # development | staging | production
    DEBUG: bool = False

    # -- Database --
    DATABASE_URL: str  # Required, no default
    DB_POOL_SIZE: int = 5
    DB_MAX_OVERFLOW: int = 10

    # -- Auth --
    JWT_SECRET_KEY: str         # Required, no default
    JWT_ALGORITHM: str = "HS256"
    JWT_ACCESS_TOKEN_EXPIRE_MINUTES: int = 30
    JWT_REFRESH_TOKEN_EXPIRE_DAYS: int = 7

    # -- Redis --
    REDIS_URL: str | None = None

    # -- LLM --
    LLM_PROVIDER: str = "anthropic"  # anthropic | openai | gemini
    ANTHROPIC_API_KEY: str = ""
    OPENAI_API_KEY: str = ""
    LLM_MODEL: str = "claude-sonnet-4-20250514"
    LLM_MAX_TOKENS: int = 4096
    LLM_TEMPERATURE: float = 0.0

    # -- Stripe --
    STRIPE_SECRET_KEY: str = ""
    STRIPE_WEBHOOK_SECRET: str = ""

    # -- Email --
    RESEND_API_KEY: str = ""
    EMAIL_FROM: str = "noreply@yoursaas.com"

    # -- Frontend --
    FRONTEND_URL: str = "http://localhost:3000"
    ALLOWED_ORIGINS: list[str] = ["http://localhost:3000"]

    # -- Feature Flags --
    ENABLE_SIGNUP: bool = True
    MAINTENANCE_MODE: bool = False

    model_config = {"env_file": ".env", "case_sensitive": True, "extra": "ignore"}

settings = Settings()
```

### 12.3 Environment File Template

```bash
# .env.example (at project root)

# === REQUIRED ===
DATABASE_URL=postgresql+asyncpg://user:pass@localhost:5432/yoursaas
JWT_SECRET_KEY=generate-a-real-secret-here
ENCRYPTION_KEY=must-be-exactly-32-bytes-long!!!

# === OPTIONAL (have defaults) ===
ENVIRONMENT=development
DEBUG=true
REDIS_URL=redis://localhost:6379/0

# === LLM (at least one required for AI features) ===
ANTHROPIC_API_KEY=sk-ant-...
# OPENAI_API_KEY=sk-...

# === BILLING (required for paid features) ===
# STRIPE_SECRET_KEY=sk_test_...
# STRIPE_WEBHOOK_SECRET=whsec_...

# === EMAIL ===
# RESEND_API_KEY=re_...
```

### 12.4 Secrets Management Rules

- ❌ Never commit `.env` files
- ❌ Never use `os.getenv()` with hardcoded fallback secrets
- ✅ Use Pydantic Settings — it validates at startup
- ✅ Validate critical secrets at startup in production
- ✅ Use your deployment platform's secret management (Render, Railway, Fly.io env vars)

---

## 13. Observability: Logging, Monitoring, Error Tracking

### 13.1 Structured Logging

```python
# utils/logger.py
import structlog

structlog.configure(
    processors=[
        structlog.contextvars.merge_contextvars,
        structlog.processors.add_log_level,
        structlog.processors.TimeStamper(fmt="iso"),
        structlog.processors.JSONRenderer(),  # JSON in production
    ]
)

logger = structlog.get_logger()

# Usage:
logger.info("agent_run_completed",
    org_id=org_id,
    run_id=run_id,
    model="claude-sonnet-4",
    input_tokens=1200,
    output_tokens=340,
    duration_ms=2340,
)
```

**Log format — always structured JSON in production:**
```json
{
  "timestamp": "2025-01-15T10:30:00Z",
  "level": "info",
  "event": "agent_run_completed",
  "org_id": "uuid",
  "run_id": "uuid",
  "model": "claude-sonnet-4",
  "input_tokens": 1200,
  "duration_ms": 2340
}
```

### 13.2 What to Log

| Event | Level | Fields |
|---|---|---|
| Request start/end | `info` | method, path, status, duration_ms, org_id, user_id |
| Auth failure | `warning` | email, ip, reason |
| Agent run start/end | `info` | run_id, model, tokens, cost, duration_ms |
| Tool call | `info` | tool_name, duration_ms, success |
| LLM API error | `error` | provider, model, error_type, retry_count |
| Database error | `error` | query (sanitized), error |
| Stripe webhook | `info` | event_type, customer_id, result |
| Unhandled exception | `error` | full stack trace |

### 13.3 Error Tracking

| Tool | Cost | Recommendation |
|---|---|---|
| **Sentry** | Free up to 5k events/month | ✅ Best for solo dev — set up in 5 minutes |
| BetterStack (Logtail) | Free tier | Good for log aggregation |
| Self-hosted | Free | Not worth the ops for solo dev |

### 13.4 Health Check Endpoint

```python
@app.get("/health")
async def health():
    checks = {}
    
    # DB connectivity
    try:
        await db.execute(text("SELECT 1"))
        checks["database"] = "ok"
    except:
        checks["database"] = "error"
    
    # Redis connectivity
    try:
        await redis.ping()
        checks["redis"] = "ok"
    except:
        checks["redis"] = "error"
    
    # LLM provider
    checks["llm_configured"] = bool(settings.ANTHROPIC_API_KEY or settings.OPENAI_API_KEY)
    
    status = "healthy" if all(v == "ok" for v in checks.values() if v != True) else "degraded"
    status_code = 200 if status == "healthy" else 503
    
    return JSONResponse(
        status_code=status_code,
        content={"status": status, "checks": checks, "version": settings.APP_VERSION}
    )
```

### 13.5 Request ID Tracking

```python
# middleware/request_id.py
import uuid

class RequestIDMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request, call_next):
        request_id = request.headers.get("X-Request-ID", str(uuid.uuid4()))
        request.state.request_id = request_id
        
        # Bind to structlog context for all logs in this request
        structlog.contextvars.bind_contextvars(request_id=request_id)
        
        response = await call_next(request)
        response.headers["X-Request-ID"] = request_id
        return response
```

---

## 14. Security Hardening

### 14.1 Security Checklist

| Category | Item | Priority |
|---|---|---|
| **Auth** | Hash passwords with bcrypt (cost factor 12) | 🔴 MVP |
| **Auth** | JWT expiry ≤ 60 minutes | 🔴 MVP |
| **Auth** | Rate limit login attempts (5/min per IP) | 🔴 MVP |
| **Auth** | Constant-time comparison for token validation | 🔴 MVP |
| **CORS** | Explicitly list allowed origins (never `*` in production) | 🔴 MVP |
| **Headers** | Set `X-Content-Type-Options: nosniff` | 🟡 Soon |
| **Headers** | Set `X-Frame-Options: DENY` | 🟡 Soon |
| **Headers** | Set `Strict-Transport-Security` (HSTS) | 🟡 Soon |
| **Input** | Validate all inputs with Pydantic schemas | 🔴 MVP |
| **Input** | Sanitize SQL queries — use parameterized queries only | 🔴 MVP |
| **Input** | Validate file uploads (type, size) | 🟡 If applicable |
| **Secrets** | Encrypt sensitive data at rest (connection passwords, API keys) | 🔴 MVP |
| **Secrets** | Never log secrets, tokens, or passwords | 🔴 MVP |
| **Agent** | Agent SQL queries must be READ-ONLY (`SET TRANSACTION READ ONLY`) | 🔴 MVP |
| **Agent** | Validate agent output before returning to user | 🟡 Soon |
| **Agent** | Prompt injection detection on user inputs | 🟡 Soon |
| **Webhook** | Verify Stripe webhook signatures | 🔴 MVP |
| **HTTPS** | Enforce HTTPS everywhere (handled by platform usually) | 🔴 MVP |

### 14.2 Encryption at Rest

```python
# For storing user's database passwords, API keys, etc.
from cryptography.fernet import Fernet

class EncryptionService:
    def __init__(self, key: str):
        self.cipher = Fernet(key.encode())
    
    def encrypt(self, plaintext: str) -> str:
        return self.cipher.encrypt(plaintext.encode()).decode()
    
    def decrypt(self, ciphertext: str) -> str:
        return self.cipher.decrypt(ciphertext.encode()).decode()
```

### 14.3 SQL Injection Prevention for AI-Generated Queries

```python
# CRITICAL: If your agent generates SQL, validate it
FORBIDDEN_KEYWORDS = {'INSERT', 'UPDATE', 'DELETE', 'DROP', 'ALTER', 'CREATE', 
                       'TRUNCATE', 'GRANT', 'REVOKE', 'EXEC', 'EXECUTE'}

def validate_read_only_sql(sql: str) -> bool:
    """Ensure AI-generated SQL is read-only"""
    tokens = sqlparse.parse(sql)
    for statement in tokens:
        if statement.get_type() != 'SELECT':
            return False
        # Check for forbidden keywords in any position
        normalized = sql.upper()
        for keyword in FORBIDDEN_KEYWORDS:
            if keyword in normalized:
                return False
    return True

# Also: execute with READ ONLY transaction
async with connection.begin() as txn:
    await connection.execute(text("SET TRANSACTION READ ONLY"))
    result = await connection.execute(text(validated_sql))
```

---

## 15. Deployment & Infrastructure

### 15.1 Infrastructure Components

```
┌──────────────────────────────────────────────────────┐
│                    YOUR SAAS STACK                     │
├──────────────┬───────────────────────────────────────┤
│ Frontend     │ Next.js on Vercel / Render / Netlify   │
│ Backend API  │ FastAPI on Render / Railway / Fly.io   │
│ Worker       │ Celery worker (same platform, if used) │
│ Database     │ Neon / Supabase / Render Postgres       │
│ Redis        │ Upstash / Render Redis                  │
│ Email        │ Resend / SendGrid                       │
│ Payments     │ Stripe                                  │
│ Error Track  │ Sentry (free tier)                      │
│ DNS          │ Cloudflare                              │
│ Domain       │ Namecheap / Cloudflare Registrar        │
└──────────────┴───────────────────────────────────────┘
```

### 15.2 Solo Dev Platform Recommendation

| Platform | Pros | Cons | Monthly Cost (starting) |
|---|---|---|---|
| **Render** | Simple, good free tier, managed Postgres + Redis | Cold starts on free tier | \$0–\$25 |
| **Railway** | Great DX, auto-deploy, nice dashboard | Less mature | \$5–\$20 |
| **Fly.io** | Global edge, fast, good for APIs | Steeper learning curve | \$0–\$15 |
| **Vercel** (frontend only) | Best Next.js hosting | Backend needs separate host | \$0–\$20 |

### 15.3 Docker Setup

```dockerfile
# backend/Dockerfile
FROM python:3.12-slim

WORKDIR /app

# Install dependencies first (layer caching)
COPY pyproject.toml .
RUN pip install --no-cache-dir .

# Copy application code
COPY app/ ./app/

# Run migrations, then start
CMD ["sh", "-c", "alembic upgrade head && uvicorn app.main:app --host 0.0.0.0 --port $PORT"]
```

```yaml
# docker-compose.yml (local development)
services:
  db:
    image: postgres:16
    environment:
      POSTGRES_DB: yoursaas
      POSTGRES_USER: dev
      POSTGRES_PASSWORD: devpass
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"

  backend:
    build: ./backend
    ports:
      - "8000:8000"
    environment:
      DATABASE_URL: postgresql+asyncpg://dev:devpass@db:5432/yoursaas
      REDIS_URL: redis://redis:6379/0
    depends_on:
      - db
      - redis
    volumes:
      - ./backend/app:/app/app  # Hot reload

  frontend:
    build: ./frontend
    ports:
      - "3000:3000"
    environment:
      NEXT_PUBLIC_API_URL: http://localhost:8000
    volumes:
      - ./frontend:/app
      - /app/node_modules

volumes:
  pgdata:
```

### 15.4 CI/CD Pipeline

```yaml
# .github/workflows/ci.yml
name: CI
on: [push, pull_request]

jobs:
  backend:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_DB: test
          POSTGRES_USER: test
          POSTGRES_PASSWORD: test
        ports: ["5432:5432"]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: "3.12" }
      - run: pip install -e ".[dev]"
        working-directory: backend
      - run: ruff check .
        working-directory: backend
      - run: pytest --cov=app
        working-directory: backend
        env:
          DATABASE_URL: postgresql+asyncpg://test:test@localhost:5432/test

  frontend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: "20" }
      - run: npm ci
        working-directory: frontend
      - run: npm run lint
        working-directory: frontend
      - run: npm run build
        working-directory: frontend
```

---

## 16. Developer Experience & Tooling

### 16.1 Makefile (Your Daily Driver)

```makefile
# Makefile
.PHONY: dev test lint migrate

# Start everything
dev:
	docker compose up -d db redis
	cd backend && uvicorn app.main:app --reload --port 8000 &
	cd frontend && npm run dev &

# Run all tests
test:
	cd backend && pytest -x --tb=short
	cd frontend && npm test

# Lint & format
lint:
	cd backend && ruff check --fix . && ruff format .
	cd frontend && npm run lint

# Database migrations
migrate:
	cd backend && alembic upgrade head

migrate-new:
	cd backend && alembic revision --autogenerate -m "$(name)"

migrate-down:
	cd backend && alembic downgrade -1

# Reset local database
db-reset:
	docker compose down -v
	docker compose up -d db
	sleep 2
	$(MAKE) migrate

# Quick deploy check
check: lint test
	cd frontend && npm run build
```

### 16.2 Code Quality Tools

| Tool | Purpose | Config Location |
|---|---|---|
| **Ruff** | Python linter + formatter (replaces flake8, isort, black) | `pyproject.toml` |
| **mypy** | Python type checking | `pyproject.toml` |
| **pytest** | Python testing | `pyproject.toml` |
| **ESLint** | TypeScript/JS linting | `eslint.config.mjs` |
| **TypeScript** | Frontend type checking | `tsconfig.json` |
| **Pre-commit hooks** | Run lint/format on git commit | `.pre-commit-config.yaml` |

### 16.3 pyproject.toml (Single Config File)

```toml
[project]
name = "your-saas-backend"
version = "1.0.0"
requires-python = ">=3.12"
dependencies = [
    "fastapi>=0.115.0",
    "uvicorn[standard]>=0.30.0",
    "sqlalchemy[asyncio]>=2.0.35",
    "asyncpg>=0.30.0",
    "alembic>=1.14.0",
    "pydantic-settings>=2.6.0",
    "python-jose[cryptography]>=3.3.0",
    "passlib[bcrypt]>=1.7.4",
    "structlog>=24.0.0",
    "httpx>=0.27.0",
    "anthropic>=0.40.0",
    "stripe>=11.0.0",
    "resend>=2.0.0",
    "redis>=5.0.0",
    "celery[redis]>=5.4.0",
]

[project.optional-dependencies]
dev = [
    "pytest>=8.0",
    "pytest-asyncio>=0.24",
    "pytest-cov>=5.0",
    "ruff>=0.8.0",
    "mypy>=1.13",
    "pre-commit>=4.0",
]

[tool.ruff]
target-version = "py312"
line-length = 100

[tool.ruff.lint]
select = ["E", "F", "I", "UP", "B", "SIM"]

[tool.pytest.ini_options]
asyncio_mode = "auto"
testpaths = ["app/tests"]

[tool.mypy]
python_version = "3.12"
strict = true
```

### 16.4 Git Conventions

| Convention | Standard |
|---|---|
| Branch naming | `feat/description`, `fix/description`, `chore/description` |
| Commit messages | Conventional commits: `feat:`, `fix:`, `chore:`, `docs:` |
| Main branch | `main` (always deployable) |
| Feature branches | Short-lived, merge via squash |

---

## 17. Pre-Code Checklist

Before writing your first line of code, confirm you've decided on each item:

### Identity & Auth
- [ ] Auth strategy: self-built JWT or managed provider (Clerk/Auth0)?
- [ ] Token architecture: access + refresh token lifetimes?
- [ ] Password hashing algorithm and cost factor?
- [ ] Email verification required before access?
- [ ] Role model defined (owner/admin/member/viewer)?
- [ ] API key format and storage strategy?

### Multi-Tenancy
- [ ] Tenancy model: shared DB with row-level isolation?
- [ ] `org_id` column on every product table?
- [ ] Cache key format includes `org_id`?
- [ ] Postgres RLS: yes or no?

### Database
- [ ] Using SQLAlchemy ORM models (not raw SQL)?
- [ ] Alembic configured for migrations?
- [ ] Column conventions documented (UUID PKs, timestamps, soft delete)?
- [ ] Indexing strategy for tenant queries?
- [ ] Connection pooling tuned for your Postgres provider?

### API Design
- [ ] URL structure documented?
- [ ] Standard response/error format defined?
- [ ] Pagination strategy chosen (offset vs cursor)?
- [ ] API versioning approach (`/api/v1/`)?
- [ ] Rate limiting strategy per endpoint?

### AI / Agents
- [ ] Primary LLM provider chosen?
- [ ] LLM client abstraction interface defined?
- [ ] Streaming approach: SSE or WebSocket?
- [ ] Agent tables designed (runs, tool_calls)?
- [ ] Token/cost tracking approach?
- [ ] Tool sandboxing (read-only SQL, no destructive ops)?
- [ ] Max iterations per agent run?
- [ ] Context window management strategy?
- [ ] Guardrails: prompt injection detection?

### Background Jobs
- [ ] Celery or FastAPI BackgroundTasks?
- [ ] If Celery: Redis broker, task file organization?
- [ ] All tasks idempotent?
- [ ] Task timeout limits set?

### Billing
- [ ] Payment provider (Stripe)?
- [ ] Tier definitions and limits?
- [ ] Free tier vs trial vs reverse trial?
- [ ] Webhook events to handle?
- [ ] Usage metering approach?

### Email
- [ ] Email provider chosen?
- [ ] List of transactional emails for MVP?
- [ ] Sending: synchronous or background task?

### Security
- [ ] CORS origins explicitly listed?
- [ ] Encryption service for sensitive data at rest?
- [ ] SQL injection prevention for AI-generated queries?
- [ ] Webhook signature verification?
- [ ] Security headers configured?

### Infrastructure
- [ ] Deployment platform chosen?
- [ ] `docker-compose.yml` for local dev?
- [ ] CI/CD pipeline defined?
- [ ] Environment variable template (`.env.example`)?
- [ ] Health check endpoint designed?

### Developer Experience
- [ ] `Makefile` with dev/test/lint/migrate targets?
- [ ] Linter + formatter configured (Ruff)?
- [ ] Pre-commit hooks set up?
- [ ] `pyproject.toml` for all Python config?
- [ ] Git branching strategy documented?

### Observability
- [ ] Structured logging with `structlog`?
- [ ] Request ID tracking middleware?
- [ ] Error tracking (Sentry)?
- [ ] Key events to log documented?

---

> [!TIP]
> **Print this checklist. Go through it line by line. Every unchecked box is a decision you'll have to make mid-sprint, which is the most expensive time to make architectural decisions.**
>
> The goal isn't to build all of this before launch. The goal is to **know what you'll build and when**, so you don't accidentally paint yourself into a corner.

