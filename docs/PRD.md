# AI Story Studio — Product Requirements Document

**Status:** Current product specification, based on the repository as of 2026-10-18. This documents implemented behavior; it is not a promise of future features.

## 1. Product in one minute

AI Story Studio is a local-first tool for creating narrated motion-video stories in Khmer or English. A creator organizes work into projects, chooses a story category and settings, generates an original script or supplies their own, edits the scenes, and renders a downloadable MP4. The same workflow is available through a browser UI, REST API, and MCP tools for AI agents.

The app is designed for both individual stories and large batches. A database-backed queue separates slow provider calls and rendering from the request that starts them.

## 2. Users and jobs to be done

| User | Need | Product outcome |
| --- | --- | --- |
| Story creator | Make a narrated short video from a category or existing script | Editable scenes and a final MP4 |
| Batch creator | Produce many distinct stories without repeating a seed combination | Reserved unique blueprints and independent generation jobs |
| Operator | Choose working text, image, audio, and video services | Database-backed provider and voice configuration |
| AI agent | Create, inspect, edit, and render stories programmatically | MCP tools or REST endpoints with shared validation |

## 3. Core workflow

1. Create a **project** to group stories and files.
2. Select a **category**. A generated story reserves one combination of theme, setting, protagonist, twist, and tone. A supplied script still creates a story record and reserves a blueprint.
3. Set scene count, target duration, language, aspect ratio, image style, provider overrides, voice, and optional subtitle and timing controls.
4. Generate a **script**. The selected text provider returns a title, synopsis, moral, and scenes with text, narration, image prompt, and motion. For a supplied script, the provider adapts that text into scenes.
5. Review and edit scene text, narration, image prompts, motion, and duration. Settings and scene changes are saved to SQLite.
6. Render assets: images and narration can run in parallel; subtitles depend on narration; clips use the image and audio; the final step concatenates all scene clips.
7. Preview or download the final MP4. Inspect jobs and errors, then rerun selected steps or scenes when needed.

## 4. Functional requirements and current acceptance criteria

### Projects and categories

- The user can create, list, and delete projects. Generated files live under a project folder.
- The app seeds seven built-in categories on first start: horror story, love story, motivation, philosophy, quotes, folklore, and kid story. Categories are stored in SQLite and can be edited or extended.
- A category defines five seed pools, style suggestions, and story/image prompt templates. Its capacity is the product of the pool sizes; the UI/API reports capacity and story count.
- The story prompt must include all five seed placeholders; the image prompt must include the scene-prompt placeholder. A category with stories cannot be deleted or have its ID changed.
- The blueprint fingerprint is unique across the database. Exhausting a category's combinations produces an error instead of reusing one.

### Story creation and editing

- A story can start from a generated blueprint or a user-supplied script of 20–50,000 characters.
- Defaults are six scenes, 60 seconds total, Khmer narration, 9:16 aspect ratio, and “Cinematic Realistic” image style.
- Supported narration languages are `km` and `en`; aspect ratios are `9:16`, `16:9`, and `1:1`.
- A story has `draft`, `generating`, `scripted`, `rendering`, `done`, or `failed` status. Its scene count, text, narration, image prompt, motion, and duration can be inspected and edited.
- The creator can redistribute the target story duration across existing scenes, regenerate the script, and select providers separately for text, image, audio, and video.

### Rendering and delivery

- Rendering supports `images`, `audios`, `subtitles`, `videos`, and `final` steps. Requests can choose steps, force regeneration, target scene IDs, and set per-render concurrency from 1 to 8.
- Existing scene assets are reused unless `force` is true. Audio regeneration invalidates stored subtitle timing. Subtitles are timed from narration audio and can be burned into clips using a selected style.
- Scene timing options can fit a clip to narration or narration to a clip; scenes can also use random camera motion.
- Final assembly requires every scene to have a clip. The app stores a `story.json` manifest and serves generated files at `/files/...` for preview and download.
- A failed render reports an error while retaining successful scene assets from completed tasks, allowing selective retry.

### Batch work and jobs

- A batch request accepts 1–5,000 stories. It reserves blueprints while creating drafts, then queues a separate `generate-story` job for each draft. Rendering can be queued after each successful script.
- Jobs are persisted in SQLite, have progress and error fields, and are visible in the Jobs page and API. Stale `running` jobs are requeued when a worker starts.
- The HTTP server exposes job updates by server-sent events. The API and MCP process each start their own job worker when launched.

### Providers and voices

- Provider records are stored in SQLite by kind (`text`, `image`, `audio`, `video`), with a driver type, immutable story-facing slug, enabled state, default flag, and driver settings. Secrets are masked in API responses.
- Current drivers include agent CLIs, Gemini, Edge TTS, local ffmpeg motion, Gradio connections, and MCP media tools. Gradio connections can fall back through an ordered list.
- Audio providers that support custom voices can use cloned reference audio or a text-designed voice. A story's voice choice must match its selected voice mode.
- Provider changes affect the running HTTP server immediately. A separately running MCP server must restart to load updated provider records.

### Interfaces

- The web UI provides Dashboard, Projects, Story, Jobs, Categories, and Providers pages.
- The REST API is rooted at `/api`; `/health` reports server health. The MCP server exposes story, project, category, provider, voice, rendering, and job tools over stdio.
- Validation schemas are shared through `@ai-story/core`, so new inputs should retain consistent API and MCP behavior.

## 5. Data and system boundaries

| Data | Source of truth | Notes |
| --- | --- | --- |
| Projects, categories, providers, voices, stories, scenes, jobs | SQLite at `storage/ai-story.sqlite` by default | Schema changes use append-only migrations |
| Images, audio, subtitle timing, scene clips, final video, manifest | `storage/<project-slug>/<story-slug>/` | Asset paths in SQLite are relative to storage root |
| Initial provider settings | `.env` and built-in seed configuration | Imported once; later provider edits belong in the database |
| Generated media | Selected external/local providers and ffmpeg | Availability and output quality depend on those services |

The app runs on Bun. The HTTP server uses Hono, the web app uses React/Vite, and core logic lives in `packages/core`. Local rendering requires `ffmpeg` and `ffprobe` on `PATH`.

## 6. Quality expectations

- **Uniqueness:** no persisted story reuses a category blueprint fingerprint.
- **Recoverability:** queued jobs survive a restart; completed scene assets remain available after a partial render failure.
- **Editability:** scripts and scenes can be reviewed before rendering, and individual render stages can be rerun.
- **Traceability:** story status, job progress, provider selection, errors, and asset paths remain inspectable.
- **Consistency:** REST, MCP, and web flows use the same core services and validation rules.

## 7. Current constraints and open product decisions

- The repository implements a local tool. The HTTP routes shown in the code have no authentication layer, so a public deployment needs an access-control design.
- “Thousands” describes batch intent, not a throughput guarantee. Provider availability, rate limits, video rendering time, disk capacity, and configured worker concurrency govern actual output.
- The product has no stated publishing destination, collaboration roles, billing, moderation workflow, or performance SLO in the repository. Treat those as future decisions, not existing requirements.
- Generated output needs human review when factual accuracy, cultural fit, pronunciation, or visual consistency matters.

## 8. Definition of done for changes

A change is complete when its UI/API/MCP behavior matches the relevant requirement, shared schema and persistence changes are handled, the relevant `bun run typecheck` and tests pass, and this PRD plus the [agent handoff](AGENT_HANDOFF.md) are updated if the product contract or workflow changed.
