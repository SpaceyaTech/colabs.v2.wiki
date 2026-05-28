# SpaceyaTech/colabs.v2 Wiki

Version: 2

## Overview & Onboarding

### Introduction to Colabs

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/SpaceyaTech/colabs.v2/blob/main/README.md)
- [CLAUDE.md](https://github.com/SpaceyaTech/colabs.v2/blob/main/CLAUDE.md)
- [index.html](https://github.com/SpaceyaTech/colabs.v2/blob/main/index.html)
- [src/pages/Project.tsx](https://github.com/SpaceyaTech/colabs.v2/blob/main/src/pages/Project.tsx)
- [src/pages/SubmitProposal.tsx](https://github.com/SpaceyaTech/colabs.v2/blob/main/src/pages/SubmitProposal.tsx)
- [src/components/OrganizationsSection.tsx](https://github.com/SpaceyaTech/colabs.v2/blob/main/src/components/OrganizationsSection.tsx)
- [supabase/functions/github-issues/index.ts](https://github.com/SpaceyaTech/colabs.v2/blob/main/supabase/functions/github-issues/index.ts)

</details>

# Introduction to Colabs

Colabs is an open-source platform designed to unify fragmented developer workflows by connecting them with open-source projects, freelance gigs, and collaborative teams. It acts as a bridge between GitHub-based contributions and a structured freelance marketplace, allowing developers to build a verifiable contribution profile based on real-world activity.

Sources: [README.md:46-51](), [index.html:10-14]()

The system is built as a Single Page Application (SPA) using React 18, TypeScript, and Vite, with a backend powered entirely by Supabase. It leverages PostgreSQL, Supabase Auth, Edge Functions (Deno runtime), and Storage to handle data and business logic without a custom backend server.

Sources: [CLAUDE.md:15-18](), [README.md:105-115]()

## Platform Architecture

Colabs follows a modern serverless architecture where the frontend communicates directly with Supabase services. The following diagram illustrates the high-level data flow and component relationships:

```mermaid
flowchart TD
    User[User Browser] --> Frontend[React SPA / Vite]
    Frontend --> Auth[Supabase Auth]
    Frontend --> DB[(PostgreSQL)]
    Frontend --> EdgeFn[Supabase Edge Functions]
    Frontend --> Storage[Supabase Storage]
    EdgeFn --> GitHubAPI[GitHub API]
    DB -.-> RLS{Row Level Security}
    RLS --> DB
```

*Note: This diagram shows the relationship between the React frontend and the Supabase backend services, including the integration with the GitHub API.*
Sources: [CLAUDE.md:15-18](), [CLAUDE.md:128-132]()

### Core Components

The project is organized into specific directories based on functionality:

| Component | Location | Description |
| :--- | :--- | :--- |
| **Frontend UI** | `src/components/` | React components, including shadcn/ui primitives. |
| **Route Pages** | `src/pages/` | Route-level components for specific views (e.g., Project, Proposals). |
| **Data Fetching** | `src/hooks/` | TanStack Query hooks for server-state management. |
| **Edge Functions** | `supabase/functions/` | Deno-based serverless functions for logic like GitHub integration. |
| **Database** | `supabase/migrations/` | SQL migration files for PostgreSQL schema and RLS policies. |

Sources: [CLAUDE.md:22-40]()

## Key Feature Modules

### GitHub Integration & Issue Claiming

Colabs enables users to sync repositories and claim open GitHub issues. Claimed issues are managed through a Kanban-style workflow (todo, in-progress, in-review, done).

Sources: [README.md:65-68](), [supabase/functions/github-issues/index.ts:160-170]()

```mermaid
sequenceDiagram
    participant U as User
    participant EF as Edge Function
    participant G as GitHub API
    participant DB as Supabase DB
    U->>EF: Request GitHub Issues
    EF->>DB: Fetch Integration Token
    DB-->>EF: Access Token
    EF->>G: GET /repos/{owner}/{repo}/issues
    G-->>EF: JSON Issue Data
    EF->>EF: Filter & Transform Data
    EF-->>U: Unified Issue List
```

*Note: The flow of retrieving and transforming GitHub issues via Supabase Edge Functions.*
Sources: [supabase/functions/github-issues/index.ts:40-100]()

### Gig Marketplace & Proposals

Project owners can post paid freelance gigs featuring milestone-based budgets. Developers submit structured proposals including cover letters, portfolio URLs, and resume uploads.

Sources: [README.md:69-74](), [src/pages/SubmitProposal.tsx:140-180]()

**Proposal Submission Data Model:**

| Field | Type | Description |
| :--- | :--- | :--- |
| `user_id` | UUID | Reference to the submitting user. |
| `project_id` | String | Reference to the associated gig. |
| `payment_type` | String | Either 'fixed' or 'hourly'. |
| `total_amount` | Numeric | Total budget for the proposal. |
| `resume_path` | String | Path to uploaded resume in Supabase Storage. |
| `cover_letter` | Text | Detailed approach to the gig. |

Sources: [src/pages/SubmitProposal.tsx:142-152]()

### Organizations & Teams

Colabs supports multi-tier organization management with roles such as `owner`, `admin`, and `member`. It provides team-level analytics and workflow automation through integrations with tools like Slack, Figma, and GitHub.

Sources: [README.md:75-77](), [src/components/OrganizationsSection.tsx:50-80](), [src/pages/Organizations.tsx:28-45]()

## Security & Row Level Security (RLS)

Security is enforced at the database level using PostgreSQL Row Level Security (RLS). Every query is evaluated against `auth.uid()` to ensure users can only access data they are authorized to see.

Sources: [CLAUDE.md:128-132]()

**Canonical RLS Patterns:**

- **Owner-only:** `USING (auth.uid() = user_id)`
- **Public read, owner write:** `USING (visibility = 'public')` for SELECT, `USING (auth.uid() = creator_id)` for ALL.
- **Membership-based:** `USING (is_team_member(auth.uid(), team_id))`

Sources: [CLAUDE.md:275-290]()

## Conclusion

Colabs serves as a comprehensive ecosystem for developers to manage their professional growth. By integrating GitHub activity with a marketplace for paid opportunities and team management tools, it provides a data-driven environment for open-source collaboration and freelance work. The system's reliance on Supabase and RLS ensures a secure, scalable, and performant developer experience.

Sources: [README.md:46-55](), [index.html:105-115]()

### Local Environment Setup

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [CLAUDE.md](https://github.com/SpaceyaTech/colabs.v2/blob/main/CLAUDE.md)
- [README.md](https://github.com/SpaceyaTech/colabs.v2/blob/main/README.md)
- [scripts/sync-agents.js](https://github.com/SpaceyaTech/colabs.v2/blob/main/scripts/sync-agents.js)
- [supabase/functions/github-issues/index.ts](https://github.com/SpaceyaTech/colabs.v2/blob/main/supabase/functions/github-issues/index.ts)
- [src/pages/SubmitProposal.tsx](https://github.com/SpaceyaTech/colabs.v2/blob/main/src/pages/SubmitProposal.tsx)

</details>

# Local Environment Setup

The Colabs platform is a React 18 and TypeScript Single Page Application (SPA) powered by Vite 5. The backend infrastructure is entirely managed via Supabase, utilizing PostgreSQL for the database, Supabase Auth for identity management, and Edge Functions for server-side logic running on the Deno runtime.

Setting up the local environment requires configuring both the frontend development server and the local Supabase stack to ensure full functionality, particularly for features involving GitHub OAuth integrations and database Row Level Security (RLS).

Sources: [CLAUDE.md:14-18](), [README.md:143-150]()

## Prerequisites and Installation

The project uses `npm` as the primary package manager. Initial setup involves cloning the repository and installing dependencies to prepare the Vite development environment.

```bash
# 1. Clone the repository
git clone git@github.com:SpaceyaTech/colabs.v2.git
cd colabs.v2

# 2. Install dependencies
npm install
```

Sources: [README.md:175-181]()

## Development Commands

The following table outlines the essential commands for running the local development environment and maintaining code quality.

| Command | Description |
| :--- | :--- |
| `npm run dev` | Starts the Vite development server at `localhost:5173` |
| `npm run build` | Executes the production build (must pass before PRs) |
| `npm run lint` | Runs ESLint to check for code quality issues |
| `npm run type-check` | Runs `tsc --noEmit` for TypeScript validation |
| `npm run sync-agents` | Synchronizes AI agent adapter files from `.agents/AGENTS.md` |

Sources: [CLAUDE.md:105-112](), [scripts/sync-agents.js:10-15]()

## Supabase Local Setup

Colabs relies on a local Supabase stack for development. This includes the database, auth services, and Deno-based Edge Functions.

### Local Stack Management

The Supabase CLI is used to manage the local lifecycle of the backend services.

```bash
npx supabase start          # Start local Supabase stack
npx supabase db reset       # Drop and re-apply all migrations (local only)
npx supabase db push        # Apply pending migrations
```

Sources: [CLAUDE.md:117-120]()

### Edge Function Development

Edge Functions run on Deno and require specific commands for local serving and secret management. Note that secrets should never be stored in `.env` files for Edge Functions.

```bash
npx supabase functions serve <name>   # Serve a specific edge function locally
npx supabase secrets set KEY=value    # Set secrets for the function environment
```

Sources: [CLAUDE.md:121-124]()

### Data Flow Architecture

The following diagram illustrates how the local frontend interacts with the Supabase stack and external APIs:

```mermaid
flowchart TD
    Client[Vite Dev Server :5173] --> Auth[Supabase Auth]
    Client --> DB[PostgreSQL via RLS]
    Client --> EF[Supabase Edge Functions]
    EF --> GitHubAPI[GitHub REST API]
    EF --> DB_Write[PostgreSQL via Service Role]
    
    subgraph Local_Supabase_Stack
        Auth
        DB
        EF
    end
```

Sources: [CLAUDE.md:14-18](), [supabase/functions/github-issues/index.ts:35-45]()

## Configuration and Security

### Environment Variables

While standard frontend variables are prefixed with `VITE_`, sensitive secrets (like `GITHUB_CLIENT_SECRET` or `STRIPE_SECRET_KEY`) must never use this prefix to avoid being bundled into the client code. Secrets are instead injected into the Supabase environment via the CLI.

Sources: [CLAUDE.md:377-385]()

### Database Migrations and Types

After applying migrations locally, TypeScript types must be regenerated to maintain sync between the database schema and the frontend.

```bash
npx supabase gen types typescript --project-id your-project-ref > src/integrations/supabase/types.ts
```

Sources: [CLAUDE.md:129-132]()

### Storage Buckets

The application expects specific storage buckets to be configured for file uploads, such as resumes and project logos.

| Bucket Name | Usage | Allowed Types |
| :--- | :--- | :--- |
| `resumes` | Contributor applications | PDF, DOC, DOCX |
| `project-logos` | Project branding | JPEG, PNG, WebP, GIF |

Sources: [src/pages/SubmitProposal.tsx:142-155](), [src/components/CreateProjectDialog.tsx:162-175]()

## Summary

The local setup for Colabs facilitates a full-stack development experience by combining a React/Vite frontend with a localized Supabase environment. Developers must ensure the local Supabase stack is running and migrations are applied to leverage Row Level Security and Edge Functions, which are critical for the platform's GitHub integration and proposal systems.

### Configuration & Secrets

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [CLAUDE.md](https://github.com/SpaceyaTech/colabs.v2/blob/main/CLAUDE.md)
- [scripts/sync-agents.js](https://github.com/SpaceyaTech/colabs.v2/blob/main/scripts/sync-agents.js)
- [package.json](https://github.com/SpaceyaTech/colabs.v2/blob/main/package.json)
- [supabase/functions/github-issues/index.ts](https://github.com/SpaceyaTech/colabs.v2/blob/main/supabase/functions/github-issues/index.ts)
- [src/pages/SubmitProposal.tsx](https://github.com/SpaceyaTech/colabs.v2/blob/main/src/pages/SubmitProposal.tsx)
- [README.md](https://github.com/SpaceyaTech/colabs.v2/blob/main/README.md)

</details>

# Configuration & Secrets

Configuration and secrets management in Colabs follows a strict separation between client-side environment variables and server-side secrets. The project utilizes Supabase Edge Functions as the primary execution environment for logic requiring sensitive credentials, ensuring that critical keys like the `SUPABASE_SERVICE_ROLE_KEY` or `GITHUB_CLIENT_SECRET` are never exposed to the frontend browser environment.

The architecture relies on the Supabase CLI for secret rotation and deployment, while client-side configuration is managed via Vite environment variables. Strict naming conventions, such as the `VITE_` prefix for client-accessible variables, are enforced to prevent accidental leakage of private credentials into the production bundle.

## Environment Variable Management

Colabs distinguishes between public configuration (Vite environment variables) and sensitive secrets. Variables prefixed with `VITE_` are automatically bundled into the client-side code, whereas all other variables remain server-side only.

### Client-Side vs. Server-Side Variables

| Variable Category | Scope | Prefix Required | Usage Example |
| :--- | :--- | :--- | :--- |
| **Public Config** | Client & Server | `VITE_` | `VITE_SUPABASE_URL` |
| **Secrets** | Edge Functions Only | None | `STRIPE_SECRET_KEY` |

Sources: [CLAUDE.md:389-405](), [README.md:144-149]()

### Secret Storage Strategy

Secrets must never be stored in `.env` files meant for the client. Instead, they are set directly in the Supabase environment using the CLI.

```bash
# Setting a secret for Edge Functions
npx supabase secrets set GITHUB_CLIENT_SECRET=your_secret_value

# Listing existing secret names (values remain hidden)
npx supabase secrets list
```

Sources: [CLAUDE.md:129-132]()

## Database & Integration Secrets

A critical security pattern in Colabs is the isolation of the `access_token` for third-party integrations. Sensitive tokens (like GitHub OAuth tokens) are stored in a specific table with Row Level Security (RLS) enabled but **no policies** defined. This ensures that only the Supabase Service Role—available only within Edge Functions—can read these values.

### GitHub Integration Security Flow

The following diagram illustrates how the system retrieves a GitHub access token securely to fetch issues without exposing the token to the user's browser.

```mermaid
sequenceDiagram
    participant UI as "Client UI"
    participant EF as "Edge Function (github-issues)"
    participant DB as "Supabase Database"
    participant GH as "GitHub API"

    UI->>EF: Invoke Function (with User JWT)
    EF->>DB: Verify JWT & Fetch Integration Metadata
    DB-->>EF: Integration ID (github_integrations table)
    EF->>DB: Query access_token (github_integration_secrets table)
    Note over EF,DB: Bypasses RLS via SERVICE_ROLE_KEY
    DB-->>EF: Plaintext Access Token
    EF->>GH: GET /repos/{owner}/{repo}/issues (Bearer Token)
    GH-->>EF: JSON Issue Data
    EF-->>UI: Sanitized Issue List (No Token)
```

The `github_integration_secrets` table acts as a protected vault for the `access_token` column, which is explicitly documented as unreachable by the client.
Sources: [CLAUDE.md:407-415](), [supabase/functions/github-issues/index.ts:70-85]()

## AI Agent & Adapter Configuration

The project implements a "Single Source of Truth" system for AI agent instructions (Claude, Cursor, Copilot) using a synchronization script. This ensures consistent rules and security protocols across different IDE assistants.

### Synchronization Logic

The `scripts/sync-agents.js` utility parses `.agents/AGENTS.md` and distributes relevant configuration sections to various adapter files based on predefined scopes.

```mermaid
flowchart TD
    Source[".agents/AGENTS.md"] --> Script["scripts/sync-agents.js"]
    Script --> C1["CLAUDE.md (Full)"]
    Script --> C2[".cursor/rules/database.mdc (DB/Security)"]
    Script --> C3[".github/copilot-instructions.md (General)"]
    Script --> C4[".windsurfrules (Code/Security)"]
```

Sources: [scripts/sync-agents.js:46-59](), [package.json:20]()

## Security Implementation in Edge Functions

Edge Functions (Deno runtime) use `Deno.env.get()` to access secrets. Standard security headers (CORS) are mandatory for all function responses to prevent unauthorized cross-origin access.

### Mandatory Secret Access Pattern

Inside a Supabase Edge Function, the `SUPABASE_SERVICE_ROLE_KEY` is used to initialize a Supabase client that can bypass RLS for administrative tasks like reading integration secrets.

```typescript
// Initializing the administrative client in Deno
const supabase = createClient(
  Deno.env.get('SUPABASE_URL')!,
  Deno.env.get('SUPABASE_SERVICE_ROLE_KEY')!
);
```

Sources: [CLAUDE.md:315-325](), [supabase/functions/github-issues/index.ts:43-45]()

### Function Configuration Table

| Configuration Element | Purpose | Implementation Detail |
| :--- | :--- | :--- |
| `corsHeaders` | Cross-Origin Security | `Access-Control-Allow-Origin: *` |
| `verify_jwt` | Authentication | Set to `false` only for Webhooks (Stripe/GitHub) |
| `Authorization` | Identity Verification | Required for user-scoped data fetching |

Sources: [CLAUDE.md:306-313](), [CLAUDE.md:342-345](), [supabase/functions/github-issues/index.ts:4-7]()

## Summary

The configuration and secrets architecture of Colabs is designed around the principle of **least privilege**. Client-side code only receives public metadata and URLs, while all sensitive operations—including third-party API communication using private tokens—are delegated to Supabase Edge Functions. By utilizing the `SUPABASE_SERVICE_ROLE_KEY` exclusively in server-side Deno environments and isolating sensitive tokens in tables without RLS policies, the system maintains a robust security posture against token leakage.

### File Tree & Repository Layout

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [CLAUDE.md](https://github.com/SpaceyaTech/colabs.v2/blob/main/CLAUDE.md)
- [README.md](https://github.com/SpaceyaTech/colabs.v2/blob/main/README.md)
- [scripts/sync-agents.js](https://github.com/SpaceyaTech/colabs.v2/blob/main/scripts/sync-agents.js)
- [src/pages/Project.tsx](https://github.com/SpaceyaTech/colabs.v2/blob/main/src/pages/Project.tsx)
- [supabase/functions/github-issues/index.ts](https://github.com/SpaceyaTech/colabs.v2/blob/main/supabase/functions/github-issues/index.ts)

</details>

# File Tree & Repository Layout

Colabs follows a structured repository layout designed to support a React-based Single Page Application (SPA) powered by a Supabase backend. The architecture is characterized by a "no custom backend" approach, where all server-side logic is offloaded to Supabase Edge Functions using the Deno runtime, and data persistence is managed via PostgreSQL with Row Level Security (RLS) as the primary security layer.

The repository is organized to separate frontend components, database migrations, edge functions, and specialized AI agent configurations. This organization ensures that the frontend remains focused on presentation and state management through TanStack Query, while the backend logic is modularized within the `supabase/` directory.

Sources: [CLAUDE.md:14-18](), [README.md:120-135]()

## Core Directory Structure

The repository is divided into several high-level directories, each serving a distinct purpose in the development lifecycle.

| Directory | Purpose |
|-----------|---------|
| `src/` | Contains the React application source code, including components, hooks, and pages. |
| `supabase/` | Contains backend-related code: SQL migrations and Deno-based Edge Functions. |
| `docs/` | Centralized project documentation, including architecture and database schemas. |
| `.agents/` | Specialist AI agent instructions and configuration files. |
| `.github/` | CI/CD workflows, CODEOWNERS, and Copilot workspace instructions. |

Sources: [CLAUDE.md:23-53]()

### Frontend Layout (`src/`)

The `src/` directory follows a modular approach based on feature sets and common utilities.

- **`components/`**: Divided into `ui/` (shadcn/ui primitives that should not be edited manually) and feature-specific folders (e.g., `dashboard/`).
- **`hooks/`**: All data fetching logic is encapsulated here using TanStack Query.
- **`pages/`**: Route-level components where each file typically represents a single route.
- **`integrations/supabase/`**: Contains the `client.ts` singleton and the auto-generated `types.ts`.
- **`lib/`**: Pure utility functions, Zod validators, and formatters.

Sources: [CLAUDE.md:24-34](), [CLAUDE.md:162-171]()

### Backend Layout (`supabase/`)

The backend logic is strictly contained within the `supabase/` directory, adhering to the Supabase local development workflow.

- **`functions/`**: Contains Edge Functions. Each function is a Deno-based service (e.g., `github-issues/index.ts`).
- **`migrations/`**: SQL files used for schema definitions and RLS policies. These files are append-only.

Sources: [CLAUDE.md:36-39](), [supabase/functions/github-issues/index.ts:1-10]()

## AI Agent & Configuration Mapping

A unique aspect of the Colabs repository is its "Single Source of Truth" system for AI agent instructions. The file `.agents/AGENTS.md` serves as the primary source, which is then synchronized to various IDE-specific adapter files.

```mermaid
graph TD
    Source[".agents/AGENTS.md"] -->|sync-agents.js| Claude["CLAUDE.md (Claude Code)"]
    Source -->|sync-agents.js| Copilot[".github/copilot-instructions.md"]
    Source -->|sync-agents.js| Cursor[".cursor/rules/*.mdc"]
    Source -->|sync-agents.js| Windsurf[".windsurfrules"]
    
    subgraph Specialists
        Frontend[".agents/frontend.md"]
        Backend[".agents/backend.md"]
        Optimization[".agents/optimization.md"]
    end
```

*The diagram shows how the sync script propagates general rules to IDE adapters while keeping specialist knowledge in separate hand-authored files.*

Sources: [scripts/sync-agents.js:14-25](), [CLAUDE.md:57-70](), [CLAUDE.md:278-295]()

## Detailed Path Mapping

The following table provides specific file paths for critical system components and their responsibilities.

| Component | File Path | Responsibility |
|-----------|-----------|----------------|
| **Supabase Client** | `src/integrations/supabase/client.ts` | The only place to import the Supabase singleton. |
| **Database Types** | `src/integrations/supabase/types.ts` | Auto-generated TypeScript definitions from the DB schema. |
| **Auth Hook** | `src/hooks/useAuth.tsx` | Manages user session and authentication state. |
| **Edge Function Logic** | `supabase/functions/github-issues/index.ts` | Server-side logic for fetching GitHub data using service role keys. |
| **Global Styles** | `src/index.css` | Design tokens and Tailwind CSS overrides. |
| **Route Definitions** | `src/App.tsx` | Centralized React Router configuration. |

Sources: [CLAUDE.md:28-30](), [CLAUDE.md:267-276](), [supabase/functions/github-issues/index.ts:31-50]()

## Data Flow Architecture

Data flow in the repository follows a strict pattern: Pages own the lifecycle, hooks manage the state, and Edge Functions handle sensitive external integrations.

```mermaid
flowchart TD
    Page["src/pages/Project.tsx"] --> Hook["src/hooks/useGitHubIssues.tsx"]
    Hook --> Client["src/integrations/supabase/client.ts"]
    Client --> EdgeFn["supabase/functions/github-issues/"]
    EdgeFn --> GitHubAPI["GitHub API"]
    
    subgraph Security_Boundary
        EdgeFn
        DB[(PostgreSQL)]
    end
    
    EdgeFn -.->|Service Role| DB
```

*This flow illustrates the separation between the client-side UI and the protected server-side environment where secrets (like GitHub tokens) are handled.*

Sources: [CLAUDE.md:126-130](), [src/pages/Project.tsx:135-150](), [supabase/functions/github-issues/index.ts:70-90]()

## Repository Guidelines

- **Migrations**: Never edit an existing migration file in `supabase/migrations/`; always create a new append-only file using `npx supabase migration new`.
- **Types**: Always regenerate `src/integrations/supabase/types.ts` after database schema changes using the Supabase CLI.
- **Secrets**: Environment variables prefixed with `VITE_` are public. Secrets like `SUPABASE_SERVICE_ROLE_KEY` or `GITHUB_CLIENT_SECRET` must only be used in Edge Functions and set via `npx supabase secrets set`.

Sources: [CLAUDE.md:94-100](), [CLAUDE.md:224-235](), [CLAUDE.md:255-265]()

## Conclusion

The Colabs repository layout is optimized for a serverless frontend architecture. By centralizing core rules in `.agents/AGENTS.md` and enforcing strict directory responsibilities (e.g., shadcn/ui primitives in `src/components/ui/`), the project maintains scalability and security. The clear separation between public frontend code and private edge function logic ensures that sensitive operations remain protected while providing a seamless developer experience through auto-generated types and shared 