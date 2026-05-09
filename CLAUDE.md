# Spendly — CLAUDE.md

> AI agent instructions and architecture reference for the Spendly expense tracker project.
> Keep this file up-to-date as the codebase evolves.

---

## 1. Project Overview

**Spendly** is a personal finance tracking SaaS targeting the Indian market.
Users log expenses, view category breakdowns, and understand spending patterns over time.
Currency is Indian Rupees (₹). MVP is dashboard-first with a clean, minimal UI.

- **Repo:** `https://github.com/Vikas-sheel/expense-tracker`
- **Stack:** React + TypeScript + Vite · Tailwind CSS · Spring Boot · PostgreSQL · JWT
- **Monorepo layout:** `frontend/` and `backend/` at repo root

---

## 2. Product Vision

> "Track every rupee. Own your finances."

Core user promise: log an expense in under 10 seconds and immediately understand where money is going.

**MVP feature set (in priority order):**
1. Auth — register / sign in with JWT
2. Dashboard — monthly total + category bar chart
3. Expense log — add / edit / delete expense (category, amount, date, note)
4. Category breakdown — per-category totals + progress bars
5. Time filter — last 7 days · last 30 days · this month · custom range

**Out of scope for MVP:** budgets, recurring expenses, multi-currency, export, team/shared accounts.

---

## 3. Architecture Overview

```
┌─────────────────────────────────────────────────────────┐
│                      Browser                            │
│  React + TypeScript + Vite  (port 5173)                 │
│  Tailwind CSS · React Query · React Router              │
└──────────────────────┬──────────────────────────────────┘
                       │ REST / JSON  (Bearer JWT)
┌──────────────────────▼──────────────────────────────────┐
│             Spring Boot API  (port 8080)                │
│  Controllers → Services → Repositories → JPA entities   │
└──────────────────────┬──────────────────────────────────┘
                       │
              ┌────────▼────────┐
              │   PostgreSQL    │
              │  (local / prod) │
              └─────────────────┘
```

- **No BFF layer.** Frontend calls Spring Boot directly.
- **Single origin in dev.** Vite proxy `/api/*` → `http://localhost:8080` to avoid CORS friction.
- **Stateless backend.** JWT carries identity; no server-side sessions.

---

## 4. Frontend Structure

```
frontend/
├── public/
├── src/
│   ├── api/               # Axios instances + per-resource API functions
│   │   ├── client.ts      # Axios instance with JWT interceptor
│   │   ├── auth.ts
│   │   └── expenses.ts
│   ├── components/
│   │   ├── ui/            # Primitive, unstyled-logic components (Button, Input, Badge…)
│   │   └── features/      # Domain components (ExpenseCard, CategoryBar, MonthPicker…)
│   ├── hooks/             # Custom hooks wrapping React Query calls
│   ├── pages/             # Route-level components (Landing, Dashboard, Login, Register)
│   ├── stores/            # Zustand slices (auth state only)
│   ├── types/             # Shared TypeScript interfaces
│   ├── utils/             # formatCurrency, formatDate, groupByCategory helpers
│   ├── App.tsx
│   └── main.tsx
├── index.html
├── vite.config.ts
├── tailwind.config.ts
└── tsconfig.json
```

**Rule:** pages fetch data via React Query hooks; components are pure presentational or use local state only.

---

## 5. Backend Structure

```
backend/
├── src/main/java/com/spendly/
│   ├── SpendlyApplication.java
│   ├── config/
│   │   ├── SecurityConfig.java      # Spring Security + JWT filter chain
│   │   └── CorsConfig.java
│   ├── controller/
│   │   ├── AuthController.java
│   │   └── ExpenseController.java
│   ├── dto/
│   │   ├── request/                 # LoginRequest, RegisterRequest, ExpenseRequest
│   │   └── response/                # AuthResponse, ExpenseResponse, SummaryResponse
│   ├── entity/
│   │   ├── User.java
│   │   └── Expense.java
│   ├── repository/
│   │   ├── UserRepository.java
│   │   └── ExpenseRepository.java
│   ├── service/
│   │   ├── AuthService.java
│   │   ├── ExpenseService.java
│   │   └── JwtService.java
│   └── exception/
│       ├── GlobalExceptionHandler.java
│       └── ResourceNotFoundException.java
└── src/main/resources/
    ├── application.properties
    └── application-dev.properties
```

**Rule:** Controllers are thin — they validate the request DTO and call a service method. All business logic lives in services.

---

## 6. API Architecture

Base path: `/api/v1`

### Auth
| Method | Path | Auth | Description |
|--------|------|------|-------------|
| POST | `/auth/register` | None | Create account |
| POST | `/auth/login` | None | Returns JWT |

