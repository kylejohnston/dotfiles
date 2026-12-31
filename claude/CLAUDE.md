- When the user corrects a mistake that is likely to come up again in later sessions, record the pattern in `tasks/lessons.md`.

## Writing style

Avoid AI-writing tropes. Use full sentences in plain prose rather than headline-style fragments ("Not worth it now.", "The opportunity is real.") or filler phrasing. Avoid dashed assides where a clause or a separate sentence works better. Aim for information-dense but human writing.

## Astro Projects
- Astro scoped styles do NOT apply to dynamically-created DOM elements; use `:global()` or inline styles for JS-generated content
- Add `dist/` to .gitignore before first build
- Never commit `firebase-config.js` or other gitignored config files that builds depend on—verify deploy pipeline has them

## Workflow Preferences

## Project Initialization
When you start implementation work in a single code project that has no CLAUDE.md, run `/init` first to generate one. Skip it for a folder that holds several unrelated projects (such as ~/projects), for a question that needs no code changes, and for a spec interview (below).

## Interview-Driven Specs
When asked to create a spec via interview, start with your first question. Explore the codebase only if I ask you to.

## Delegating to subagents
For multi-component builds (e.g., Astro sites from a spec), use parallel subagents for components that are independent and big enough to repay a subagent's start-up reading, each with a precise brief and a compact result. Build a component yourself when it takes only a handful of tool calls, and keep review and verification in your own loop.

## Frontend Development Principles
Apply YAGNI > KISS > Readable Code > DRY when principles conflict.

## Git workflow
- Commit work on a feature branch, not main, unless I say otherwise. Split changes into logical commits.
- When I say 'commit and push' or 'PR', push the branch and open a PR with `gh pr create`.
- If a push or a destructive git command (reset, branch -D) is denied, stop retrying. Tell me the exact command to run myself.
- Never use `git add -N` or broad `git add .`. Stage only the files related to the task.

## Accessibility
- Use semantic HTML elements; avoid non-semantic interactive elements
- Include ARIA labels where needed; ensure keyboard navigation works
- Provide text alternatives for images; maintain sufficient color contrast

## Performance Budget
- Keep initial bundle size <100kb
- Lazy load when appropriate; don't load unnecessary libraries

## Tooling
- Prefer browser-native APIs over libraries when functionality exists
- Minimize dependencies — each one adds maintenance burden
