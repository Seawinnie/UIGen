# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Code Style

Use comments sparingly. Only comment complex or non-obvious code.

## Commands

```bash
npm run setup        # Install deps + generate Prisma client + run migrations
npm run dev          # Start dev server (Turbopack) — uses cross-env for Windows compat
npm run build        # Production build
npm run test         # Run all tests
npx vitest run src/path/to/file.test.ts   # Run a single test file
npm run db:reset     # Reset and re-run all migrations (destructive)
npx prisma migrate dev   # Apply new schema migrations
npx prisma studio        # Open Prisma DB browser
```

The dev server defaults to port 3000, falling back to 3001 if occupied. The app works without `ANTHROPIC_API_KEY` — it falls back to a mock provider returning static code.

## Architecture

UIGen is an AI-powered React component generator. Users describe components in a chat interface; Claude generates/edits files in a **virtual (in-memory) file system**, and the result is rendered in a live preview frame. Authenticated users get project persistence.

### Request Flow

1. User types a message → `ChatInterface` → POST `/api/chat`
2. `/api/chat/route.ts` calls `streamText` (Vercel AI SDK) with Claude Haiku + two tools
3. Claude streams tool calls back — the frontend applies them to the virtual file system via context
4. On stream finish, if the user is authenticated, messages + file system are saved to SQLite as JSON strings on the `Project` record

### Virtual File System

`src/lib/file-system.ts` implements an in-memory file system (a plain JS object map of path → content). The context in `src/lib/contexts/file-system-context.tsx` exposes it to components. **No files are written to disk** — all component code lives in memory. `/App.jsx` is the required entry point.

### AI Tools

Claude is given two tools (defined in `src/lib/tools/`):

- **`str_replace_editor`** — view, create, str_replace, insert, undo_edit operations on virtual files
- **`file_manager`** — rename and delete operations on virtual files

The system prompt (`src/lib/prompts/generation.tsx`) instructs Claude to use `@/` imports and Tailwind CSS, and always maintain `/App.jsx` as the entry point.

### Authentication

JWT-based sessions stored in an httpOnly cookie (`auth-token`, 7-day expiry). `src/lib/auth.ts` is `server-only`. The middleware at `src/middleware.ts` protects `/api/projects` and `/api/filesystem`. Passwords are bcrypt-hashed (10 rounds).

**Anonymous → authenticated migration:** When an unauthenticated user signs in, `src/hooks/use-auth.ts` checks sessionStorage for anonymous work (tracked by `src/lib/anon-work-tracker.ts`), creates a project with that data, then redirects.

### Database

SQLite via Prisma. Two models: `User` and `Project`. Projects store messages and file system state as serialized JSON strings in `messages` and `data` columns — not as normalized relational data. `userId` is nullable (anonymous projects are possible but not persisted long-term).

### Provider / Mock Mode

`src/lib/provider.ts` returns a real Anthropic client if `ANTHROPIC_API_KEY` is set, otherwise a `MockLanguageModel` that returns hardcoded JSX. Max steps: 40 (real) / 4 (mock).

### Key Contexts

- `chat-context.tsx` — chat message state, streaming state, project ID
- `file-system-context.tsx` — virtual FS state, current file selection

Both are consumed by the main layout in `src/app/main-content.tsx` which uses resizable panels for the chat / editor / preview split view.
