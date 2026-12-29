# Web UI choices

This directory will contain the starter's web application. These choices define
the initial UI stack; implementation and dependency versions will be selected
when the app is scaffolded.

## Selected stack

| Area | Choice | Purpose |
| --- | --- | --- |
| Framework | React with TanStack Start | Build the web application and its server-rendered routes. |
| Build tooling | Vite, used by TanStack Start | Develop and build the application. |
| Routing | TanStack Router, provided by TanStack Start | Type-safe application routing; do not add a separate router. |
| Styling | Tailwind CSS | Utility styling and shared design tokens. |
| UI components | shadcn/ui with Radix UI primitives | Accessible, customizable components whose source can be adapted in the app. |
| Icons | Lucide | Consistent interface icons. |
| API state | TanStack Query | Cache and manage calls from the UI to the Go API. |
| Forms and validation | TanStack Form with Zod | Manage form state and validate user input. |

## Usage guidelines

- Use TanStack Start's route and server features where they fit; avoid fetching
  the same data through multiple mechanisms without a reason.
- Use TanStack Query for client-side API interactions that benefit from caching,
  invalidation, or background refetching.
- Treat client-side validation as a usability aid. The Go API must validate
  inputs independently.
- Keep shared styles and design tokens consistent across pages. Components
  should follow the same spacing, typography, color, and interaction patterns.
- Add specialized libraries, such as charting or rich-text editing, only when a
  project feature needs them.