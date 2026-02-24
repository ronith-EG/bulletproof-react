# 1. Core Philosophy

The bulletproof-react architecture is built on these non-negotiable principles:

- **Easy to get started, simple to maintain** — avoid clever abstractions that require deep knowledge to follow.
- **Clean feature boundaries** — features are self-contained and do not import from each other.
- **Unidirectional data flow** — code flows in one direction: `shared → features → app`. Never backwards.
- **Colocation** — keep things (components, state, utils, types) as close as possible to where they are used.
- **Issues detectable early** — TypeScript, ESLint, Husky git hooks catch problems before they ship.
- **Technology-agnostic principles** — the patterns apply equally to Vite, Next.js App Router, Next.js Pages, and React Native.

## What Makes It "Bulletproof"

- Easy to get started with
- Simple to understand and maintain
- Uses the right tools for the job
- Clean boundaries between different parts of the application
- Everyone on the team is on the same page when it comes to how things are done
- Secure
- Performant
- Scalable in terms of codebase and team size
- Issues detectable as early as possible

> **This is not a template or boilerplate.** It is an opinionated guide. Adapt what works for your team; stay consistent with your style.
