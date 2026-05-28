## System Architecture

### Architecture Overview

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [CLAUDE.md](https://github.com/SpaceyaTech/colabs.v2/blob/main/CLAUDE.md)
- [README.md](https://github.com/SpaceyaTech/colabs.v2/blob/main/README.md)
- [supabase/functions/github-issues/index.ts](https://github.com/SpaceyaTech/colabs.v2/blob/main/supabase/functions/github-issues/index.ts)
- [src/integrations/supabase/client.ts](https://github.com/SpaceyaTech/colabs.v2/blob/main/src/integrations/supabase/client.ts)
- [src/pages/Project.tsx](https://github.com/SpaceyaTech/colabs.v2/blob/main/src/pages/Project.tsx)
- [src/components/dashboard/IssuesTab.tsx](https://github.com/SpaceyaTech/colabs.v2/blob/main/src/components/dashboard/IssuesTab.tsx)

</details>

# Architecture Overview

Colabs is an open-source platform designed to unify fragmented developer workflows by connecting them with open-source projects, freelance gigs, and collaborative teams. The system bridges GitHub-based contributions with a structured freelance marketplace, allowing users to claim issues, submit proposals, and track progress via a centralized dashboard.

The project is architected as a Single Page Application (SPA) using React 18, TypeScript, and Vite 5. It follows a "Backend-as-a-Service" model powered entirely by Supabase, utilizing PostgreSQL for data storage, Supabase Auth for identity management, and Edge Functions for server-side logic and third-party integrations.

Sources: [CLAUDE.md:12-16](), [README.md:38-42]()

## System Tier Architecture

The architecture consists of a frontend client interacting directly with Supabase services and external APIs (primarily GitHub). There is no custom middle-tier server; all business logic that requires elevated privileges or secret management is encapsulated within Supabase Edge Functions.

### High-Level Component Diagram

This diagram illustrates the relationship between the React frontend, the Supabase backend services, and the external GitHub integration.

```mermaid
graph TD
    Client[React SPA - Vite/TS] --> Auth[Supabase Auth]
    Client --> DB[(PostgreSQL + RLS)]
    Client --> EF[Supabase Edge Functions]
    EF --> GitHubAPI[GitHub REST API]
    EF --> DB
    Client -.-> Storage[Supabase Storage]
```

Sources: [CLAUDE.md:12-16](), [supabase/functions/github-issues/index.ts:31-36]()

## Frontend Architecture

The frontend is built on React 18 and follows a strict separation of concerns between data fetching, state management, and presentation.

### Core Technology Stack

| Layer | Technology | Description |
| :--- | :--- | :--- |
| Framework | React 18 + TypeScript | Component-based UI logic with strict typing. |
| Build Tool | Vite 5 | Development and production build pipeline. |
| State Management | TanStack Query (v5) | Manages all asynchronous server state. |
| Styling | Tailwind CSS + shadcn/ui | Utility-first styling with accessible Radix primitives. |
| Routing | React Router DOM (v6) | Client-side navigation and route management. |

Sources: [README.md:78-88](), [CLAUDE.md:175-180]()

### Component Design Philosophy

The project enforces a "smart vs. dumb" component pattern. Pages and container components own the data lifecycle and fetching logic, while presentational components receive data via props. Data fetching is strictly prohibited inside presentational components to maintain clarity and reusability.

Sources: [CLAUDE.md:158-161]()

## Data and Security Model

Security is enforced at the database level through PostgreSQL Row Level Security (RLS). Every query executed by the client is subject to RLS policies evaluated against the user's `auth.uid()`.

### Row Level Security (RLS) Patterns

| Pattern | Implementation Logic | Usage Example |
| :--- | :--- | :--- |
| **Owner-only** | `USING (auth.uid() = user_id)` | User profiles, private drafts. |
| **Public Read** | `USING (visibility = 'public')` | Open-source projects, public gigs. |
| **Membership** | `USING (is_team_member(auth.uid(), team_id))` | Team-specific project boards. |
| **Role-based** | `USING (get_user_org_role(...) IN ('admin'))` | Organization settings. |

Sources: [CLAUDE.md:125-132](), [CLAUDE.md:300-320]()

### GitHub Integration Flow

The system manages two distinct OAuth flows:

1. **Auth Flow**: Handles user sign-in/up via Supabase Auth.
2. **Integration Flow**: Connects a logged-in user's GitHub account to sync repositories and issues using a separate OAuth App with `repo` scope.

```mermaid
sequenceDiagram
    participant User as User Browser
    participant Client as React App
    participant EF as Edge Function
    participant GH as GitHub API
    participant DB as PostgreSQL

    User->>Client: Connect GitHub
    Client->>EF: Invoke github-issues
    EF->>DB: Fetch access_token (Service Role)
    DB-->>EF: Token
    EF->>GH: GET /repos/:owner/:repo/issues
    GH-->>EF: Issues Data
    EF->>Client: Transformed UnifiedIssue[]
    Client->>User: Display Issues Tab
```

Sources: [CLAUDE.md:135-145](), [supabase/functions/github-issues/index.ts:70-120]()

## Server-Side Logic (Edge Functions)

All server-side code runs in Supabase Edge Functions on the Deno runtime. These functions are used for tasks that cannot be performed securely on the client, such as:

- Calling the GitHub API with sensitive `access_tokens`.
- Handling Webhooks (Stripe, GitHub).
- Performing database operations that bypass RLS using the `SUPABASE_SERVICE_ROLE_KEY`.

### Integration Secret Management

Sensitive tokens (like GitHub `access_token`) are stored in a dedicated `github_integration_secrets` table. This table has RLS enabled but **no policies**, ensuring it is unreachable by any client-side query. Only Edge Functions, using the Service Role key, can access these secrets.

Sources: [CLAUDE.md:345-355](), [supabase/functions/github-issues/index.ts:70-85]()

## Repository Structure

```
src/
├── components/          # UI primitives and feature-specific components
├── hooks/               # TanStack Query hooks for server-state
├── pages/               # Route-level components (Project, Issues, etc.)
├── integrations/        # Supabase client singleton and auto-generated types
└── lib/                 # Utilities, Zod schemas, and formatters

supabase/
├── functions/           # Deno-based Edge Functions
└── migrations/          # Append-only SQL schema definitions
```

Sources: [CLAUDE.md:27-50]()

## Conclusion

The architecture of Colabs leverages a modern "serverless" SPA approach, offloading infrastructure management to Supabase. By enforcing RLS at the database layer and utilizing Deno-based Edge Functions for integration logic, the system maintains a secure, scalable, and highly responsive environment for developer collaboration. All data flow is managed through React Query, ensuring efficient caching and synchronization between the client and the Supabase PostgreSQL backend.

Sources: [CLAUDE.md:12-16](), [README.md:135-140]()

### Security & Threat Model

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [CLAUDE.md](https://github.com/SpaceyaTech/colabs.v2/blob/main/CLAUDE.md)
- [supabase/migrations/20250903061440_108d275d-5dbc-41ff-9ca7-b72fca7b7707.sql](https://github.com/SpaceyaTech/colabs.v2/blob/main/supabase/migrations/20250903061440_108d275d-5dbc-41ff-9ca7-b72fca7b7707.sql)
- [supabase/functions/github-issues/index.ts](https://github.com/SpaceyaTech/colabs.v2/blob/main/supabase/functions/github-issues/index.ts)
- [src/pages/SubmitProposal.tsx](https://github.com/SpaceyaTech/colabs.v2/blob/main/src/pages/SubmitProposal.tsx)
- [src/pages/Project.tsx](https://github.com/SpaceyaTech/colabs.v2/blob/main/src/pages/Project.tsx)
- [src/components/CreateGigDialog.tsx](https://github.com/SpaceyaTech/colabs.v2/blob/main/src/components/CreateGigDialog.tsx)

</details>

# Security & Threat Model

The Security & Threat Model for Colabs centers on a decentralized serverless architecture powered by Supabase. Security is enforced primarily at the database layer through Row Level Security (RLS) and at the edge through authenticated Deno functions. This model ensures that data integrity and privacy are maintained without a traditional backend server, relying on PostgreSQL policies and cryptographic JWT verification to authorize every request.

Key focus areas include the isolation of sensitive GitHub OAuth tokens, the strict separation of client-side and server-side secrets, and the implementation of append-only migrations to prevent schema tampering.

## Authentication and Authorization

Colabs employs a two-tier authentication strategy. Primary user authentication is handled by Supabase Auth, while integration with external services (like GitHub) uses a separate OAuth flow to obtain scoped access tokens.

### Identity Management

All user-facing routes and data operations are gated by the user's session. The application uses a `useAuth` hook and `AuthGuard` components to ensure that only authenticated users can access protected features like submitting proposals or creating projects.

Sources: [CLAUDE.md:144-156](), [src/pages/SubmitProposal.tsx:28]()

### Role-Based Access Control (RBAC)

Authorization is enforced via Row Level Security (RLS) policies. These policies evaluate the `auth.uid()` of the requesting user against table columns (like `creator_id` or `user_id`) to grant or deny access.

```mermaid
flowchart TD
    User[User Request] --> Auth[Supabase Auth]
    Auth --> JWT[JWT with auth.uid]
    JWT --> RLS{RLS Policy}
    RLS -- Match --> DB[(PostgreSQL)]
    RLS -- No Match --> Empty[Empty Result Set]
```

The diagram above shows the flow of a request through the RLS security layer. Sources: [CLAUDE.md:131-142]()

## Data Security and RLS Patterns

RLS is the primary enforcement layer. Every table in the system must have RLS enabled. If a table has RLS enabled but no policies, it returns zero rows by default, serving as a "fail-safe" mechanism.

### Canonical Policy Patterns

The project utilizes four main patterns for securing data:

- **Owner-only:** `USING (auth.uid() = user_id)`
- **Public Read / Owner Write:** Specific for projects and public profiles.
- **Membership-based:** Utilizing security definer functions like `is_team_member()`.
- **Role-based:** Evaluating organization roles (Owner, Admin, Member).

Sources: [CLAUDE.md:131-142](), [CLAUDE.md:310-335]()

### Example: Projects Table RLS

The `projects` table implements a mix of public visibility and owner-controlled modifications.

| Operation | Policy Logic | Description |
| :--- | :--- | :--- |
| SELECT | `visibility = 'public' OR visibility = 'unlisted' OR auth.uid() = creator_id` | Allows public viewing of public projects while restricting private ones to the owner. |
| INSERT | `auth.uid() = creator_id` | Ensures users can only create projects attributed to themselves. |
| UPDATE | `auth.uid() = creator_id` | Restricts editing to the original creator. |
| DELETE | `auth.uid() = creator_id` | Restricts deletion to the original creator. |

Sources: [supabase/migrations/20250903061440_108d275d-5dbc-41ff-9ca7-b72fca7b7707.sql:35-59]()

## Secret Management

A critical component of the threat model is the prevention of secret leakage to the client-side bundle.

### Secret Categorization

| Secret Type | Storage Location | Access Method |
| :--- | :--- | :--- |
| **Client Keys** | `.env` (prefixed with `VITE_`) | Bundled in React code. |
| **Service Keys** | Supabase Vault | `Deno.env.get()` in Edge Functions. |
| **OAuth Secrets** | Supabase Edge Secrets | `npx supabase secrets set`. |
| **User Tokens** | `github_integration_secrets` table | Service Role Key bypass of RLS. |

Sources: [CLAUDE.md:345-360](), [supabase/functions/github-issues/index.ts:50-70]()

### Sensitive Token Isolation

GitHub `access_tokens` are stored in a dedicated table (`github_integration_secrets`). This table is configured with RLS enabled but **zero** public policies. Only the `SUPABASE_SERVICE_ROLE_KEY`, which bypasses RLS, can access these tokens within a secure Edge Function environment.

Sources: [CLAUDE.md:362-372](), [supabase/functions/github-issues/index.ts:70-95]()

## Threat Mitigation in Edge Functions

Supabase Edge Functions act as the secure bridge between the client and external APIs (GitHub).

```mermaid
sequenceDiagram
    participant Client as "React Client"
    participant Edge as "Deno Edge Function"
    participant DB as "PostgreSQL (Service Role)"
    participant GitHub as "GitHub API"

    Client->>Edge: Invoke with User JWT
    Edge->>Edge: Verify JWT (auth.getUser)
    Edge->>DB: Fetch access_token (Bypass RLS)
    DB-->>Edge: encrypted_token
    Edge->>GitHub: Request with token
    GitHub-->>Edge: Data
    Edge-->>Client: Filtered Response
```

The sequence above illustrates how sensitive GitHub tokens are handled without ever exposing them to the browser. Sources: [supabase/functions/github-issues/index.ts:35-120]()

### Security Constraints for Functions

- **CORS Handling:** Strict `Access-Control-Allow-Origin` headers. Sources: [supabase/functions/github-issues/index.ts:4-7]()

- **JWT Verification:** Every function call (except webhooks) must verify the user's identity via `supabase.auth.getUser(token)`. Sources: [supabase/functions/github-issues/index.ts:45-58]()
- **Error Masking:** Edge functions are instructed never to expose stack traces; they return generic "Internal server error" messages to prevent information disclosure. Sources: [CLAUDE.md:298-306]()

## Input Validation and Storage Security

### File Upload Protection

To prevent malicious uploads, the application implements multi-stage validation for files (such as resumes).

1. **MIME Type Check:** Validated against a whitelist (e.g., `application/pdf`).
2. **Extension Check:** Verified against allowed types (`pdf`, `doc`, `docx`).
3. **Size Limits:** Strictly enforced (e.g., 5MB for resumes, 10MB for general uploads).
4. **Storage Policies:** RLS on the `storage.objects` table ensures users can only update/delete their own uploads.

Sources: [src/pages/SubmitProposal.tsx:135-165](), [supabase/migrations/20250903061440_108d275d-5dbc-41ff-9ca7-b72fca7b7707.sql:67-85]()

### Schema Integrity

Database migrations are strictly **append-only**. Modifying existing migration files is prohibited to maintain a verifiable audit trail of schema changes and to prevent "drift" between local and production environments.
Sources: [CLAUDE.md:310-315](), [CLAUDE.md:386]()

## Summary

The Colabs security model is built on the principle of **Defense in Depth**. By layering Supabase Auth, PostgreSQL RLS, and Deno Edge Functions, the system ensures that user data and third-party integrations remain isolated. The architecture specifically addresses common threats such as token theft, unauthorized data access, and malicious file uploads through strict server-side validation and secure secret management.

### Performance & Optimization

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.agents/optimization.md](https://github.com/SpaceyaTech/colabs.v2/blob/main/.agents/optimization.md)
- [CLAUDE.md](https://github.com/SpaceyaTech/colabs.v2/blob/main/CLAUDE.md)
- [src/pages/Project.tsx](https://github.com/SpaceyaTech/colabs.v2/blob/main/src/pages/Project.tsx)
- [src/components/dashboard/IssuesTab.tsx](https://github.com/SpaceyaTech/colabs.v2/blob/main/src/components/dashboard/IssuesTab.tsx)
- [supabase/functions/github-issues/index.ts](https://github.com/SpaceyaTech/colabs.v2/blob/main/supabase/functions/github-issues/index.ts)
- [src/pages/AllIssues.tsx](https://github.com/SpaceyaTech/colabs.v2/blob/main/src/pages/AllIssues.tsx)

</details>

# Performance & Optimization

Performance and optimization within the Colabs project focus on ensuring a highly responsive Single Page Application (SPA) that minimizes bundle size, optimizes React rendering, and manages efficient data fetching from Supabase and external APIs like GitHub. The strategy encompasses client-side state management, efficient database interactions, and specialized Edge Function patterns to maintain Core Web Vitals (CWV).

The project adheres to a "Specialist Agent" model where optimization rules are maintained as a domain-specific guide for developers, covering bundle size, React rendering, React Query caching, database indexing, and CWV.
Sources: [CLAUDE.md:52-61](), [.agents/optimization.md]()

## Data Fetching & State Management

The core of the application's performance relies on TanStack React Query for server-state management. This replaces manual `useEffect` and `useState` patterns, which are explicitly discouraged to avoid redundant renders and complex state synchronization.

### React Query Implementation

The project uses specific query keys and "gated" fetching to prevent unnecessary network requests. For example, queries are often disabled until a dependency (like a `userId` or `session`) is available.

```mermaid
flowchart TD
    A[Component Mounts] --> B{Auth Session?}
    B -- No --> C[Query Disabled]
    B -- Yes --> D[Execute QueryFn]
    D --> E[Check Query Cache]
    E -- Stale/Missing --> F[Supabase/API Call]
    E -- Fresh --> G[Return Cached Data]
    F --> H[Update Cache]
    H --> I[Render Data]
    G --> I
```

The diagram above shows the logic for gated data fetching used throughout the application to minimize redundant network traffic.
Sources: [CLAUDE.md:214-228](), [src/pages/Project.tsx:115-125]()

### Cache Invalidation

To maintain data consistency without full page reloads, the project uses mutation-based cache invalidation. Upon successful data modification (e.g., creating a project or updating a gig), specific query keys are invalidated to trigger background refetching.
Sources: [CLAUDE.md:231-244]()

## Frontend Rendering Optimization

The application optimizes React performance by separating data ownership from presentation and utilizing standard React optimization hooks.

### Component Architecture

A strict mental model is enforced: **Components receive data; they don't fetch it.** Pages and container components own the data lifecycle, while presentational components are optimized for rendering speed.
Sources: [CLAUDE.md:173-176]()

| Strategy | Implementation | Benefit |
| :--- | :--- | :--- |
| **Gated Queries** | `enabled: !!dependency` | Prevents spurious empty renders before async data is ready. |
| **Explicit Column Selection** | `.select('id, name')` | Reduces payload size compared to `SELECT *`. |
| **Memoization** | `useMemo`, `useCallback` | Prevents expensive recalculations and stable function references across renders. |
| **Skeleton Loaders** | `Skeleton` component | Improves perceived performance during async operations. |

Sources: [CLAUDE.md:214-252](), [src/pages/Project.tsx:103-112](), [src/pages/GigDetails.tsx:75-90]()

### Handling Large Lists

For features like the Issue Explorer and Kanban boards, the application uses `useMemo` to handle client-side filtering and sorting, ensuring that these operations do not block the UI thread during user input.
Sources: [src/pages/AllIssues.tsx:317-357](), [src/components/dashboard/IssuesTab.tsx:441-470]()

## Edge Function Performance

All server-side logic runs in Supabase Edge Functions on the Deno runtime. These are optimized for low-latency execution and efficient resource usage.

### Optimization Patterns

1. **CORS Preflight Handling**: Every function immediately handles `OPTIONS` requests to minimize latency for cross-origin browser requests.
2. **Service Role Usage**: Functions use the `SUPABASE_SERVICE_ROLE_KEY` to bypass Row Level Security (RLS) internally, which reduces the overhead of policy evaluation for administrative or cross-user data processing.
3. **Error Isolation**: Functions use `try-catch` blocks that catch internal errors but return generic messages to the client, preventing stack trace exposure and ensuring consistent response structures.

```mermaid
sequenceDiagram
    participant Browser as Client Browser
    participant Edge as Edge Function (Deno)
    participant GH as GitHub API
    participant DB as Supabase DB

    Browser->>Edge: POST /github-issues (JWT)
    activate Edge
    Edge->>DB: Fetch access_token (Service Role)
    DB-->>Edge: Token returned
    loop For each repository
        Edge->>GH: Fetch Issues (Auth Token)
        GH-->>Edge: JSON Data
    end
    Edge->>Edge: Transform & Filter Data
    Edge-->>Browser: Optimized JSON Response
    deactivate Edge
```

This sequence shows how the `github-issues` Edge Function aggregates and transforms data before sending it to the client to reduce the number of requests the frontend must make.
Sources: [supabase/functions/github-issues/index.ts:25-188](), [CLAUDE.md:275-305]()

## Database & RLS Optimization

Database performance is maintained through strict schema rules and RLS patterns that avoid performance bottlenecks like recursive evaluations.

### Performance Guidelines

- **Security Definer Functions**: Instead of writing complex inline subqueries in RLS policies (which can cause recursive evaluation), the project uses security definer functions like `is_team_member()`.

- **Append-Only Migrations**: Database changes are strictly append-only, ensuring that existing indexes and performance optimizations are not accidentally degraded in production environments.
- **Column Indexing**: Key foreign keys (e.g., `user_id` references) include `ON DELETE CASCADE` and are target areas for optimization guides in `.agents/optimization.md`.

Sources: [CLAUDE.md:330-362](), [CLAUDE.md:154-165]()

## Summary

Performance and optimization in Colabs are achieved through a combination of strict architectural rules (standardized data fetching via TanStack Query), efficient server-side processing in Deno-based Edge Functions, and database best practices that avoid expensive RLS recursions. By offloading complex data transformations (like GitHub API aggregation) to Edge Functions and utilizing client-side memoization, the platform maintains high responsiveness even when dealing with real-time third-party integrations.