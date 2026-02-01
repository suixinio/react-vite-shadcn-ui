# AGENTS.md - React + Vite + shadcn/ui

> Guidelines for AI agents working in this codebase.

## Project Overview

- **Stack**: React 19 + Vite 6 + TypeScript 5.8 + Tailwind CSS v4
- **UI Library**: shadcn/ui with Radix UI primitives
- **Package Manager**: pnpm
- **Node Version**: >= 22.0.0

## Build/Lint/Test Commands

```bash
# Development
pnpm dev              # Start dev server (Vite)

# Build
pnpm build            # TypeScript check + Vite production build
tsc -b                # TypeScript build only (type checking)

# Linting
pnpm lint             # Run ESLint on entire project
npx eslint src/path/to/file.tsx  # Lint single file

# Preview
pnpm preview          # Preview production build locally
```

### No Test Framework Configured

This project does not have a test runner. If adding tests:
- Recommended: Vitest (native Vite integration)
- For component tests: @testing-library/react

## Project Structure

```
src/
├── assets/           # Static assets (SVGs, images)
├── components/
│   └── ui/           # shadcn/ui components (Button, Badge, etc.)
├── lib/
│   └── utils.ts      # Utility functions (cn helper)
├── styles/
│   └── globals.css   # Tailwind + CSS variables (theme)
├── App.tsx           # Root component
└── main.tsx          # Entry point
```

## Code Style Guidelines

### Imports

Order imports in this sequence:
1. React imports
2. Third-party libraries (radix, cva, etc.)
3. Internal aliases (`@/...`)
4. Relative imports
5. Styles (last)

```tsx
// 1. React
import * as React from "react";
import { useState } from "react";

// 2. Third-party
import { Slot } from "@radix-ui/react-slot";
import { cva, type VariantProps } from "class-variance-authority";

// 3. Internal (use @ alias)
import { cn } from "@/lib/utils";
import { Button } from "@/components/ui/button";

// 4. Relative (avoid when possible)
import "./styles.css";
```

### Path Aliases

Always use `@/` alias for imports from `src/`:
```tsx
// Good
import { Button } from "@/components/ui/button";

// Bad
import { Button } from "../../components/ui/button";
```

### TypeScript

- **Strict mode enabled** - no implicit any
- Use `interface` for component props
- Use `type` for unions, intersections, utility types
- Extend native props with `React.ComponentProps<"element">`

```tsx
// Props interface naming: ComponentNameProps
interface CountBtnProps {
  className?: string;
}

// Extending native element props
function Button({
  className,
  variant,
  ...props
}: React.ComponentProps<"button"> & VariantProps<typeof buttonVariants>) {
  // ...
}
```

### Components

**Export patterns:**
- UI primitives (Button, Badge): Named exports
- Feature/page components: Default exports

```tsx
// UI components - named exports
export { Button, buttonVariants };

// Feature components - default export
export default function CountBtn({ className }: CountBtnProps) {
  // ...
}
```

**Function style:**
- Use function declarations (not arrow functions) for components
- Use arrow functions for callbacks and handlers

```tsx
// Good - function declaration
function Button({ className, ...props }: ButtonProps) {
  return <button {...props} />;
}

// Good - arrow for callbacks
onClick={() => setCount((c) => c + 1)}
```

### Styling with Tailwind + shadcn/ui

**Use `cn()` for className merging:**
```tsx
import { cn } from "@/lib/utils";

<div className={cn("base-classes", conditional && "conditional-class", className)} />
```

**Use `cva` for variant-based components:**
```tsx
const buttonVariants = cva(
  "base-classes-here",
  {
    variants: {
      variant: {
        default: "variant-classes",
        destructive: "destructive-classes",
      },
      size: {
        default: "h-9 px-4",
        sm: "h-8 px-3",
      },
    },
    defaultVariants: {
      variant: "default",
      size: "default",
    },
  }
);
```

**Theme colors** - Use CSS variables from `globals.css`:
```tsx
// Good - semantic colors
className="bg-primary text-primary-foreground"
className="bg-destructive text-white"

// Avoid - hardcoded colors
className="bg-blue-500 text-white"
```

### Naming Conventions

| Type | Convention | Example |
|------|------------|---------|
| Components | PascalCase | `CountBtn`, `Button` |
| Props interfaces | PascalCase + Props | `CountBtnProps` |
| Variant configs | camelCase + Variants | `buttonVariants` |
| Utilities | camelCase | `cn`, `formatDate` |
| Files (components) | kebab-case | `count-btn.tsx` |
| Files (UI) | kebab-case | `button.tsx` |

### Error Handling

- Never use empty catch blocks
- Never suppress TypeScript errors with `as any`, `@ts-ignore`, `@ts-expect-error`
- Handle errors explicitly or let them propagate

## ESLint Configuration

Uses flat config (`eslint.config.js`) with:
- `@eslint/js` recommended rules
- `typescript-eslint` recommended rules
- `eslint-plugin-react-hooks` (recommended)
- `eslint-plugin-react-refresh`

Key rules:
- React hooks rules enforced
- Unused variables/parameters flagged
- No fallthrough in switch statements

## Adding shadcn/ui Components

```bash
# Add new components via CLI
npx shadcn@latest add [component-name]

# Examples
npx shadcn@latest add dialog
npx shadcn@latest add dropdown-menu
```

Components are added to `src/components/ui/` and can be customized.

## Common Patterns

### State Management
```tsx
const [count, setCount] = useState(0);
// Update with callback for derived state
setCount((prev) => prev + 1);
```

### Conditional Rendering
```tsx
{isLoading && <Spinner />}
{error ? <ErrorMessage /> : <Content />}
```

### Spreading Props
```tsx
function Button({ className, ...props }: ButtonProps) {
  return <button className={cn("base", className)} {...props} />;
}
```

## Do NOT

- Use `any` type - find the correct type
- Use `@ts-ignore` or `@ts-expect-error`
- Import with relative paths when `@/` alias works
- Hardcode colors - use theme variables
- Create empty catch blocks
- Skip TypeScript strict checks
