---
description: Migrate Figma Make (Vite + React Router) to Next.js 16 App Router + SSG
allowed-tools: Read, Write, Edit, Glob, Grep, Bash, Task
---

Migrate the Figma Make project at `$ARGUMENTS` to this Next.js 16 App Router + SSG codebase.

Work through the phases below sequentially. After each phase, verify before proceeding.

---

## Phase 1: Analyze the Source Project

Read `$ARGUMENTS/src/App.tsx` (or `App.jsx`) and extract:

1. **Route map** — list every `<Route path="..." element={...} />`:
   - Note which are static (no `:param`) vs dynamic (`:id`, `:flowId`, etc.)
   - Note which are nested (parent/child patterns)
2. **Auth guards** — identify `isLoggedIn` / conditional rendering that wraps routes:
   - These need separate `/login` routes outside the dashboard group
3. **Layout wrapper** — identify the shared layout component (sidebar, header)
4. **Asset references** — scan for `figma:asset/` URLs:

```bash
grep -r "figma:asset/" $ARGUMENTS/src --include="*.tsx" --include="*.ts" --include="*.jsx" -l
```

Then for each file found, list the `figma:asset/xxx` → intended filename mapping.

Print a summary table:

| Source Route | Next.js Path | Type | Component File |
|---|---|---|---|
| `/` | `src/app/page.tsx` | redirect | — |
| `/login` | `src/app/login/page.tsx` | static | login.tsx |
| `/flows` | `src/app/(dashboard)/flows/page.tsx` | static | flows-list.tsx |
| `/flows/:flowId` | `src/app/(dashboard)/flows/[flowId]/page.tsx` | dynamic | flow-detail.tsx |
| `/flows/:flowId/steps/:stepId` | `src/app/(dashboard)/flows/[flowId]/steps/[stepId]/page.tsx` | nested dynamic | step-detail.tsx |

---

## Phase 2: Infrastructure

### 2-1. Copy assets

For each `figma:asset/xxx` reference found in Phase 1:
- Copy the source file from `$ARGUMENTS/src/assets/` to `console/public/`
- Use a descriptive kebab-case filename (e.g., `logo.png`, `hero-image.png`)
- Record the mapping: `figma:asset/xxx` → `/filename.png`

### 2-2. Create `src/lib/mock-data.ts`

Extract all hardcoded data arrays from the Figma Make source. Write them as named exports with proper TypeScript types. This file MUST be a plain module (no `'use client'`) so Server Components can import it for `generateStaticParams`.

Example structure:
```typescript
// No 'use client' directive — Server Component compatible

export interface EntityName {
  id: string;
  // ... other fields
}

export const MOCK_ENTITIES: EntityName[] = [
  { id: 'entity-1', /* ... */ },
];

// For nested dynamic routes
export const MOCK_CHILD_ENTITIES: Record<string, ChildEntity> = {
  'child-1': { id: 'child-1', /* ... */ },
};
```

### 2-3. Update `src/types/index.ts`

Add any shared types that are used across multiple components but not in mock-data.ts.

---

## Phase 3: Layout Components

### 3-1. Header — `src/components/layout/header.tsx`

Must have `'use client'` because it uses:
- `useRouter()` for logout navigation
- `useState()` for dropdown open/close

Replace `react-router` imports:
- `useNavigate()` → `useRouter()` from `'next/navigation'`
- `navigate('/path')` → `router.push('/path')`
- `navigate(-1)` → `router.back()`

### 3-2. Sidebar — `src/components/layout/sidebar.tsx`

Must have `'use client'` because it uses:
- `usePathname()` for active link detection
- `useState()` for collapsed/expanded state

Replace `react-router` imports:
- `import { Link } from 'react-router-dom'` → `import Link from 'next/link'`
- `<Link to="/path">` → `<Link href="/path">`
- `useLocation().pathname` → `usePathname()` from `'next/navigation'`

### 3-3. Dashboard layout — `src/app/(dashboard)/layout.tsx`

Server Component (no `'use client'`). Wraps all dashboard pages:

```typescript
import { Header } from '@/components/layout/header';
import { Sidebar } from '@/components/layout/sidebar';

export default function DashboardLayout({ children }: { children: React.ReactNode }) {
  return (
    <div className="flex flex-col h-screen bg-gray-50">
      <Header />
      <div className="flex flex-1 overflow-hidden">
        <Sidebar />
        <main className="flex-1 overflow-auto">{children}</main>
      </div>
    </div>
  );
}
```

