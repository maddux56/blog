# CLAUDE.md — AI Assistant Guide for `maddux56/blog`

> Last updated: 2026-03-04
> Repository: `maddux56/blog`
> Status: **New / empty repository** — no tech stack committed yet.

---

## Repository Overview

This is a blog project repository. At the time this file was created, the
repository contained no source code or configuration. The sections below
provide conventions and workflows to follow as the project evolves. Update
this file whenever the stack, tooling, or conventions change.

---

## Branch Conventions

| Purpose | Pattern |
|---|---|
| Claude AI work | `claude/<task-slug>` |
| Features | `feature/<short-description>` |
| Bug fixes | `fix/<short-description>` |
| Releases | `release/<version>` |

Always develop on the branch specified in the task instructions. Never push to
`main` or `master` directly. Open a pull request for all merges.

---

## Git Workflow

```bash
# Start work on a new branch
git checkout -b feature/my-feature

# Stage specific files (avoid blanket git add -A)
git add src/components/MyComponent.tsx

# Commit with a clear message
git commit -m "feat: add MyComponent with responsive layout"

# Push with upstream tracking
git push -u origin feature/my-feature
```

### Commit Message Format

Use [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <short summary>

[optional body]
```

Common types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`.

---

## Project Setup (to be completed)

When the tech stack is chosen and scaffolded, document the following here:

### Prerequisites

- [ ] Node.js version (add `.nvmrc` or `engines` field in `package.json`)
- [ ] Package manager (`npm` / `yarn` / `pnpm`)
- [ ] Any required global tools

### Install Dependencies

```bash
# Example — update once package.json exists
npm install
```

### Development Server

```bash
# Example — update once scripts are defined
npm run dev
```

### Build

```bash
npm run build
```

### Tests

```bash
npm test
# or
npm run test:watch
```

### Lint & Format

```bash
npm run lint
npm run format
```

---

## Directory Structure (to be completed)

Document the layout here once the project is scaffolded. Example for a
Next.js blog:

```
blog/
├── src/
│   ├── app/           # Next.js App Router pages
│   ├── components/    # Reusable UI components
│   ├── lib/           # Utility functions and shared logic
│   ├── styles/        # Global styles / Tailwind config
│   └── content/       # Markdown / MDX blog posts
├── public/            # Static assets
├── tests/             # Unit and integration tests
├── .env.example       # Required environment variables (no secrets)
├── next.config.ts     # Framework configuration
├── package.json
└── CLAUDE.md          # This file
```

---

## Environment Variables

Never commit real secrets. Use `.env.local` (git-ignored) for local values.
Document all required variables in `.env.example`:

```bash
# Example — update once env vars are known
DATABASE_URL=
NEXT_PUBLIC_SITE_URL=
```

---

## Code Conventions

These defaults apply until project-specific tooling (ESLint, Prettier,
TypeScript config) is committed and documents its own rules.

- **Language**: TypeScript preferred over plain JavaScript.
- **Formatting**: 2-space indentation, single quotes, trailing commas.
- **Imports**: Absolute imports preferred; avoid deep relative paths.
- **Components**: One component per file, named exports.
- **Naming**:
  - Files/directories: `kebab-case`
  - React components: `PascalCase`
  - Variables/functions: `camelCase`
  - Constants: `UPPER_SNAKE_CASE`
- **No unused code**: Remove dead code rather than commenting it out.
- **No over-engineering**: Solve the current problem. Avoid abstractions
  unless they are immediately used in 3+ places.

---

## Content / Blog Post Conventions

Document here once the CMS or content format is decided:

- File format (Markdown, MDX, CMS API, etc.)
- Required frontmatter fields
- Slug / URL conventions
- Image handling and optimization approach

---

## AI Assistant Guidelines

When working in this repository:

1. **Read before editing** — always read the relevant file before modifying it.
2. **Minimal changes** — make only the changes needed to fulfil the task.
3. **No speculative features** — do not add untasked functionality.
4. **Preserve conventions** — match the style of surrounding code.
5. **Update this file** — if you change the stack, tooling, or project
   structure, update the relevant section of this CLAUDE.md.
6. **Confirm before destructive ops** — ask before `rm -rf`, force-push,
   dropping databases, or other irreversible actions.
7. **Commit and push** — always commit work and push to the designated branch.

---

## Useful Commands Reference

```bash
# Git status
git status

# View recent commits
git log --oneline -20

# Check remote branches
git branch -a

# Fetch latest from remote
git fetch origin

# Check what changed
git diff HEAD
```

---

*This file will grow as the project evolves. Keep it accurate and concise.*
