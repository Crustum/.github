## About

**Crustum** is a growing family of CakePHP plugins that extend the framework for real application work: queues, notifications, broadcasting, OAuth, search, scheduling, AI tooling, and more. Each package follows CakePHP conventions so it drops into your app without fighting the framework.

The name comes from Latin *crustum* — “cake” or “pastry” — a nod to CakePHP. That same Latin thread runs through many plugin names: short, memorable labels for focused tools.

## Plugins

The catalog keeps expanding. All plugins are documented under [crustum.github.io/docs](https://crustum.github.io/docs/).

### AI, Agents & LLM

- [**Ai**](https://github.com/Crustum/cakephp-ai) — Unified API for AI providers (OpenAI, Anthropic, Gemini, Azure, Bedrock, Groq, xAI, DeepSeek, Mistral, Ollama, OpenRouter) with agents, tools, sub-agents, structured output, images, audio, embeddings, streaming and queued runs
- [**AiDialog**](https://github.com/Crustum/cakephp-ai-dialog) — Multi-platform chat bots, with optional AI agents (Slack, Telegram, GitHub, GitLab, Teams, RocketChat, web and terminal drivers, agent tools and tool approvals)
- [**AiInteraction**](https://github.com/Crustum/ai-interaction) — UI-agnostic interaction contracts for AI agents (slash commands, turns, sessions, history, preferences)
- [**AiNexus**](https://github.com/Crustum/ai-nexus) — Browser dev dashboard for agents (playground with streaming, tool inspection, history)
- [**AiObservability**](https://github.com/Crustum/ai-observability) — AI observability for crustum/cakephp-ai agents (traces, spans, token usage and estimated costs in a dashboard)
- [**AiTui**](https://github.com/Crustum/ai-tui) — Terminal chat screen for agents (streaming answers, slash commands, history)
- [**Essentia**](https://github.com/crustum/essentia) (*essentia* — essence) — Agent-optimized compact output for PHPUnit, PHPStan, and related tools
- [**Ignis**](https://github.com/Crustum/ignis) (*ignis* — fire) — AI guidelines, agent skills, and CakePHP development tooling
- [**Mcp**](https://github.com/Crustum/mcp) — Model Context Protocol servers and tools for CakePHP
- [**Panifex**](https://github.com/Crustum/panifex) — Autonomous coding-agent backend (reads codebase, edits files, runs tests, reviews PRs)

### Data, Search & Validation

- [**Explorator**](https://github.com/Crustum/explorator) (*explorator* — explorer) — Driver-based full-text, semantic, vector and embeddings search (database, Algolia, Meilisearch, Typesense)

### Developer Experience & Core

- [**AttributeResolver**](https://github.com/Crustum/cakephp-attribute-resolver) — PHP attribute discovery and resolution with caching and DI integration for CakePHP 5.x
- [**DevConsole**](https://github.com/Crustum/cakephp-dev-console) — Local dev runner + log watcher (processes, log tail + TUI)
- [**Inspector**](https://github.com/Crustum/inspector) (*inspector* — examiner) — Package and stack detection for CakePHP projects
- [**Investigator**](https://github.com/Crustum/investigator) — Static analysis metadata (classes, methods, types, Table schemas, Entity shapes)
- [**JsonSchema**](https://github.com/Crustum/json-schema) — Fluent JSON Schema builder for PHP
- [**Prompts**](https://github.com/Crustum/prompts) — Interactive CLI prompts for CakePHP Console
- [**PluginManifest**](https://github.com/crustum/PluginManifest) — Publish and install plugin assets the same way every time
- [**Scrutator**](https://github.com/Crustum/scrutator) — Codebase introspection (routes, entities, enums, broadcasts, forms, env, Inertia data)
- [**StructarmedCakephp**](https://github.com/Crustum/structarmed-cakephp) — StructArmed preset for CakePHP conventions (layer isolation, naming, safety rules)
- [**Viator**](https://github.com/Crustum/viator) — Type-safe TypeScript generated from routes, entities, forms, enums, broadcasts

### Monitoring, Debugging & Performance

- [**Audit**](https://github.com/Crustum/Audit) — Diagnoses configuration, environment, and infrastructure problems before they reach users
- [**DebugBar**](https://github.com/Crustum/debug-bar) — Debugging toolbar and inspector (requests, SQL, timeline, cache, logs, MCP tools)
- [**Rhythm**](https://github.com/Crustum/rhythm) — Real-time application performance monitoring (requests, queries, queues, cache, exceptions) with live dashboard
- [**Speculum**](https://github.com/Crustum/speculum) (*speculum* — mirror) — Debug insight into requests, queries, jobs, mail, and more
- [**Stimulus**](https://github.com/Crustum/stimulus) — Serve CakePHP on FrankenPHP, RoadRunner, Swoole / Open Swoole with long-lived workers

### Notifications

- [**Notification**](https://github.com/Crustum/Notification) — Multi-channel delivery (mail, database, broadcast, Slack, Telegram, and more)
- [**NotificationUI**](https://github.com/Crustum/NotificationUI) — Notification bell / center UI with live updates
- [**BroadcastingNotification**](https://github.com/Crustum/BroadcastingNotification) — Broadcasting channel for Notification
- [**RocketChatNotification**](https://github.com/Crustum/RocketchatNotification) — Rocket.Chat channel for Notification
- [**SevenNotification**](https://github.com/Crustum/SevenNotification) — Seven.io SMS channel for Notification
- [**SlackNotification**](https://github.com/Crustum/SlackNotification) — Slack channel for Notification
- [**TelegramNotification**](https://github.com/Crustum/TelegramNotification) — Telegram channel for Notification

### ORM & ODM
- [**JsonField**](https://github.com/Crustum/cakephp-json-field) — JSON column as nested-entity store with per-path types, SQL filtering, and atomic updates (PostgreSQL, MySQL, SQLite)
- [**Mongo**](https://github.com/Crustum/cakephp-mongo-odm) — MongoDB ODM with ORM parity (collections as tables, documents as entities, associations, aggregation pipelines, migrations, SQL–Mongo bridge)

### Queues, Scheduling & Workflows

- [**BatchQueue**](https://github.com/crustum/batch-queue) — Batch, chain, and coordinate jobs on CakePHP Queue (parallel, sequential, sagas)
- [**Queue**](https://github.com/Crustum/cakephp-queue) — Dispatchable job helpers on top of cakephp/queue
- [**Scheduling**](https://github.com/Crustum/cakephp-scheduling) — Fluent task scheduling with cron-style APIs
- [**Temporal**](https://github.com/Crustum/cakephp-temporal) — Durable, distributed workflow orchestration

### Real-time & Broadcasting

- [**BlazeCast**](https://github.com/crustum/blazecast) — Self-hosted WebSocket server (Pusher protocol)
- [**Broadcasting**](https://github.com/Crustum/Broadcasting) — Real-time event broadcasting (Pusher, Redis, Mercure SSE drivers)
- [**MercureBroadcasting**](https://github.com/crustum/mercure-broadcasting) — Mercure SSE broadcaster driver for Broadcasting

### Web, HTTP & Auth

- [**InertiaCakephp**](https://github.com/Crustum/inertia-cakephp) — Inertia.js server-side adapter (pages, shared/partial props, Precognition validation, SSR)
- [**InertiaUI**](https://github.com/Crustum/inertia-ui) — Inertia bake-and-scaffold companion (controllers, Vue/React pages, frontend runtime)
- [**Meta**](https://github.com/Crustum/Meta) — Fluent document-head management (title, meta, Open Graph, canonical, robots, structured data)
- [**Saloon**](https://github.com/Crustum/saloon) — Saloon v4 HTTP client integration for CakePHP 5
- [**Tessera**](https://github.com/Crustum/tessera) (*tessera* — token / mosaic tile) — OAuth2 server for CakePHP

Browse everything under [github.com/crustum](https://github.com/crustum) and the [docs](https://crustum.github.io/docs/).

## Mission

Ship reliable, well-documented plugins that solve problems developers actually hit. Stay close to CakePHP 5.x practices, keep APIs clear, and keep contributing to the open-source CakePHP ecosystem.

---

**Built with ❤️ for the CakePHP community**