### 3-4. Root redirect — `src/app/page.tsx`

Server Component using `redirect()`:

```typescript
import { redirect } from 'next/navigation';

export default function Home() {
  redirect('/your-main-route');
}
```

Replace `/your-main-route` with the first dashboard route from the route map.

---

## Phase 4: Migrate Pages

For each route in the route map, create a page file and a component file.

### Pattern A: Static page (no URL params)

**`src/app/(dashboard)/route-name/page.tsx`** — Server Component:
```typescript
import { RouteName } from '@/components/route-name/route-name-page';

export default function RouteNamePage() {
  return <RouteName />;
}
```

**`src/components/route-name/route-name-page.tsx`** — Client Component:
```typescript
'use client';

// Paste migrated JSX here
// Replace all react-router hooks (see Phase 5 reference table)
```

### Pattern B: Dynamic page (single param, e.g., `[entityId]`)

**`src/app/(dashboard)/entities/[entityId]/page.tsx`** — Server Component:
```typescript
import { EntityDetail } from '@/components/entities/entity-detail';
import { MOCK_ENTITIES } from '@/lib/mock-data';

interface Props {
  params: Promise<{ entityId: string }>;  // Next.js 16: params is a Promise
}

export async function generateStaticParams() {
  return MOCK_ENTITIES.map((entity) => ({ entityId: entity.id }));
}

export default async function EntityDetailPage({ params }: Props) {
  const { entityId } = await params;  // Next.js 16: must await params
  return <EntityDetail entityId={entityId} />;
}
```

**`src/components/entities/entity-detail.tsx`** — Client Component:
```typescript
'use client';

interface Props {
  entityId: string;  // Received from page.tsx, NOT from useParams()
}

export function EntityDetail({ entityId }: Props) {
  // use entityId prop directly — never call useParams() here
}
```

### Pattern C: Nested dynamic page (e.g., `[parentId]/[childId]`)

**`src/app/(dashboard)/parents/[parentId]/children/[childId]/page.tsx`**:
```typescript
import { ChildDetail } from '@/components/parents/child-detail';
import { MOCK_PARENTS, MOCK_CHILDREN } from '@/lib/mock-data';

interface Props {
  params: Promise<{ parentId: string; childId: string }>;
}

export async function generateStaticParams() {
  const combinations: { parentId: string; childId: string }[] = [];
  for (const parent of MOCK_PARENTS) {
    for (const childId of Object.keys(MOCK_CHILDREN)) {
      combinations.push({ parentId: parent.id, childId });
    }
  }
  return combinations;
}

export default async function ChildDetailPage({ params }: Props) {
  const { parentId, childId } = await params;
  return <ChildDetail parentId={parentId} childId={childId} />;
}
```

### Pattern D: Login page (outside dashboard group)

**`src/app/login/page.tsx`** — placed OUTSIDE `(dashboard)/`:
```typescript
import { Login } from '@/components/auth/login';

export default function LoginPage() {
  return <Login />;
}
```

The `isLoggedIn` conditional in the original `App.tsx` is replaced by this independent route. The SSG build cannot evaluate runtime auth state, so login must always be a standalone page.

---

## Phase 5: React Router → Next.js Hook Reference

Apply these replacements in every component file:

| react-router | next/navigation equivalent |
|---|---|
| `import { useNavigate } from 'react-router-dom'` | `import { useRouter } from 'next/navigation'` |
| `const navigate = useNavigate()` | `const router = useRouter()` |
| `navigate('/path')` | `router.push('/path')` |
| `navigate(-1)` | `router.back()` |
| `import { useParams } from 'react-router-dom'` | **Delete** — receive as props from page.tsx |
| `const { id } = useParams()` | **Delete** — use `{ id }: Props` instead |
| `import { useLocation } from 'react-router-dom'` | `import { usePathname } from 'next/navigation'` |
| `useLocation().pathname` | `usePathname()` |
| `import { Link } from 'react-router-dom'` | `import Link from 'next/link'` |
| `<Link to="/path">` | `<Link href="/path">` |
| `import { BrowserRouter, Routes, Route } from 'react-router-dom'` | **Delete entirely** |
| `figma:asset/abc123` in `src=` | `/public-filename.png` (from Phase 2-1 mapping) |
| `tab as any` or untyped tab state | `type Tab = 'a' \| 'b'; const [tab, setTab] = useState<Tab>('a')` |

---

