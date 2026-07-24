---
description: Scaffold a Next.js 16 App Router + SSG + pnpm project. Use when starting a new Next.js app or when asked to set up a project.
allowed-tools: Read, Write, Edit, Bash, Glob
---

Scaffold a Next.js 16 + pnpm project at `$ARGUMENTS`. If `$ARGUMENTS` is omitted, scaffold in the current directory.

---

## Step 1: Create the project

```bash
npx create-next-app@latest $ARGUMENTS \
  --typescript \
  --tailwind \
  --app \
  --src-dir \
  --use-pnpm \
  --no-eslint \
  --import-alias "@/*"
```

After creation, move into the project directory and continue.

---

## Step 2: Update package.json

Overwrite `package.json` with the following (adjust the `name` field):

```json
{
  "name": "<project-name>",
  "version": "0.1.0",
  "private": true,
  "packageManager": "pnpm@11.0.8",
  "engines": {
    "node": ">=22.0.0",
    "pnpm": ">=10.26.0"
  },
  "scripts": {
    "preinstall": "npx only-allow pnpm",
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "biome check .",
    "lint:fix": "biome check --write .",
    "format": "biome format --write .",
    "typecheck": "tsc --noEmit"
  },
  "dependencies": {
    "next": "16.2.6",
    "react": "19.2.5",
    "react-dom": "19.2.5"
  },
  "devDependencies": {
    "@biomejs/biome": "2.4.11",
    "@tailwindcss/postcss": "4.2.2",
    "@types/node": "24.12.2",
    "@types/react": "19.2.14",
    "@types/react-dom": "19.2.3",
    "tailwindcss": "4.2.2",
    "typescript": "6.0.3"
  }
}
```

Remove any ESLint packages (`eslint`, `eslint-config-next`) if present.

---

## Step 3: Set up Biome

Delete `eslint.config.*` / `.eslintrc.*` if they exist, then create `biome.json`:

```json
{
  "$schema": "https://biomejs.dev/schemas/2.4.11/schema.json",
  "assist": {
    "actions": {
      "source": {
        "organizeImports": "on"
      }
    }
  },
  "linter": {
    "enabled": true,
    "rules": {
      "recommended": true,
      "correctness": {
        "noUnusedVariables": "warn",
        "noUnusedImports": "warn"
      }
    }
  },
  "formatter": {
    "enabled": true,
    "indentStyle": "space",
    "indentWidth": 2,
    "lineWidth": 100
  },
  "javascript": {
    "formatter": {
      "quoteStyle": "single",
      "trailingCommas": "es5",
      "semicolons": "always"
    }
  },
  "css": {
    "parser": {
      "tailwindDirectives": true
    }
  },
  "files": {
    "includes": [
      "**",
      "!node_modules",
      "!out",
      "!public",
      "!src/components/ui"
    ]
  }
}
```

---

## Step 4: Update next.config.ts

```ts
import type { NextConfig } from 'next';

const nextConfig: NextConfig = {
  output: 'export',
  trailingSlash: true,
  images: {
    unoptimized: true,
  },
};

export default nextConfig;
```

> For SSR: remove `output: 'export'`, `trailingSlash`, and `images.unoptimized`. Configure `remotePatterns` for external images instead.

---

## Step 5: Verify tsconfig.json

Ensure these compiler options are present:

```json
{
  "compilerOptions": {
    "target": "ES2017",
    "lib": ["dom", "dom.iterable", "esnext"],
    "allowJs": true,
    "skipLibCheck": true,
    "strict": true,
    "noEmit": true,
    "esModuleInterop": true,
    "module": "esnext",
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "jsx": "react-jsx",
    "incremental": true,
    "plugins": [{ "name": "next" }],
    "paths": {
      "@/*": ["./src/*"]
    }
  },
  "include": ["next-env.d.ts", "**/*.ts", "**/*.tsx", ".next/types/**/*.ts"],
  "exclude": ["node_modules"]
}
```

---

## Step 6: Create project structure

```bash
mkdir -p src/components/layout
mkdir -p src/components/ui
mkdir -p src/lib
mkdir -p src/types
```

### src/types/index.ts

```ts
export interface PageMeta {
  title: string;
  description?: string;
  slug: string;
  noindex?: boolean;
}
```

### src/lib/utils.ts

```ts
export function cn(...classes: (string | undefined | false | null)[]): string {
  return classes.filter(Boolean).join(' ');
}
```

### src/app/globals.css

```css
@import "tailwindcss";

@theme inline {
  --color-background: oklch(1 0 0);
  --color-foreground: oklch(0.145 0 0);
  --color-primary: oklch(0.205 0 0);
  --color-primary-foreground: oklch(0.985 0 0);
  --color-border: oklch(0.922 0 0);
}

:root {
  --radius: 0.625rem;
}

@layer base {
  * { @apply border-border; }
  body { @apply bg-background text-foreground; }
}
```

### src/app/not-found.tsx

```tsx
export default function NotFound() {
  return (
    <main className="flex min-h-screen flex-col items-center justify-center">
      <h1 className="text-4xl font-bold">404</h1>
      <p className="mt-4 text-gray-600">Page not found</p>
      <a href="/" className="mt-8 text-primary underline">
        Back to top
      </a>
    </main>
  );
}
```

### src/app/sitemap.ts

```ts
import type { MetadataRoute } from 'next';

const BASE_URL = process.env.NEXT_PUBLIC_SITE_URL ?? 'https://example.com';

export default function sitemap(): MetadataRoute.Sitemap {
  return [
    {
      url: BASE_URL,
      lastModified: new Date(),
      changeFrequency: 'monthly',
      priority: 1,
    },
  ];
}
```

### src/app/robots.ts

```ts
import type { MetadataRoute } from 'next';

const BASE_URL = process.env.NEXT_PUBLIC_SITE_URL ?? 'https://example.com';

export default function robots(): MetadataRoute.Robots {
  return {
    rules: { userAgent: '*', allow: '/' },
    sitemap: `${BASE_URL}/sitemap.xml`,
  };
}
```

---

## Step 7: Create .npmrc

```ini
shamefully-hoist=false
strict-peer-dependencies=false
```

---

## Step 8: Reinstall dependencies

```bash
pnpm install
```

---

## Step 9: Verify

```bash
pnpm typecheck
pnpm lint
pnpm build
```

Fix any errors before reporting completion.

---

## Completion checklist

- [ ] `pnpm typecheck` passes with no errors
- [ ] `pnpm lint` passes with no errors
- [ ] `pnpm build` succeeds and generates `out/`
- [ ] No ESLint config files remain
- [ ] `biome.json` exists
- [ ] `next.config.ts` has `output: 'export'` (for SSG)
