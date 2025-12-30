# CLAUDE.md - Denser Vercel

## Project Overview

Denser is a decentralized social media frontend for the Hive Blockchain, successor to Hive/Condenser (hive.blog). This is a Vercel-adapted fork of the original [GitLab repository](https://gitlab.syncad.com/hive/denser).

The project is a **pnpm monorepo** with three Next.js applications:
- **Blog** (port 3000) - Main social media interface
- **Wallet** (port 4000) - Cryptocurrency wallet management
- **Auth** (port 5000) - Authentication service

## Tech Stack

- **Runtime**: Node.js 20.x (pinned to 20.11.1 via Volta)
- **Framework**: Next.js 14.2.5 with React 18.3.0
- **Language**: TypeScript 5.3.3 (strict mode)
- **Package Manager**: pnpm 9.6.0
- **Build System**: Turbo 2.1.1
- **Styling**: TailwindCSS 3.4.6
- **UI Components**: Radix UI primitives
- **State Management**: Zustand 4.4.7
- **Data Fetching**: TanStack React Query 4.36.1
- **Blockchain**: @hiveio/wax 1.27.6
- **Testing**: Playwright (E2E), Jest (unit)
- **i18n**: next-i18next (11 locales: en, ar, es, fr, it, ja, pl, ru, zh, ko, uk)

## Directory Structure

```
denser-vercel/
├── apps/
│   ├── blog/           # Blog application
│   ├── wallet/         # Wallet application
│   └── auth/           # Authentication application
├── packages/
│   ├── ui/             # Shared Radix-based UI components
│   ├── smart-signer/   # Hive authentication/signing
│   ├── renderer/       # Post/comment content renderer
│   ├── transaction/    # Blockchain transaction handling
│   ├── logger/         # Pino-based logging
│   ├── tailwindcss/    # Shared TailwindCSS config
│   ├── tsconfig/       # Shared TypeScript configs
│   ├── eslint-config-custom/
│   └── prettier-config-custom/
├── scripts/            # Build and deployment scripts
├── stack/              # HAF API stack configuration
├── docker/             # Docker compose files
├── turbo.json          # Turbo monorepo config
└── pnpm-workspace.yaml # Workspace definition
```

## Development Commands

```bash
# Install dependencies
pnpm install

# Development (all apps)
pnpm dev

# Development (individual apps)
pnpm dev:blog           # Blog on port 3000
pnpm dev:wallet         # Wallet on port 4000
pnpm dev:auth           # Auth on port 5000

# Build
pnpm build              # Build all apps
pnpm build:blog         # Build blog only
pnpm build:wallet       # Build wallet only
pnpm build:auth         # Build auth only

# Production
pnpm start:blog
pnpm start:wallet
pnpm start:auth

# Linting
pnpm lint

# Testing
pnpm all:pw:test:local              # All Playwright tests
pnpm blog:pw:test:local             # Blog tests
pnpm wallet:pw:test:local           # Wallet tests
pnpm test:jest:auth                 # Auth Jest tests

# Browser-specific tests
pnpm all:pw:test:local:chromium
pnpm all:pw:test:local:firefox
pnpm all:pw:test:local:webkit

# Mirrornet (HAF stack) tests
pnpm blog:mir:pw:test:local:chromium
```

## Key Files

**Root Configuration:**
- `package.json` - Root scripts and workspace config
- `turbo.json` - Build pipeline and caching
- `pnpm-workspace.yaml` - Workspace packages definition
- `.prettierrc` - 110 char width, single quotes, no trailing commas
- `.editorconfig` - 2-space indent, UTF-8, LF line endings

**App Configuration (per app):**
- `apps/*/next.config.js` - Next.js config (standalone output, PWA)
- `apps/*/.env` - Environment variables
- `apps/*/middleware.ts` - Request middleware

**Shared Packages:**
- `packages/tsconfig/base.json` - Base TypeScript config
- `packages/tailwindcss/tailwind.config.js` - Shared Tailwind config

## Coding Conventions

**TypeScript:**
- Strict mode enabled
- Path aliases: `@/blog/*`, `@smart-signer/*`, `@ui/*`, etc.

**Formatting (Prettier):**
- 110 character print width
- Single quotes
- No trailing commas
- 2-space indentation
- TailwindCSS class sorting

**Components:**
- Functional components with TypeScript
- Radix UI for accessible primitives
- TailwindCSS for all styling (no CSS-in-JS)
- Zustand for client state
- React Query for server state

**File Structure:**
- `components/` - React components
- `pages/` - Next.js pages and API routes
- `lib/` - Utility functions
- `store/` - Zustand stores
- `playwright/` - E2E tests

## CI/CD Notes

**GitLab CI** (`.gitlab-ci.yml`):
- **Stages**: build → replay-and-sync → test
- **Key jobs**:
  - `mirrornet-haf-binaries-extraction` - Extract HAF binaries
  - `mirrornet-haf-node-replay` - Blockchain replay (3hr timeout)
  - `mirrornet-replay-data-copy` - Copy replay data

**Docker Build:**
```bash
./scripts/build_instance.sh --app-scope='@hive/blog' --app-name='blog' "$(pwd)"
./scripts/build_instance.sh --app-scope='@hive/wallet' --app-name='wallet' "$(pwd)"
./scripts/build_instance.sh --app-scope='@hive/auth' --app-name='auth' "$(pwd)"
```

**Vercel Deployment:**
- Deploy each app separately
- Root directory: `apps/blog`, `apps/wallet`, or `apps/auth`
- Build command: `pnpm -w run build:blog` (adjust per app)
- Node version: 20.x

## Environment Variables

Key variables in `apps/*/.env`:
- `REACT_APP_API_ENDPOINT` - Hive API endpoint (default: https://api.hive.blog)
- `REACT_APP_IMAGES_ENDPOINT` - Image CDN (default: https://images.hive.blog/)

## Testing Notes

- Playwright tests require apps to be running
- Use `pnpm dev` before running E2E tests
- Mirrornet tests require HAF stack setup via `scripts/quickstart-stack-setup-replay.sh`
- Jest tests (auth app only) run in watch mode by default