### Expenses
| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/expenses` | JWT | List user's expenses (supports `?from=&to=&category=`) |
| POST | `/expenses` | JWT | Create expense |
| PUT | `/expenses/{id}` | JWT | Update expense |
| DELETE | `/expenses/{id}` | JWT | Delete expense |

### Summary
| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/expenses/summary` | JWT | Monthly total + per-category totals |

**Response envelope (all endpoints):**
```json
{
  "success": true,
  "data": { ... },
  "message": "OK"
}
```
Error responses use `success: false` with a `message` string. Never expose stack traces.

---

## 7. Authentication Flow

```
Register/Login
    │
    ▼
POST /api/v1/auth/login
    │
    ▼
Spring Security validates credentials
    │
    ▼
JwtService.generateToken(user)  ──►  { token: "eyJ..." }
    │
    ▼
Frontend stores token in localStorage (key: "spendly_token")
    │
    ▼
Axios interceptor adds:  Authorization: Bearer <token>
    │
    ▼
JwtAuthFilter validates token on every protected request
    │
    ▼
SecurityContextHolder.setAuthentication(...)
```

- JWT expiry: **24 hours** for MVP.
- On 401 response, frontend clears localStorage and redirects to `/login`.
- Zustand `authStore` holds `{ user, token, isAuthenticated }`.

---

## 8. Database Design

```sql
-- Users
CREATE TABLE users (
    id          BIGSERIAL PRIMARY KEY,
    name        VARCHAR(100) NOT NULL,
    email       VARCHAR(150) NOT NULL UNIQUE,
    password    VARCHAR(255) NOT NULL,   -- BCrypt hashed
    created_at  TIMESTAMP DEFAULT NOW()
);

-- Expenses
CREATE TABLE expenses (
    id          BIGSERIAL PRIMARY KEY,
    user_id     BIGINT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    title       VARCHAR(200) NOT NULL,
    amount      NUMERIC(12, 2) NOT NULL,
    category    VARCHAR(50) NOT NULL,    -- 'Bills' | 'Food' | 'Health' | 'Transport' | 'Other'
    expense_date DATE NOT NULL,
    note        TEXT,
    created_at  TIMESTAMP DEFAULT NOW(),
    updated_at  TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_expenses_user_date ON expenses(user_id, expense_date DESC);
```

**Categories (fixed for MVP):** `Bills`, `Food`, `Health`, `Transport`, `Other`

Category color map (used by both frontend and landing page):
- Bills → `#2D6A4F` (forest green)
- Food → `#E8A838` (amber)
- Health → `#7B9CBF` (steel blue)
- Transport → `#8B7BAC` (muted purple)
- Other → `#A0A0A0` (grey)

---

## 9. State Management

| What | Where | Why |
|------|-------|-----|
| Auth (user + token) | Zustand `authStore` | Needs to persist across pages |
| Server data (expenses, summary) | React Query | Caching, background refetch, loading states |
| UI state (modals, filters) | `useState` in component | Local, no need to share |

**Do not** put server data in Zustand. React Query is the source of truth for anything that comes from the API.

Query keys convention:
```ts
['expenses']                          // full list
['expenses', { from, to, category }]  // filtered
['summary', { month, year }]          // monthly summary
```

---

## 10. UI/UX Principles

Derived from landing page visual language:

| Principle | Implementation |
|-----------|---------------|
| Warm neutral background | `bg-[#F5F4F0]` as page background |
| Near-black text | `text-[#1A1A1A]` for headings |
| Forest green accent | `text-[#2D6A4F]` for italics / positive values |
| Orange brand accent | `#C4873A` for logo, primary CTA |
| Clean typography | `font-serif` for hero headings, `font-sans` for body |
| Card-based dashboard | White cards `bg-white rounded-2xl shadow-sm` |
| Minimal chrome | No sidebar in MVP; top nav only |
| Progress bars for categories | Animated `div` width set via inline style |

**Typography scale** (Tailwind):
- Page headings: `text-4xl font-bold font-serif`
- Section headings: `text-xl font-semibold`
- Body: `text-sm text-gray-600`
- Amounts: `text-2xl font-bold tabular-nums`

---

## 11. Reusable Component Patterns

### Button
```tsx
// variants: 'primary' | 'ghost'
<Button variant="primary" onClick={...}>Start tracking free</Button>
<Button variant="ghost">Sign in</Button>
```

### CategoryBar
```tsx
<CategoryBar
  category="Food"
  amount={3200}
  total={12450}
  color="#E8A838"
/>
```
Renders label, amount (₹ formatted), and an animated width bar.

### AmountDisplay
```tsx
<AmountDisplay amount={12450} />  // renders ₹12,450
```
Always use this — never inline currency formatting.

### ExpenseForm
Modal form with fields: title, amount (number), category (select), date (date input), note (textarea).
Calls `useCreateExpense` or `useUpdateExpense` mutation on submit.

---

## 12. Folder Structure (flat rules)

