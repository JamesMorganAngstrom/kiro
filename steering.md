# Seven Mobile App - Project Steering

## Project Overview

React Native mobile app for Angstrom Sports' "Seven" fantasy sports product. Built with React Native 0.82, React 19, TypeScript 5.9, Redux Toolkit, TanStack Query, and React Navigation 7.

## Architecture

### Atomic Design (UI Components)

Components live in `src/Components/` organized by complexity:

- `atoms/` — Foundational building blocks (Buttons, StyledText, Icon, Radial). Stateless except for internal UI state. No business logic, no Redux, no API calls.
- `molecules/` — Groups of atoms with a distinct purpose (PlayerStatusCard, SegmentedControl, Ticker). Can manage local state.
- `organisms/` — Complex UI sections composed of atoms/molecules (ScreenHeader, PlayerSlot, BottomSheet). Manage local state, can impact child state through interaction.

Atomic components must be pure — what you put in, you get out. They should be liftable out of the codebase entirely.

### Domain Structure (Business Logic)

Business logic lives in `src/domains/` organized by business case:

```
domains/{DomainName}/
  api/          — TanStack Query hooks + API types
  components/   — Domain-specific wrapper components connecting atoms to business logic
  hooks/        — Custom hooks specific to the domain
  sections/     — Major reusable UI sections composed into screens
  screens/      — Screen components orchestrating sections, components, atoms
  navigation/   — Navigation stacks and config
  state/        — Redux slices + selectors (store/) and/or React Context (context/)
  utils/        — Domain-specific utility functions
  types/        — TypeScript types
```

Current domains: `auth`, `core`, `fixtures`, `game-weeks`, `leagues`, `menu`, `mixer`, `players`, `squad`, `star-man`, `teams`, `user`, `background-tasks`.

Cross-domain imports are allowed. The domain used should be where the business value is rooted.

### Legacy Feature Folders

`src/Features/` contains older feature code (TabBar, PlayerSelection, Mixer, InPlayWebSocket, etc.). New features should use the domain structure.

### Shared Code

`src/shared/` — Code used across multiple domains with no clear business ownership (testing utilities, modals, providers, navigation helpers, animations).

## Path Aliases

```
@assets/*     → src/Assets/*
@components/* → src/Components/*
@config/*     → src/config/*
@images/*     → src/Assets/Images/*
@providers/*  → src/Providers/*
@theme/*      → src/Features/Theme/*
@utils/*      → src/Utils/*
@domains/*    → src/domains/*
@features/*   → src/Features/*
@store/*      → src/Store/*
@shared/*     → src/shared/*
@sb/*         → .storybook/*
```

## TypeScript Standards

- Use `type` not `interface` for type definitions
- Always export component props types in a separate `types.ts` file
- Use inline `type` imports: `import type { Foo } from './types'`
- Never use `@ts-ignore` or `any` — fix the root cause
- Always type function parameters and return values for exported functions
- Strict mode enabled (`strict`, `strictNullChecks`, `strictFunctionTypes`)

## Component Standards

### File Structure

```
{ComponentName}/
  __tests__/
    {ComponentName}.test.tsx
  {ComponentName}.tsx
  {ComponentName}.stories.tsx    (required for atoms)
  types.ts
  styles.ts
  hooks.ts                       (if needed)
  index.ts                       (for clean imports)
```

### Internal Component Structure

1. Imports (following import order)
2. Types import
3. Component implementation with destructured props + defaults
4. Hooks (in order of dependency)
5. Event handlers
6. Render

### Import Order

1. React Native
2. External packages
3. Internal atomic components
4. Internal types (with `type` keyword)
5. Internal enums/constants
6. Theme imports
7. Relative imports

### Conditional Rendering

Always use explicit ternary: `{condition ? <Component /> : null}` — never `{condition && <Component />}`.

### Compound Component Pattern

Use for components with multiple variants:
```typescript
export const Button: ButtonCompound = ({ ... }) => { /* base */ };
Button.PrimarySolid = (props) => <Button {...props} variant={ButtonVariants.Primary} type={ButtonTypes.Solid} />;
```

## Styling

- Always use `StyleSheet.create` in separate `styles.ts` files — no inline styles
- Use `Size` constants from `@theme/Size` for spacing — never hardcode pixel values
- Use `Colors` constants from `@theme/Colors` — never hardcode color hex values
- Use `Typography` constants from `@theme/Typography` — never hardcode font properties

## State Management

- **Server state**: TanStack Query (`useQuery`, `useMutation`) in domain `api/queries.ts`
- **Client state**: Redux Toolkit slices in domain `state/` folders
- **Local UI state**: `useState` for component-specific toggles, form inputs, loading states
- **Component context**: React Context only for passing config/context to children (modals, themes) — never as a data store

## Naming Conventions

- Components: `PascalCase`
- Functions/hooks: `camelCase`
- Constants: `SCREAMING_SNAKE_CASE` (use `as const` for object constants)
- Variables: `camelCase`
- Enum values: `PascalCase`
- Arrow functions preferred everywhere (enforced by ESLint)

## Testing

- Test descriptions must start with "should": `it('should display player name', ...)`
- Always use `screen` from `@testing-library/react-native` — not destructured render results
- Always include `expect` assertions — don't rely on query functions throwing
- Follow Testing Library query priority: `getByRole` > `getByText` > `getByLabelText` > `getByTestId`
- Atomic component tests: pure function testing, no mocks needed
- Domain tests: only mock boundaries (APIs, navigation, third-party libs) — never mock internal domain code
- Global hooks: must be tested. Component-specific hooks: test through the component.
- Focus on business confidence, not code coverage

## Error Handling

- Wrap async operations in try-catch with error state returns
- Exported functions: return error states, never throw (unless guaranteed catch like Redux reducers)
- Components: code defensively, return `null` or fallback UI — never throw
- Use TanStack Query error handling for API errors

## Performance

- Only use `useMemo` for genuinely expensive calculations (100+ item arrays, complex algorithms)
- Only use `React.memo` for components in lists or expensive components with stable props
- Only use `useCallback` when passing to memoized components or with expensive dependencies
- Profile with optimized/release builds before optimizing — dev mode is not representative

## Code Quality

- Rule of 3: extract reusable components/functions on third usage
- Keep functions under 30 lines when possible
- Remove dead code — use version control for history
- Comments explain WHY (business context), not WHAT (obvious operations)

## Configuration

- Prettier: single quotes, trailing commas, 120 print width, 2-space tabs
- Feature flags: prefixed `FEATURE_FLAG_` in `.env`, use `FeatureFlags` enum + `<FeatureFlagged>` component or `isFeatureActive()`
- New env vars must be added to: `.env.*.template` files, `bitrise.yml`, `scripts/bitrise/copy-env-vars.sh`

## Branch Naming

`<type>/SE7-<number>[/SE7-<number>][/<description>]`

Valid types: `feature`, `bugfix`, `hotfix`, `spike`, `integration`, `chore`

## Key Commands

- `npm run start` — Start Metro bundler
- `npm run ios` / `npm run android` — Run app
- `npm run test` — Run Jest tests
- `npm run test:lint` — Run ESLint
- `npm run test:types` — TypeScript type check
- `./scripts/rebuild.sh` — Full clean rebuild
- `./scripts/rebuild.sh -i` — Init fresh repo
