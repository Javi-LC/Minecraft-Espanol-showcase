# Technology ecosystem

[Showcase](../README.md) · [Contests](CONTESTS.md) · [Analytics](ANALYTICS.md) · [Editorial](EDITORIAL.md)

Minecraft Español has several interfaces with different jobs. Members participate in Discord and Minecraft. Administrators and editors work in a browser. Services carry a decision across those surfaces, keep the state of the workflow and handle delivery.

![Logical map of web, Discord, contest, analytics and editorial workflows.](../assets/workflows.svg)

## Where the products connect

| Workflow | Interface and technology | Architectural decision |
| :--- | :--- | :--- |
| Contests and rewards | SistemaWebMCES uses React and Go/Fiber. Enderman runs Python services and renders the workflow in Discord. | The web panel records the contest and its work in MongoDB. Enderman can reconcile an update with an edition's revision. Allay reads the active contest to keep promotion aligned with the edition. |
| Community analytics | Enderman aggregates observations. The React dashboard reads aggregated data through Go. | Persist observations by time window and carry coverage into comparisons and exports. Keep membership, voice presence and monthly participation as separate measures. |
| Editorial operations | Allay adapts Embed Generator with React and Go, a separate PostgreSQL store and S3-compatible media storage. The news desk runs in SistemaWebMCES. | Keep authoring and delivery separate. Allay persists scheduling and message intent in its own domain. The news publisher uses a persisted delivery state for manual and scheduled publication. |
| Moderation and community support | Creeper exposes tickets, appeals and staff actions in Discord. | Model a request and its resolution independently of any single message. Preserve workflow state for the team. |
| Voice and music | Enderman manages temporary rooms. Separately running Python workers use Lavalink for playback and Redis for coordination. | Give playback its own lifecycle so it can recover independently of the interaction used to control it. |
| Language and play | Aldeano Inteligente supports Minecraft questions in Spanish. Slime provides contextual and image translation. The Eventos work includes a modular Paper foundation and links to game experiences. | Use specialised services for different user tasks. Shulker and ChatForge provide complementary bridges or tooling for particular game workflows. |

## Shared foundations

**Base** provides runtime helpers for the Python applications and shared container orchestration. Persistent stores are chosen by domain. MongoDB holds community workflows and observations, Redis supports coordination and temporary state, and PostgreSQL supports Allay's versioned editorial data. GitHub Actions records build and deployment history. A running service, a workflow result and a source revision answer different operational questions.

Users interact with the product through supported web, Discord or game interfaces. The diagrams describe their logical relationships. [Evidence and credits](EVIDENCE.md)