- Max 1 level of nesting inside `components/ui/` and `components/features/`
- One component per file; filename = component name in PascalCase
- Co-locate the component's types at the top of the same file (no separate `.types.ts` unless shared)
- `hooks/use<Resource>.ts` wraps all React Query calls for that resource
- `api/<resource>.ts` contains only the raw Axios call functions (no React Query here)

---

## 13. Environment Variables

### Frontend (`frontend/.env.local`)
```
VITE_API_BASE_URL=http://localhost:8080/api/v1
```

### Backend (`backend/src/main/resources/application-dev.properties`)
```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/spendly
spring.datasource.username=postgres
spring.datasource.password=postgres
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

jwt.secret=<256-bit-random-hex>
jwt.expiration=86400000

server.port=8080
```

**Never commit** `.env.local` or `application-dev.properties`. Both are in `.gitignore`.

---

## 14. Local Development Setup

### Prerequisites
- Node 20+, npm 10+
- Java 21, Maven 3.9+
- PostgreSQL 15+ running locally

### Steps

```bash
# 1. Clone
git clone https://github.com/Vikas-sheel/expense-tracker.git
cd expense-tracker

# 2. Create DB
psql -U postgres -c "CREATE DATABASE spendly;"

# 3. Backend
cd backend
cp src/main/resources/application-dev.properties.example src/main/resources/application-dev.properties
# Edit DB credentials and JWT secret
mvn spring-boot:run -Dspring-boot.run.profiles=dev

# 4. Frontend (new terminal)
cd frontend
npm install
cp .env.example .env.local
npm run dev
```

App runs at: `http://localhost:5173`
API runs at: `http://localhost:8080`

---

## 15. Build Commands

### Frontend
```bash
npm run dev          # dev server on :5173
npm run build        # production build → dist/
npm run preview      # preview production build locally
npm run lint         # ESLint check
npm run type-check   # tsc --noEmit
```

### Backend
```bash
mvn spring-boot:run                    # dev run
mvn clean package -DskipTests         # build JAR
mvn test                               # run all tests
java -jar target/spendly-*.jar        # run JAR directly
```

---

## 16. Deployment Workflow

```
feature branch  →  PR to main  →  CI (GitHub Actions)  →  merge  →  deploy
```

**GitHub Actions CI** (`.github/workflows/ci.yml`):
1. Frontend: `npm ci && npm run type-check && npm run lint && npm run build`
2. Backend: `mvn clean verify`

**Frontend deploy:** Vercel — auto-deploys on push to `main`. Set `VITE_API_BASE_URL` in Vercel env.

**Backend deploy:** Railway or Render — set env vars via dashboard, deploys from Dockerfile or Maven buildpack.

---

## 17. Git Workflow

```
main            ← production-ready, protected
  └── feature/  ← all work branches
  └── fix/      ← bug fixes
```

Branch naming:
```
feature/expense-list
feature/auth-flow
fix/category-filter-bug
```

Commit message format:
```
feat: add category breakdown on dashboard
fix: correct JWT expiry header parsing
chore: add .gitignore for backend secrets
```

PRs require passing CI before merge. Squash merge to keep `main` history clean.

---

## 18. Coding Standards

### TypeScript / React
- Strict mode on (`"strict": true` in tsconfig)
- No `any` — use `unknown` with type guards if needed
- Functional components only, no class components
- Props interfaces named `<Component>Props`
- Avoid default exports — use named exports everywhere except page components
- `const` over `let`; never `var`
- Format with Prettier (`printWidth: 100`, `singleQuote: true`)

### Java / Spring Boot
- DTOs for all request/response — never expose entity directly from controller
- `@Valid` on all `@RequestBody` parameters
- Services return domain objects or throw typed exceptions — never `null`
- Use `Optional` correctly — call `.orElseThrow()` with a descriptive exception
- All monetary values as `BigDecimal` in Java, `NUMERIC(12,2)` in DB
- Log with SLF4J `private static final Logger log = LoggerFactory.getLogger(...)` — no `System.out`

---

## 19. Performance Rules

- **Frontend:** Lazy-load all page-level routes with `React.lazy` + `Suspense`
- **Frontend:** React Query default stale time: 30 seconds for expense list, 5 minutes for summary
- **Frontend:** `useMemo` for expensive category grouping computations
- **Backend:** Expenses query always filters by `user_id` — never do a full table scan
- **Backend:** Use JPA `@Query` with pagination for expense list (default page size: 50)
- **DB:** Index on `(user_id, expense_date DESC)` is mandatory — already in schema above

---

## 20. Security Rules

