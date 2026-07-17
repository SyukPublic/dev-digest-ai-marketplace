# engineering-paved-path

Curated, project-agnostic engineering skills for the modern TypeScript stack: React, Next.js, Fastify, onion architecture, testing, TypeScript, and security. One installed source of truth that other plugins and agents can build on instead of copying skill content around.

## Skills

| Skill | What it covers |
| ----- | -------------- |
| `react-best-practices` | React component correctness: purity, hooks usage, memoization, keys, derive-don't-store, common runtime pitfalls. |
| `react-frontend-architecture` | Where frontend code lives and how it is split: feature-based structure, colocation, import boundaries, barrel files, naming conventions. |
| `react-testing-library` | Testing React UIs the Testing-Library way: accessible queries, userEvent, MSW, integration-first test structure. |
| `next-best-practices` | Next.js App Router: RSC boundaries, file conventions, data patterns, metadata, images/fonts, error handling, hydration, bundling. |
| `fastify-best-practices` | Fastify server rules: plugins, routes, schemas, hooks, decorators, auth, logging, error handling, performance, testing. |
| `onion-architecture` | Onion architecture for TypeScript backends: dependency direction, layers, ports and adapters, repositories, composition root, mechanical enforcement. |
| `security` | Application security review: input validation, authn/authz, secrets handling, injection, OWASP-aligned checklists and examples. |
| `typescript-expert` | Advanced TypeScript: type-level programming, compiler performance, migration strategies, monorepos, tooling, plus a bundled diagnostic script. |

## Usage from other plugins and agents

Once installed, these skills are exposed under this plugin's namespace. Other plugins, agents, and spawn prompts should invoke them in the namespaced form:

```
engineering-paved-path:<skill-name>
```

For example: `engineering-paved-path:onion-architecture`, `engineering-paved-path:typescript-expert`, `engineering-paved-path:security`.

## Installation

Install from this marketplace:

```
/plugin install engineering-paved-path
```

This plugin has no dependencies. Other plugins in this marketplace (e.g. spec-driven development workflows and architecture-review tooling) declare a dependency on it and expect it to be installed first.
