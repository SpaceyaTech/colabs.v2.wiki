## Frontend UI & State

### shadcn/ui & Tailwind Theming

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [CLAUDE.md](https://github.com/SpaceyaTech/colabs.v2/blob/main/CLAUDE.md)
- [src/index.css](https://github.com/SpaceyaTech/colabs.v2/blob/main/src/index.css)
- [tailwind.config.ts](https://github.com/SpaceyaTech/colabs.v2/blob/main/tailwind.config.ts)
- [components.json](https://github.com/SpaceyaTech/colabs.v2/blob/main/components.json)
- [package.json](https://github.com/SpaceyaTech/colabs.v2/blob/main/package.json)
- [README.md](https://github.com/SpaceyaTech/colabs.v2/blob/main/README.md)

</details>

# shadcn/ui & Tailwind Theming

Colabs utilizes a modern frontend styling architecture built on Tailwind CSS v4 and shadcn/ui primitives. The system is designed to provide a consistent, accessible, and highly performant user interface that supports automatic dark mode and semantic design tokens. By leveraging Radix UI primitives and utility-first CSS, the project ensures that UI components remain decoupled from business logic while maintaining a cohesive visual identity across the platform.

The theming engine is strictly governed by semantic tokens rather than raw hex codes, ensuring that brand adjustments can be made globally through CSS variable overrides. This architecture supports the project's goals of bridging GitHub-based workflows with a structured marketplace through a clean, developer-centric aesthetic.

Sources: [CLAUDE.md:209-222](), [README.md:92-105]()

## Architecture and Design Tokens

The styling system follows a "Tokens-First" approach. Developers are prohibited from using hardcoded color values in JSX, instead relying on semantic Tailwind classes that map to CSS variables defined in the global stylesheet.

### Semantic Token System

The project defines a set of core semantic tokens that automatically adapt to the user's color scheme preference (light or dark). These tokens are defined as CSS variables and consumed by Tailwind via the configuration file.

| Token Group | Purpose | Examples |
| :--- | :--- | :--- |
| **Base** | Backgrounds and primary text | `background`, `foreground`, `card`, `popover` |
| **Action** | Primary and destructive actions | `primary`, `destructive`, `accent` |
| **Support** | Borders and input elements | `border`, `input`, `ring` |
| **Status** | Feedback and state | `muted`, `muted-foreground` |

Sources: [CLAUDE.md:213-222](), [src/index.css:1-50]()

### Design Token Flow

The following diagram illustrates how raw theme variables flow from the CSS definition into the React components through Tailwind's utility layer.

```mermaid
graph TD
    subgraph Style_Definition [Style Definition Layer]
        A[src/index.css Variables] -->|Defines| B[CSS Variables --primary, --bg]
    end
    
    subgraph Utility_Layer [Tailwind Utility Layer]
        B -->|Mapped in| C[tailwind.config.ts]
        C -->|Generates| D[Utility Classes bg-primary, text-foreground]
    end
    
    subgraph Component_Layer [Component Layer]
        D -->|Applied to| E[shadcn/ui Primitives]
        E -->|Used in| F[Feature Pages]
    end
```

Sources: [CLAUDE.md:209-222](), [tailwind.config.ts:1-20]()

## shadcn/ui Integration

Colabs uses shadcn/ui for its component library. These components are managed as "primitives" located in `src/components/ui/`. A critical rule for the repository is that these files should never be edited manually; customization is handled exclusively through CSS variable overrides in `src/index.css` or the project's Tailwind configuration.

### Configuration (`components.json`)

The `components.json` file dictates how shadcn/ui is initialized and where components are placed. It specifies the use of CSS variables for theming and configures the aliases used throughout the TypeScript codebase.

- **Style**: Uses the "New York" shadcn style.
- **Base Color**: Configured to "slate".
- **CSS Variables**: Enabled for direct theme manipulation.

Sources: [components.json:1-25](), [CLAUDE.md:225-230]()

### Component Lifecycle

The relationship between shadcn/ui primitives and feature-specific components follows a strict hierarchy.

```mermaid
flowchart TD
    Registry[shadcn Registry] -- npx shadcn-ui add --> LocalUI[src/components/ui/]
    LocalUI -->|Imported by| Shared[src/components/shared/]
    LocalUI -->|Imported by| Feature[src/components/feature/]
    Shared -->|Assembled in| Pages[src/pages/]
    Feature -->|Assembled in| Pages
    
    style LocalUI fill:#f9f,stroke:#333,stroke-width:2px
```

Sources: [CLAUDE.md:225-233](), [README.md:154-162]()

## Tailwind CSS Configuration

The Tailwind configuration (`tailwind.config.ts`) acts as the bridge between the CSS variables and the utility classes. It extends the default theme to include the custom semantic tokens required by shadcn/ui.

### Key Config Elements

- **Content Paths**: Targets all React components and pages in the `src` directory.

- **Theme Extension**: Adds support for custom animations (e.g., `accordion-down`, `accordion-up`) and maps CSS variables to Tailwind color names.
- **Plugins**: Includes `tailwindcss-animate` for consistent UI transitions.

Sources: [tailwind.config.ts:1-50](), [package.json:106-115]()

### Dynamic Theming Logic

The project uses `next-themes` and a custom `ThemeProvider` to manage light/dark transitions. The `ThemeProvider` wraps the application, ensuring the correct CSS class (`.dark` or `.light`) is applied to the HTML element.

```mermaid
sequenceDiagram
    participant U as User/System
    participant TP as ThemeProvider
    participant DOM as document.documentElement
    participant CSS as src/index.css
    
    U->>TP: Toggle Theme (Dark)
    TP->>DOM: addClass('dark')
    DOM->>CSS: Match @media or .dark selector
    CSS-->>DOM: Apply --background: #0f0f0f
    DOM-->>U: Render Dark UI
```

Sources: [CLAUDE.md:218-220](), [package.json:84]()

## Best Practices and Constraints

To maintain the architectural integrity of the theming system, several "Mental Models" and "Code Rules" are enforced:

1. **Semantic vs. Raw**: Never use hex codes like `#ffffff`. Always use semantic tokens like `bg-background`.
2. **Automatic Dark Mode**: Dark mode is not a separate implementation; it is automatic if semantic tokens are used correctly.
3. **Primitive Protection**: Files in `src/components/ui/` are owned by the shadcn/ui CLI. Local changes to component styles must be done via `src/index.css` variables.
4. **No Inline Styles**: React `style={{}}` props are prohibited for color and layout management unless calculating dynamic values that cannot be represented by Tailwind.

Sources: [CLAUDE.md:212-222](), [CLAUDE.md:310-312]()

## Conclusion

The shadcn/ui and Tailwind implementation in Colabs provides a scalable foundation for a complex developer platform. By enforcing a strict separation between component structure (shadcn) and visual tokens (Tailwind/CSS Variables), the architecture ensures that the project remains maintainable and visually consistent as new features like the Gig Marketplace and Contributor Analytics are added.

### Form Handling & Zod Validation

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [CLAUDE.md](https://github.com/SpaceyaTech/colabs.v2/blob/main/CLAUDE.md)
- [src/components/CreateGigDialog.tsx](https://github.com/SpaceyaTech/colabs.v2/blob/main/src/components/CreateGigDialog.tsx)
- [src/pages/SignUp.tsx](https://github.com/SpaceyaTech/colabs.v2/blob/main/src/pages/SignUp.tsx)
- [src/pages/SignIn.tsx](https://github.com/SpaceyaTech/colabs.v2/blob/main/src/pages/SignIn.tsx)
- [src/pages/SubmitProposal.tsx](https://github.com/SpaceyaTech/colabs.v2/blob/main/src/pages/SubmitProposal.tsx)
- [src/components/CreateProjectDialog.tsx](https://github.com/SpaceyaTech/colabs.v2/blob/main/src/components/CreateProjectDialog.tsx)

</details>

# Form Handling & Zod Validation

Form handling in the Colabs project is standardized around a robust architecture combining **React Hook Form** for state management and **Zod** for schema-based validation. This ensures type safety from the UI layer down to the database interactions, providing a consistent user experience with real-time feedback and server-side alignment.

The system is designed to prevent uncontrolled inputs and ensure that all data submitted to Supabase Edge Functions or PostgreSQL tables meets strict structural requirements. This approach mitigates common errors and enforces security rules at the entry point of the application.

Sources: [CLAUDE.md:214-215](), [README.md:154]()

## Architecture Overview

The project employs two primary patterns for form management depending on the complexity of the requirement:

1. **Integrated React Hook Form + Zod**: Used for standard authentication and data entry pages (e.g., Sign Up, Sign In).
2. **Manual State + Zod `safeParse`**: Used in complex multi-step dialogs or dynamic forms where internal state transitions (like adding array items) require granular control.

### Core Technologies

| Technology | Role |
| :--- | :--- |
| **React Hook Form** | Manages form state, submission lifecycle, and input registration. |
| **Zod** | Defines the "source of truth" for data shapes and validation logic. |
| **@hookform/resolvers/zod** | Bridges React Hook Form with Zod schemas. |
| **shadcn/ui Form Components** | Provides accessible, styled primitives (`Form`, `FormControl`, `FormField`, `FormMessage`). |

Sources: [src/pages/SignUp.tsx:16-25](), [src/components/CreateGigDialog.tsx:23-57](), [CLAUDE.md:214-215]()

## Validation Workflow

The validation process typically follows a structured sequence from schema definition to error reporting.

```mermaid
flowchart TD
    A[Define Zod Schema] --> B[Initialize Form Hook]
    B --> C[User Input]
    C --> D{Validation Trigger}
    D -- On Change/Blur --> E[Zod Schema Check]
    D -- On Submit --> F[Final Validation]
    E -- Invalid --> G[Display FormMessage]
    F -- Valid --> H[Transform/Submit Data]
    F -- Invalid --> G
    H --> I[Supabase Client/Edge Function]
```

The diagram shows the lifecycle of form data from schema definition through user input and final submission.
Sources: [src/pages/SignUp.tsx:32-41](), [src/components/CreateGigDialog.tsx:135-155]()

## Implementation Patterns

### Schema Definition

Schemas are defined using Zod's chainable API. They include custom error messages and transformations (like `.trim()`).

```typescript
const gigSchema = z.object({
  title: z.string().trim().min(1, 'Title is required').max(200),
  budgetValue: z.union([
    z.literal(''),
    z.number().min(0, 'Budget value must be positive'),
  ]),
  technologies: z.array(z.string().max(50)).max(20, 'Maximum 20 technologies'),
});
```

Sources: [src/components/CreateGigDialog.tsx:23-57](), [src/pages/SignUp.tsx:23-26]()

### Manual Validation with `safeParse`

In components like `CreateGigDialog`, validation is triggered manually during the `handleSubmit` function using Zod's `safeParse`. This allows the developer to catch errors and map them to a local `errors` state object.

```mermaid
sequenceDiagram
    participant U as User
    participant C as Component State
    participant Z as Zod Schema
    participant S as Supabase

    U->>C: Click Submit
    C->>Z: safeParse(formData)
    alt Validation Fails
        Z-->>C: return error issues
        C->>U: Toast "Validation error" + Highlight Fields
    else Validation Succeeds
        Z-->>C: return valid data
        C->>S: supabase.from('table').insert(payload)
        S-->>C: Success Response
        C->>U: Toast "Gig posted!"
    end
```

This sequence illustrates the manual validation flow used in complex dialogs where `safeParse` determines the submission path.
Sources: [src/components/CreateGigDialog.tsx:135-165]()

### Form Components & Field Rendering

The project utilizes `shadcn/ui` form primitives to ensure consistent styling and accessibility. The `FormField` component acts as a controller that links specific schema keys to UI inputs.

- **FormControl**: Wraps the raw input (e.g., `Input`, `Textarea`).
- **FormMessage**: Automatically displays the error message associated with the field if validation fails.
- **FormLabel**: Provides accessible labels tied to the input ID.

Sources: [src/pages/SignUp.tsx:112-130](), [src/components/CreateGigDialog.tsx:206-220]()

## Specific Use Cases

### Authentication Forms

`SignUp` and `SignIn` use `react-hook-form` with the `zodResolver`. This provides automatic validation on blur or change events.

- **Email**: Validated via `z.string().email()`.
- **Password**: Enforces a minimum length (e.g., 6 characters).
- **State**: Tracks `isLoading` to disable buttons during the `signUp` or `signIn` async calls.

Sources: [src/pages/SignUp.tsx:23-28](), [src/pages/SignIn.tsx:21-24]()

### Complex Data Entry (Gigs & Projects)

The `CreateGigDialog` and `CreateProjectDialog` handle more complex data types, including arrays for technologies, requirements, and deliverables.

| Feature | Implementation Detail |
| :--- | :--- |
| **Array Validation** | `z.array(z.string())` used for tech stacks and requirements. |
| **Dynamic Fields** | Uses local state arrays (e.g., `requirements.map(...)`) with manual index updates. |
| **Conditional Logic** | `isPaid` toggle determines if budget/currency fields are required in the payload. |
| **File Handling** | Manual validation of file size (e.g., max 2MB) and MIME types before uploading to Supabase Storage. |

Sources: [src/components/CreateGigDialog.tsx:43-57](), [src/components/CreateProjectDialog.tsx:126-145](), [src/pages/SubmitProposal.tsx:115-145]()

### Proposal Submissions

The `SubmitProposal` page implements a "Fixed Price" vs "Hourly Rate" toggle. The validation logic (`isValid` memo) changes based on the selected `paymentType`, requiring either an `hourlyRate` or at least one milestone title.
Sources: [src/pages/SubmitProposal.tsx:94-100]()

## Conclusion

The combination of React Hook Form and Zod provides the Colabs project with a predictable and type-safe environment for data entry. By centralizing validation logic in Zod schemas, the application ensures that invalid data is caught early in the UI, reducing unnecessary server load and providing immediate, helpful feedback to users.

### Routing, Layouts & Guards

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [CLAUDE.md](https://github.com/SpaceyaTech/colabs.v2/blob/main/CLAUDE.md)
- [src/pages/Project.tsx](https://github.com/SpaceyaTech/colabs.v2/blob/main/src/pages/Project.tsx)
- [src/pages/OrganizationDashboard.tsx](https://github.com/SpaceyaTech/colabs.v2/blob/main/src/pages/OrganizationDashboard.tsx)
- [src/pages/SubmitProposal.tsx](https://github.com/SpaceyaTech/colabs.v2/blob/main/src/pages/SubmitProposal.tsx)
- [src/pages/MyProposals.tsx](https://github.com/SpaceyaTech/colabs.v2/blob/main/src/pages/MyProposals.tsx)
- [src/pages/Organizations.tsx](https://github.com/SpaceyaTech/colabs.v2/blob/main/src/pages/Organizations.tsx)
- [src/pages/AllIssues.tsx](https://github.com/SpaceyaTech/colabs.v2/blob/main/src/pages/AllIssues.tsx)

</details>

# Routing, Layouts & Guards

The Colabs platform utilizes a structured approach to navigation and access control, leveraging React Router DOM v6 for routing, high-level layout components for consistent UI, and Auth Guards for securing protected resources. The system is designed as a Single Page Application (SPA) where route-level components (pages) manage data lifecycles while presentational components handle rendering.

Sources: [CLAUDE.md:12-15](), [CLAUDE.md:246-249](), [README.md:162-164]()

## Routing Architecture

Routing is managed through `react-router-dom`, with route definitions primarily located in `src/App.tsx`. The application follows a "One file per route" pattern for components located in the `src/pages/` directory.

### Route Structure and Parameters

Routes often utilize dynamic parameters (e.g., `:id` or `:slug`) to fetch specific data from Supabase. Page components use the `useParams` hook to extract these identifiers for API calls.

| Route Pattern | Component | Description |
| :--- | :--- | :--- |
| `/projects/:id` | `ProjectPage` | Displays detailed project information and GitHub stats. |
| `/projects/:id/propose` | `SubmitProposal` | Form for submitting a project proposal (Protected). |
| `/organizations/:slug` | `OrganizationDashboard` | Admin view for organization management (Protected). |
| `/issues` | `AllIssues` | Explorer for GitHub issues across projects. |
| `/proposals` | `MyProposals` | User dashboard for tracked submissions. |

Sources: [CLAUDE.md:24-27](), [src/pages/Project.tsx:84-86](), [src/pages/OrganizationDashboard.tsx:49-51](), [src/pages/SubmitProposal.tsx:38-40]()

### Navigation Flow

The application uses standard navigation patterns including breadcrumbs, back buttons via `useNavigate(-1)`, and internal links via the `Link` or `NavLink` components.

```mermaid
flowchart TD
    Landing[Landing Page] --> Explore[Explore Issues/Projects]
    Explore --> Detail[Project Detail Page]
    Detail --> Propose[Submit Proposal Form]
    Propose -.-> |Requires Auth| Auth[Auth Guard / Sign In]
    Auth --> Propose
    Detail --> Github[External GitHub Link]
```

Sources: [src/pages/Project.tsx:143-149](), [src/pages/Organizations.tsx:75-84](), [src/pages/SubmitProposal.tsx:39-41]()

## Layout Management

Layouts provide a consistent shell for the application, handling global elements like headers, footers, and sidebars.

### Common Layout Components

The project employs several layout wrappers to standardize page structure:

- **AppLayout:** The standard wrapper for internal application pages, providing the main navigation context.
- **TopNavLayout:** A specialized layout used for focused tasks like submitting proposals, typically featuring a simplified navigation bar.
- **Header/Footer:** Used primarily on public-facing landing and marketing pages.

Sources: [src/pages/Project.tsx:28-29](), [src/pages/SubmitProposal.tsx:8-9](), [src/pages/Organizations.tsx:17-18]()

### Component Hierarchy

Presentational components are organized to receive data via props rather than fetching it themselves, ensuring that page-level components or container layouts own the data lifecycle.

```mermaid
graph TD
    App[App.tsx Router] --> Layout[AppLayout / TopNavLayout]
    Layout --> Page[Page Component e.g., Project.tsx]
    Page --> UI[UI Primitives / Dialogs]
    Page --> Hooks[TanStack Query Hooks]
```

Sources: [CLAUDE.md:214-216](), [src/pages/Project.tsx:135-140]()

## Access Guards & Security

Security is enforced through a combination of frontend `AuthGuard` components and backend Row Level Security (RLS) policies.

### Frontend AuthGuard

The `AuthGuard` component is a wrapper used in the routing layer to protect sensitive routes. It checks for a valid session via the `useAuth` hook and redirects unauthenticated users.

- **Usage:** Components like `OrganizationDashboard`, `SubmitProposal`, and `MyProposals` are wrapped in `<AuthGuard>` to ensure only logged-in users can access them.
- **Redirect Logic:** If no session is found, the guard typically triggers a redirect to the sign-in page.

Sources: [src/pages/OrganizationDashboard.tsx:117-123](), [src/pages/SubmitProposal.tsx:232-234](), [src/pages/MyProposals.tsx:47-49]()

### Row Level Security (RLS)

While Routing handles UI access, RLS acts as the final security enforcement layer. Even if a user bypasses a frontend guard, the database will not return rows unless an RLS policy evaluates to true.

| Pattern | SQL Example | Application |
| :--- | :--- | :--- |
| **Owner-only** | `auth.uid() = user_id` | Accessing private proposals or settings. |
| **Public read** | `visibility = 'public'` | Browsing the project explorer. |
| **Membership** | `is_team_member(auth.uid(), id)` | Viewing organization dashboards. |

Sources: [CLAUDE.md:188-193](), [CLAUDE.md:377-385]()

### Auth vs Integration Flow

The system distinguishes between signing in (Auth) and connecting external accounts (Integration).

```mermaid
sequenceDiagram
    participant User
    participant Router
    participant AuthGuard
    participant Supabase
    User->>Router: Navigate to /proposals
    Router->>AuthGuard: Check Session
    AuthGuard->>Supabase: useAuth() session?
    alt No Session
        Supabase-->>AuthGuard: null
        AuthGuard-->>User: Redirect to /sign-in
    else Has Session
        Supabase-->>AuthGuard: active session
        AuthGuard-->>Router: Allow access
        Router-->>User: Render MyProposals.tsx
    end
```

Sources: [CLAUDE.md:200-210](), [src/pages/MyProposals.tsx:19-21]()

## Summary

The Routing, Layouts, and Guards system in Colabs ensures a decoupled architecture where navigation logic (React Router), structural consistency (Layouts), and security (AuthGuards/RLS) work in tandem. This structure supports a scalable developer platform by strictly separating public marketing pages from protected contributor dashboards.