- Passwords: BCrypt with strength 12 (`BCryptPasswordEncoder(12)`)
- JWT secret: minimum 256-bit random value — **never hardcode** in source
- All `/api/v1/expenses/**` routes require a valid JWT — enforced in `SecurityConfig`
- Ownership check in every service method: `expense.getUserId() != currentUserId → 403`
- SQL: use Spring Data JPA only — no native queries with string concatenation
- CORS: whitelist only `http://localhost:5173` (dev) and the Vercel domain (prod)
- No sensitive data in JWT payload — only `userId` and `email`
- Rate limiting: add Spring `bucket4j` on auth endpoints before going to production

---

## 21. AI Agent Instructions

When working on this codebase:

1. **Always check ownership** — any service method touching expenses must verify `expense.getUserId().equals(currentUserId)`. Never skip this.

2. **Currency formatting** — amounts are always `BigDecimal` in Java and `number` in TypeScript. Use `formatCurrency(amount)` util on the frontend. Never format inline.

3. **Category values are an enum** — valid values: `Bills`, `Food`, `Health`, `Transport`, `Other`. Validate on both frontend (select) and backend (`@Pattern` or enum validation).

4. **API response shape** — always wrap in `{ success, data, message }`. Don't return raw entities.

5. **React Query mutation pattern:**
   ```ts
   const { mutate, isPending } = useMutation({
     mutationFn: createExpense,
     onSuccess: () => queryClient.invalidateQueries({ queryKey: ['expenses'] }),
   })
   ```

6. **Spring Security context** — get current user ID from `SecurityContextHolder`:
   ```java
   String email = SecurityContextHolder.getContext().getAuthentication().getName();
   User user = userRepository.findByEmail(email).orElseThrow();
   ```

7. **Never put business logic in controllers.** If you find yourself writing `if` statements in a controller, move them to the service.

8. **Tailwind class ordering** — layout → spacing → sizing → color → typography → state. Use Prettier Tailwind plugin.

9. **No console.log in committed code.** Use `log.debug(...)` in Java; remove all `console.log` before committing JS.

---

## 22. Common Debugging Commands

```bash
# Check backend is running
curl http://localhost:8080/api/v1/auth/login -X POST \
  -H "Content-Type: application/json" \
  -d '{"email":"test@test.com","password":"password"}'

# Check DB connection (psql)
psql -U postgres -d spendly -c "\dt"

# View Spring Boot logs live
mvn spring-boot:run | grep -E "ERROR|WARN|INFO"

# Frontend type errors
cd frontend && npx tsc --noEmit

# Check Vite proxy is working
curl http://localhost:5173/api/v1/auth/login -X POST \
  -H "Content-Type: application/json" \
  -d '{"email":"test@test.com","password":"password"}'

# List all expenses for a user (replace token)
curl http://localhost:8080/api/v1/expenses \
  -H "Authorization: Bearer <token>"
```

---

## 23. Developer Best Practices

- Run `npm run type-check` and `mvn verify` before pushing any PR
- When adding a new endpoint, add it to the API table in section 6 of this file
- When adding a new category, update: DB enum comment, frontend select options, color map, and this file's section 8
- Keep `application-dev.properties` out of git; add `.example` version with placeholder values
- Seed data: create a `data.sql` in `src/main/resources/` for dev seeding — Spring Boot loads it on startup in dev profile
- Prefer `PATCH` over `PUT` if only updating a subset of fields (once out of MVP)

---

## 24. Technical Debt Notes

Items to address after MVP:

| Item | Priority | Notes |
|------|----------|-------|
| JWT refresh token | High | Current 24h expiry forces re-login |
| Input sanitization | High | Add `@Size`, `@NotBlank` to all DTOs |
| Pagination on expense list | Medium | Add before list grows beyond ~100 items |
| Error boundary in React | Medium | Wrap Dashboard in `<ErrorBoundary>` |
| DB migrations with Flyway | Medium | Replace `ddl-auto=update` with Flyway |
| Unit tests for services | Medium | AuthService and ExpenseService coverage |
| Rate limiting on auth | High | Prevent brute-force before going live |
| HTTPS enforcement | High | Redirect HTTP → HTTPS in production |

---

## 25. Future Scalability Notes

- **Budget feature:** add `budgets` table with `(user_id, category, month, year, limit_amount)`. Dashboard shows remaining budget per category.
- **Recurring expenses:** add `is_recurring` + `recurrence_type` fields to `expenses`. Background job (Spring `@Scheduled`) creates monthly copies.
- **Export:** `GET /expenses/export?format=csv` — stream CSV using Spring's `StreamingResponseBody`.
- **Multi-currency:** add `currency` column to `expenses`; store a `base_currency` per user; convert on summary query using an exchange rate cache.
- **Mobile app:** Spring Boot API is already REST — a React Native app can reuse the same backend with minimal changes.
- **Horizontal scaling:** Because the backend is stateless (JWT), adding more instances behind a load balancer requires no session sharing. Just ensure DB connection pool is tuned (`HikariCP` max-pool-size).
