# Naming Conventions

Stack: React + TypeScript + Vite + CSS Modules (frontend), Node.js + Express + TypeScript (backend), PostgreSQL (database).

## Files & Folders

| Type | Convention | Example |
|---|---|---|
| React component | PascalCase | `SecretForm.tsx`, `SecretViewer.tsx` |
| CSS Module | matches component + `.module.css` | `SecretForm.module.css` |
| Hook | camelCase, `use` prefix | `useCreateSecret.ts` |
| Util / service (frontend) | camelCase | `secretApi.ts`, `formatExpiry.ts` |
| Express route / controller / service | camelCase + role suffix | `secretRoutes.ts`, `secretController.ts`, `secretService.ts` |
| Shared types | camelCase file, PascalCase types inside | `secret.ts` → `Secret`, `CreateSecretRequest` |
| Folders | kebab-case | `secret-form/`, `ip-lock/` |
| SQL migration | numbered + snake_case | `001_create_secrets.sql` |
| Test file | same name + `.test.ts(x)` | `secretService.test.ts` |

## Code

| Type | Convention | Example |
|---|---|---|
| Variables & functions | camelCase, functions start with a verb | `viewCount`, `createSecret()`, `revokeSecret()` |
| Booleans | `is` / `has` / `can` prefix | `isExpired`, `hasIpLock`, `canView` |
| Constants | UPPER_SNAKE_CASE | `MAX_VIEW_LIMIT`, `DEFAULT_EXPIRY_HOURS` |
| Types & interfaces | PascalCase, no `I` prefix | `Secret`, `SecretOptions` |
| Enums / union values | PascalCase type, lowercase values | `type ExpiryUnit = 'minutes' \| 'hours' \| 'days'` |
| React event props / handlers | `onX` / `handleX` | `onSubmit={handleSubmit}` |
| CSS Module classes | camelCase | `.submitButton` → `styles.submitButton` |

## Database (PostgreSQL)

| Type | Convention | Example |
|---|---|---|
| Tables | snake_case, plural | `secrets`, `secret_views` |
| Columns | snake_case | `encrypted_payload`, `max_views`, `allowed_ip` |
| Primary key | `id` | `secrets.id` |
| Foreign key | `<singular_table>_id` | `secret_views.secret_id` |
| Timestamps | `_at` suffix | `created_at`, `expires_at` |
| Indexes | `idx_<table>_<column>` | `idx_secrets_expires_at` |

DB rows (snake_case) get mapped to camelCase in the service layer, so only the repository touches `expires_at`.

## API

| Type | Convention | Example |
|---|---|---|
| Endpoints | `/api/` + plural kebab-case nouns | `POST /api/secrets`, `GET /api/secrets/:id` |
| JSON fields | camelCase | `{ "maxViews": 1, "expiresAt": "..." }` |
| Env variables | UPPER_SNAKE_CASE | `DATABASE_URL`, `ENCRYPTION_KEY`, `PORT` |

## Git

| Type | Convention | Example |
|---|---|---|
| Branches | `type/kebab-description` | `feature/ip-lock`, `fix/expiry-check` |
| Commits | Conventional Commits | `feat: add view limit`, `fix: reject expired secrets` |