 Majd Portfolio Architecture & Conventions

Welcome to **Majd Portfolio**, a premium, modular, and highly interactive digital portfolio inspired by editorial minimalism. It features high-end typography, 3D scrolling perspective dynamics, and fluid interaction states.

### Strict Type Safety
- **No `any`:** Always define precise TypeScript types. Interface templates are declared in `src/types.ts`.
- **Data Extensibility:** If you add new portfolio metrics, projects, services, or work experiences, ensure you add them to `src/data.ts` adhering strictly to the interfaces defined in `src/types.ts`.
- **Suppressing Warnings:** Never suppress linter rules, type checking, or compile-time warnings. Use explicit typescript declarations.


