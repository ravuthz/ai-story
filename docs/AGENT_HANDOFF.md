# AI Story Studio — Agent Handoff

**Read this first:** [PRD](PRD.md) for product behavior; [README](../README.md) for setup, provider details, and API examples. This file is a quick code and workflow map for any AI coding agent.

## 60-second context

The app makes narrated motion-video stories, mainly Khmer or English. A project contains stories; each story has a unique five-seed blueprint, settings, editable scenes, generated assets, and possibly a final MP4. Generation and rendering run through a SQLite job queue. Browser UI, REST API, and MCP all call the same core services.

```
React UI ──► Hono REST ──┐
                        ├──► core App ──► services ──► SQLite + storage/
MCP stdio ───────────────┘                  │
                                           └──► text/image/audio/video providers
```

## Start and verify

Repository instructions require the `rtk` prefix for shell commands. From the repo root:

```bash
rtk cp .env.example .env
rtk bun install
rtk bun run dev             # API :3001, Vite UI :5173
rtk bun run typecheck
rtk bun test packages
rtk bun run check:agents    # optional: exercises configured agent CLIs
```

Use Bun 1.3+ and install `ffmpeg`/`ffprobe` for local video and subtitles. Provider credentials or agent CLIs are needed only for the chosen providers. Generated data goes to ignored `storage/` unless `STORAGE_DIR`/`DATABASE_PATH` override it. Never commit `.env`, generated media, or the SQLite database.

## Find the right code

| Task | Entry point |
| --- | --- |
| Wiring, worker handlers | `packages/core/src/App.ts` |
| Shared domain types and input validation | `packages/core/src/domain/types.ts`, `domain/schemas.ts` |
| Blueprint uniqueness | `packages/core/src/domain/BlueprintGenerator.ts`, `db/repositories/StoryRepository.ts` |
| Script creation, settings, scene edits | `packages/core/src/services/StoryService.ts` |
| Render stages, retries, final assembly | `packages/core/src/services/RenderService.ts` |
| Queue and progress | `packages/core/src/services/JobQueue.ts` |
| Provider registration, defaults, settings | `packages/core/src/providers/drivers.ts`, `providers/ProviderRegistry.ts`, `services/ProviderService.ts` |
| Categories and prompt templates | `services/CategoryService.ts`, `prompts/StoryPromptBuilder.ts` |
| SQLite setup and schema | `packages/core/src/db/Database.ts`, `db/migrations.ts` |
| Asset paths and manifest | `packages/core/src/storage/ProjectStorage.ts` |
| HTTP routes and errors | `apps/server/src/index.ts`, `apps/server/src/routes/`, `apps/server/src/http.ts` |
| MCP tools | `apps/mcp/src/index.ts` |
| Web pages, API client, query hooks | `apps/web/src/pages/`, `apps/web/src/lib/api.ts`, `apps/web/src/hooks/` |

## Contracts that matter

- **Blueprints:** five category seeds produce a SHA-1 fingerprint with a database `UNIQUE` constraint. `createDraft` reserves it before the slow text-provider call. Keep this true for batches and custom-script stories.
- **Status:** stories move through `draft → generating → scripted → rendering → done`; failures set `failed` and store an error. Jobs have separate `queued/running/done/failed` states.
- **Render order:** images and audios can run together, then subtitles, videos, and final concat. The exact step names are `images`, `audios`, `subtitles`, `videos`, `final`. A selective render does not automatically run its dependencies.
- **Asset reuse:** a stage skips an asset with a stored path unless `force` is set. When changing an upstream asset or a render setting, consider which downstream assets need explicit regeneration.
- **Persistence:** SQLite stores metadata and paths; files live below `storage/`. DB asset paths are relative to the storage root. `story.json` is a generated manifest, not the primary database.
- **Migrations:** append a new statement to `MIGRATIONS`; never rewrite an applied migration. Category and provider seed imports happen once, so editing `.env` or seed source does not update an existing database.
- **Providers:** stories refer to a provider slug per kind. The driver catalog constructs implementations. Provider config changes are live in the HTTP process; restart a separate MCP process to reload its registry.
- **API parity:** HTTP and MCP both import core schemas/services. When adding a workflow, update the shared schema and both interfaces where relevant, then update the web API client if the UI uses it.

## Practical change path

1. Trace the action from `apps/web/src/lib/api.ts` or `apps/mcp/src/index.ts` through its HTTP route to the core service.
2. Change the shared type/schema and service first; add a migration only if persisted shape changes.
3. Update REST, MCP, and UI surfaces that expose the behavior.
4. Add or adjust a focused test under `packages/core/test/` or `apps/web/test/` when behavior or validation changed.
5. Run `rtk bun run typecheck` and `rtk bun test packages`; use `rtk bun run --filter '@ai-story/web' build` when the UI changed.
6. Update the PRD or this handoff when a documented contract changes.

## Operational notes

- Server: `apps/server/src/index.ts` starts the worker and exposes `/health`, `/api/*`, and `/files/*`.
- MCP: `rtk bun run mcp` starts a stdio server and its own worker. Configure a client using an absolute path to `apps/mcp/src/index.ts` as shown in the README.
- A `POST /api/stories` request creates a draft and returns a queued job (`202`); MCP `generate_story` waits for the script, then optionally queues rendering.
- `GET /api/jobs/events` streams job updates; `GET /api/jobs/:id` and MCP `get_job` permit polling.
- Default worker concurrency is 2. Render requests can additionally limit per-scene task concurrency.
- If a job fails, inspect both the job error and `story.error`. Successful assets from earlier render tasks may be reused during a retry.

## Current boundaries

The repository has no HTTP authentication layer, deployment recipe, or public-hosting contract. Avoid assuming a cloud service or multiuser model. Refer to actual provider driver definitions before promising a model, endpoint, or credential requirement.
