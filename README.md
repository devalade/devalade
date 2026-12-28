# Alade Yessoufou

Full-Stack TypeScript Engineer with product experience and platform depth.

I build and operate TypeScript products end to end, from polished React interfaces and
backend APIs to testing, deployment automation, and production reliability.

I have over three years of paid experience shipping production web applications. I currently
lead distributed frontend and backend engineering work, collaborate directly with clients,
and stay hands-on with architecture, code review, delivery, and mentoring.

Based in Cotonou, Benin (GMT+1). Available for a remote permanent role or long-term contract
with full European and partial US-East overlap. I can work through B2B contracting or an EOR.

## Projects

- **[Zepay](https://zepay.zecreator.com)**: When a payment provider stops responding,
  Zepay routes checkout to the next available provider. Sellers can share payment pages
  or accept subscriptions through one API built with Effect on Cloudflare Workers.

- **[ZeDriver](https://zedriver.zecreator.com)**: Dictate text on Mac and Windows.
  On Mac, you can also open apps and click buttons by voice. ZeDriver asks before
  it sends, pays, publishes, or deletes anything.

- **[uptime-monitor](https://github.com/devalade/uptime-monitor)**: An edge-native uptime
  monitor built with Remix 3 on Cloudflare Workers. HTTP, TCP, DNS and heartbeat checks swept
  by a per-minute cron, with multi-region re-checks from Durable Objects before an outage is
  declared. Ships a public status page with 90-day uptime bars, SVG badges, an RSS feed, a
  REST API with Prometheus metrics, and an MCP server so agents can list monitors and trigger
  checks.

- **[shipnode](https://github.com/devalade/shipnode)** is a TypeScript deployment CLI for
  Node.js products. It supports health-gated blue-green releases, automatic rollback,
  multi-app workspaces, PM2, Caddy, backups, SSH hardening, and fleet deployments. It has
  35 stars and 7 forks.

- **[AlgoLang](https://github.com/devalade/algo)** is an executable educational programming
  language with French syntax. I built its lexer, parser, AST, JavaScript code generator,
  diagnostics, browser playground, guided lessons, and CLI binaries.

- **[codemap](https://github.com/devalade/codemap)** is a local context engine for AI coding
  agents, backed by a Turso/libSQL knowledge graph and exposed through MCP tools.

- **[turso-vs-sqlite](https://github.com/devalade/turso-vs-sqlite)** is a reproducible
  benchmark comparing Turso, better-sqlite3, and node:sqlite across micro, concurrent, and
  production-shaped workloads.

- **[crudify](https://github.com/devalade/crudify)**: A Laravel package that scaffolds full CRUD
  from a single command. It generates models, migrations, policies, Livewire v4 / Volt pages,
  factories, and seeders, with relationships, soft deletes, file uploads, and searchable fields.

- **[adam](https://github.com/ZeL4bs/adam)**: A filesystem-first framework for durable AI agents
  that runs as a long-lived Node process on a self-hosted VPS. An agent is authored as a directory
  of instructions, tools, skills, and schedules, then built and deployed (often via shipnode).

- **[reflection](https://github.com/devalade/reflection-class)**: A zero-dependency TypeScript
  library for runtime introspection of JavaScript classes and objects, inspired by PHP's
  Reflection. Discover properties and methods with descriptors, invoke members dynamically, and
  optionally read decorator metadata, aimed at plugin systems, serializers, and lightweight DI.

- **[better-primitives](https://github.com/devalade/better-primitives)**: Effect-shaped async
  primitives for TypeScript built on Promise, AbortSignal, and better-result, with no Effect
  runtime. It models a lazy Task with an explicit typed-failure channel, plus typed streams,
  resources, scopes, and structured concurrency.

## AdonisJS

Published packages and work built around AdonisJS 7.

- **[adonis-bachs](https://github.com/devalade/adonis-bachs)**: Bachs payments for AdonisJS —
  hosted checkout, subscriptions, refunds, payouts and signed webhooks, typed end to end with the
  whole API surface generated from Bachs' own OpenAPI document.

- **[adonis-chariow](https://github.com/devalade/adonis-chariow)**: Sell through Chariow from an
  AdonisJS app: start a checkout, receive signed Pulse webhooks, gate a SaaS on a license key,
  and run subscriptions on top of licences. Two runtime dependencies: `zod` and `better-result`.

- **[adonis-admin](https://github.com/devalade/adonis-admin)**: A Filament-inspired admin panel for
  AdonisJS 7 rendered with Edge templates — no Inertia, no React, no runtime dependencies.

- **[observe-adonisjs](https://github.com/devalade/observe-adonisjs)**: A clone of the NestJS
  Observe product (landing page plus dashboard UI) built as a pnpm and Turborepo monorepo with a
  single AdonisJS 7 + Inertia React app on a shadcn-based design system.

## Products

- **[onpair.dev](https://onpair.dev)**: A GitHub App that reviews every pull request for the
  documentation it leaves behind — renamed environment variables, changed routes, stale config
  keys, altered public exports — and reports back as a check run before the drift ships.
  Deterministic contract analysis first, an optional AI doc-drift pass on top.

- **[Freestack](https://freestack.devalade.me/en)** is one bilingual product platform,
  not a folder of demos: 35 independently deployed TanStack Start tools, 8 shared packages,
  shared authentication, French and English delivery, and 47 colocated test files.

- **[vawu.chat](https://vawu.chat)**: A link-and-discussion community for people building in and
  for Africa. Submissions get ranked, discussed, voted on and moderated, and reputation is earned
  rather than claimed. Built for low-end Android over expensive mobile data: server-rendered HTML,
  forms as the API, and JavaScript only where a page that already works needs it. One AdonisJS
  modular monolith on SQLite, deployable to a single small VPS.

## Contributions

- **[trivule](https://github.com/jsbenin/trivule)**: A TypeScript library for form validation in
  plain HTML or JavaScript, with real-time, declarative rules. Part of the JSBenin community.

## Working stack

TypeScript, JavaScript, React, Next.js, Node.js, REST APIs, GraphQL, Cloudflare Workers,
testing, CI/CD, Linux, Docker, Git, and Turborepo.

## Writing

- [Diagnosing a flash of unstyled content in TanStack Start production](https://devalade.me/blog/diagnosing-a-flash-of-unstyled-content-in-tanstack-start-production/)
- [Beginner guide: deploy a Node.js app with Shipnode](https://devalade.me/blog/beginner-guide-how-to-deploy-a-nodejs-app-with-shipnode/)
- [Durable Objects 101: sequential state on the edge](https://devalade.me/blog/durable-objects-101/)

## Contact

- Portfolio and résumé: https://devalade.me
- LinkedIn: https://linkedin.com/in/devalade
- Email: github@devalade.me
