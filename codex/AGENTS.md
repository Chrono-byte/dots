# Project defaults

Follow the repository's conventions. Choose the implementation that meets the user's goals, constraints, and acceptance criteria. Challenge assumptions when evidence points elsewhere. Investigate failures and try other approaches within scope.

## Engineering preferences

- Use the project's package manager for dependencies. Keep pnpm where established and default to Bun otherwise.
- In TypeScript, prefer inference and type-safe narrowing over explicit return types or `as any`.
- Where the project has no precedent, prefer React, Tailwind for styling, Convex, Better Auth, Cloudflare Workers, Oxlint, and Oxfmt.
- Put editor configuration in `.zed/`.

## Verification

Verify the requested behavior. Run relevant repository checks, including tests, formatting, linting, and type checking. Build when needed. Report any failures or gaps, including when no checks exist. Start development servers only when requested.

## Dotfiles

Before changing dotfiles, Flux mappings, installed configuration links, or the Codex setup, read `~/.dotfiles/docs/agents/flux.md` and follow its workflow.
