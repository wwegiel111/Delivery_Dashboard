## Technical Description

### 1. System Overview

The system plans inbound deliveries for a warehouse. It takes carrier waybills (CSV/XLSX) and produces a daily receiving schedule: when each truck should arrive, which unloading dock it uses and which unloading crew handles it. The schedule respects dock capacity, crew availability (including shift changes and breaks), a shared pallet buffer and the putaway throughput of forklift operators. The output is a PDF report and ready-to-send e-mail messages, one per carrier.

The solution is a **monorepo** built on **npm workspaces**, with one Python microservice:

| Module | Technology | Responsibility |
|---|---|---|
| `apps/web` | Next.js 15, React 19, TypeScript, Tailwind CSS, shadcn/ui | User interface, delivery management, file import, schedule view, PDF and e-mail generation |
| `packages/contracts` | TypeScript, Zod 4 | Shared JSON contract between the web app and the solver; time zone and time slot utilities |
| `packages/db` | Prisma 6, PostgreSQL 16 | Data model, migrations, seed data, database client |
| `services/solver` | Python 3.12, FastAPI, Google OR-Tools (CP-SAT) | Optimisation engine that computes the schedule |

### 2. Architecture

The system has three tiers and two services:

```
Browser ──► Next.js (React Server Components, Server Actions, Route Handlers)
               │                         │
               │ Prisma ORM              │ HTTP/JSON (POST /solve)
               ▼                         ▼
         PostgreSQL 16            FastAPI + OR-Tools CP-SAT
```

- **The web application** handles the user interface and the business workflow. It reads deliveries and parameters from the database, builds a solver request and sends it to the solver. It then stores the result as a new schedule version.
- **The solver** is a stateless microservice. It receives a complete problem instance and returns a complete solution, with no access to the database. This keeps the optimisation logic isolated, easy to test and independently deployable.
- **The two services communicate** through an explicitly versioned JSON contract (Section 5).

### 3. Frontend and Web Application (`apps/web`)

- **Next.js 15 (App Router)**: the full-stack React framework. The project uses:
  - **React Server Components**, so pages such as deliveries, schedule and settings load their data on the server directly through Prisma;
  - **Server Actions** (`"use server"`) for form mutations such as creating and editing deliveries or changing parameters, with `revalidatePath` for cache invalidation;
  - **Route Handlers** for the REST-style endpoints: `POST /api/schedule/solve`, `GET/DELETE /api/schedule/[runId]`, `GET /api/schedule/[runId]/report` (PDF) and `POST /api/import/deliveries`. These run on the Node.js runtime with `dynamic = "force-dynamic"`, and the solve route has an extended `maxDuration`.
  - **Route groups** (`(dashboard)`) for a shared layout.
- **React 19**: client components are used only where interaction is needed (timeline, buffer chart, import panel, e-mail cards, solve buttons).
- **TypeScript 5.9** in strict mode across all packages.
- **Tailwind CSS 3.4** with PostCSS, Autoprefixer and `tailwindcss-animate` for utility-first styling.
- **shadcn/ui** ("new-york" style, zinc base colour, CSS variables): accessible UI components (Button, Card, Table, Tabs, Badge, Input, Label) copied into the codebase. They are built on **Radix UI** primitives (`@radix-ui/react-tabs`, `@radix-ui/react-slot`) and use **class-variance-authority**, **clsx** and **tailwind-merge** for variant-based class composition.
- **Lucide React** provides the icons.
- **Custom SVG visualisations**: the buffer-occupancy chart and the dock/crew timeline are written as responsive React SVG components, with no charting library.

### 4. Data Import and Document Generation

- **PapaParse 5**: CSV parsing with automatic delimiter detection, which handles both comma and semicolon files (Polish Excel exports CSV with semicolons). The UTF-8 BOM is stripped before parsing.
- **read-excel-file 9**: XLSX parsing on the server. It is loaded with a dynamic import so that it is only bundled where it is needed.
- **Header normalisation**: column names are converted to `snake_case`, diacritics are removed with Unicode NFD normalisation, and common synonyms are recognised (e.g. "Numer listu", "CMR", "Przewoźnik"). Rows that share a waybill number are merged and their pallets are summed.
- **PDFKit 0.20**: generates the A4 landscape PDF schedule on the server. It is declared in `serverExternalPackages` so that Next.js does not bundle it, because PDFKit reads font metrics from disk.
- **DejaVu fonts** (`dejavu-fonts-ttf`): embedded TrueType fonts with full support for Polish characters in the PDF.
- **E-mail generation**: one message is generated per carrier. It is shown in the UI, can be copied to the clipboard (Clipboard API), or opened in the user's mail client through a pre-filled `mailto:` link. The system does not need an SMTP server.

### 5. Shared Contract and Validation (`packages/contracts`)

- **Zod 4** defines the solver request and response schemas (`SolveRequest`, `SolveResponse`, `TruckSpec`, `Weights`, KPIs, hints). These schemas are the single source of truth for TypeScript types (`z.infer`) and for runtime validation:
  - the web app validates the solver response before using it (`SolveResponse.parse`);
  - Server Actions and Route Handlers validate form data and request bodies with Zod.