## Phase 6: Cleanup

### 6-1. Remove react-router packages

```bash
cd console && pnpm remove react-router react-router-dom
```

If the packages are not in `package.json`, skip this step.

### 6-2. Remove placeholder directories

If the Figma Make source had generic placeholder pages that have been replaced (e.g., `dashboard/`, `analytics/`, `data/` pages that no longer exist in the target), delete them:

```bash
# Only delete directories that were placeholders — verify first
rm -rf console/src/app/(dashboard)/dashboard
rm -rf console/src/app/(dashboard)/analytics
rm -rf console/src/app/(dashboard)/data
```

Only delete what has actually been replaced. When in doubt, leave it.

---

## Phase 7: Validation

Run these checks in order. Fix any errors before proceeding to the next step.

### 7-1. Type check
```bash
cd console && pnpm typecheck
```

Common errors and fixes:
- **`params` is not a Promise** → Change `params: { id: string }` to `params: Promise<{ id: string }>` and add `await`
- **`useParams()` in Server Component** → Move `useParams()` calls to Client Components, or pass params as props
- **Implicit `any` on tab state** → Add explicit union type: `useState<'tab-a' | 'tab-b'>('tab-a')`
- **Missing `'use client'`** → Add directive to top of any file using hooks or browser APIs

### 7-2. Lint fix
```bash
cd console && pnpm lint:fix
```

Common Biome lint errors and fixes:

| Rule | Cause | Fix |
|---|---|---|
| `useButtonType` | `<button>` missing `type` attribute | Add `type="button"` to every `<button>` that isn't a submit button |
| `noSvgWithoutTitle` | SVG has no accessibility attribute | Meaningful SVG → `aria-label="..."` + `role="img"`; decorative SVG → `aria-hidden="true"` |
| `noLabelWithoutControl` | `<label>` has no `htmlFor` | Add `htmlFor="some-id"` to the label and `id="some-id"` to the input; for non-input labels use `<p>` instead |
| `noStaticElementInteractions` / `useKeyWithClickEvents` | `<div onClick>` without a role | For drag-and-drop canvases, suppress with `biome-ignore` (see note below) |
| `noNonNullAssertion` | `ref.current!` or similar | Replace with optional chaining: `ref.current?.method() ?? fallback` |
| `noArrayIndexKey` | `key={index}` in a list | Use a stable unique value: `key={item.id}` |
| `noAutoFocus` | `autoFocus` attribute on an input | Remove the `autoFocus` attribute |
| `useOptionalChain` | `x !== null && x.y` | Replace with `x?.y` |
| `useExhaustiveDependencies` | `useEffect` dependency mismatch | If the dep is intentional, suppress with `biome-ignore` on the line **before** the `useEffect` call |

**`biome-ignore` placement rule** — the comment must appear on the line immediately before the statement it suppresses, not inside it:

```tsx
// biome-ignore lint/correctness/useExhaustiveDependencies: scroll on new messages
useEffect(() => {
  ref.current?.scrollIntoView({ behavior: 'smooth' });
}, [messages.length]);
```

**Drag-and-drop canvases** — mouse-driven UIs cannot easily satisfy keyboard interaction rules. Suppress both rules together:

```tsx
// biome-ignore lint/a11y/noStaticElementInteractions: drag-and-drop canvas
// biome-ignore lint/a11y/useKeyWithClickEvents: drag-and-drop canvas
<div onMouseDown={...} onClick={...}>
```

### 7-3. Build (SSG)
```bash
cd console && pnpm build
```

Verify the build output includes all migrated routes. Dynamic routes should show `●` (SSG) not `○` (SSR) or `λ` (dynamic):

```
Route (app)                     Size    First Load JS
┌ ○ /login                      ...
├ ○ /flows                      ...
├ ● /flows/[flowId]             ...
└ ● /flows/[flowId]/steps/[stepId] ...
```

If a route shows `λ` instead of `●`, it means `generateStaticParams` is missing or not returning all params.

---

## Completion Checklist

- [ ] All pages render in App Router (check build output routes)
- [ ] `grep -r "react-router" console/src/` returns zero hits
- [ ] `pnpm build` succeeds with all dynamic routes as `●` (SSG)
- [ ] `pnpm typecheck` reports zero errors
- [ ] `pnpm lint` reports zero errors

> **Note:** Tests (`pnpm test`, `pnpm test:e2e`) are out of scope for this migration command. Run them separately after migration is complete.