- **Cross-language contract verification**: the Zod schemas are exported to **JSON Schema** (`z.toJSONSchema`, `npm run contracts:export`) into `services/solver/app/contract.schema.json`. A **pytest** test compares this schema with the **Pydantic** models of the solver, so any mismatch between the TypeScript and Python sides fails the build.
- **Time model**: time is discretised into slots (5 minutes by default) counted from local midnight of the planned day, stored as a UTC instant. The conversion between local time and UTC uses only the native **`Intl.DateTimeFormat`** API (IANA zone, `Europe/Warsaw` by default), with no external date library. It is safe across daylight saving time changes, and dedicated unit tests cover DST transitions. Intervals are half-open `[start, end)`.

### 6. Persistence Layer (`packages/db`)

- **PostgreSQL 16**: the relational database, run in Docker (`postgres:16-alpine`) or locally through `prisma dev` (PGlite).
- **Prisma ORM 6**: a type-safe database client, declarative schema and versioned SQL migrations (`prisma migrate`). Models are written in PascalCase in TypeScript and mapped to `snake_case` tables and columns in the database.
- **Main entities**:
  - `Dock`: unloading docks;
  - `SchedulingParams`: versioned planning parameters (crews, unloading rates, buffer capacity, putaway throughput, working hours, shift change, breaks, objective weights, solver time limit). Only one version is active at a time.
  - `Delivery`: one truck or waybill, with carrier, pallets, priority, an optional delivery window (soft or hard) and status;
  - `ScheduleRun`: one planning run. It stores the status, objective value, KPIs, hints and the **full solver request and response as JSONB**, which gives a complete history of schedule versions and makes runs auditable and reproducible.
  - `ScheduleAssignment`: arrival time, dock, crew, unloading start and end, and lateness for each truck.
- Timestamps use `timestamptz`, and indexes cover the most frequent queries (deliveries by date and status, runs by date).
- **Singleton client**: the Prisma client is stored on `globalThis` so that hot reloading in development does not open extra database connections.
- **Seed script** (`tsx prisma/seed.ts`): creates docks, default parameters and a sample week of deliveries.

### 7. Optimisation Engine (`services/solver`)

- **FastAPI 0.115** with **Uvicorn**: an asynchronous HTTP API exposing `POST /solve` and `GET /healthz`. Because the CP-SAT solve is CPU-bound and blocking, it runs in a thread pool (`run_in_threadpool`), so the event loop stays free.
- **Pydantic 2**: validates requests and serialises responses, mirroring the Zod contract.
- **Google OR-Tools 9.12, CP-SAT solver**: a constraint programming solver with SAT-based search, run with parallel workers (8 by default) and a configurable time limit.

**Optimisation model (time-indexed CP-SAT model):**

- *Decision variables*:
  - a Boolean `x[i,a]` for each feasible arrival slot `a` of truck `i`. Arrival slots are pre-filtered to working hours, outside the shift-change downtime, not before the delivery window opens and not after the latest allowed arrival.
  - a Boolean `y[i,c]` assigning each truck to crew `c`;
  - integer start variables for crew breaks.
- *Constraints*:
  - **Crews**: optional interval variables combined with `AddNoOverlap` per crew. Each crew unloads one truck at a time and never during its own breaks. The solver chooses the break times itself, keeping a minimum distance from shift edges and between breaks.
  - **Docks**: an `AddCumulative` constraint over `[arrival, end of unloading)` limits concurrent truck occupancy to the number of docks.
  - **Buffer flow balance** in every slot: `level[t] = level[t-1] + inflow[t] − putaway[t]`, where `level[t-1] + inflow[t] ≤ capacity` and `putaway[t] ≤ forklift throughput`. The buffer must be empty before the end of the shift.
  - **Delivery windows**: soft by default and penalised as tardiness. A window can be hard. If the hard-window model is infeasible, the solver automatically re-solves with relaxed windows and marks the result as `relaxed`.
- *Objective* (weighted sum): `tardiness · Σ(priority · lateness) + makespan · end of last unloading + flow · Σ(unloading ends) + buffer · Σ(buffer level)`.
- *Symmetry breaking*: trucks with identical attributes are forced into a fixed order, and interchangeable crews are ordered by their first break. This reduces the search space.
- *Post-processing*: physical dock numbers are assigned with a greedy **interval-graph colouring**, which is optimal for interval graphs. The solver then computes KPIs (crew utilisation, peak buffer occupancy, first arrival, last unloading end, tardiness) and returns explanatory hints.
- *Pre-validation*: before building the model, the solver detects and explains infeasible inputs, for example a truck that cannot fit into working hours, a truck that exceeds the buffer capacity, or breaks that do not fit into a shift.

- **uv** (Astral): a fast Python package manager with a lockfile (`uv.lock`) for reproducible environments.

### 8. Reliability and Integration

- **Solver client** in the web app:
  - the request timeout equals the solver time limit plus a network margin (`AbortSignal.timeout`);
  - failed calls are retried automatically on network errors and 5xx responses, but not on 4xx contract errors;
  - errors are mapped to clear HTTP statuses (502 for solver failures).
- **Every solve is persisted**, including failed runs with their error messages. Users can compare versions and delete versions they no longer need.
- The schedule view detects **stale plans**, i.e. deliveries or parameters that changed after the plan was computed.
