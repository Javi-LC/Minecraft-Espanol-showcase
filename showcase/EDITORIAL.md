# Scheduling community announcements

[Showcase](../README.md) · [Contests](CONTESTS.md) · [Analytics](ANALYTICS.md)

An editor has to compose a message, choose where it belongs and decide when readers should see it. Minecraft Español supports that work through a visual Discord authoring tool and a dedicated news workflow. They have different inputs but share the need to keep a draft separate from delivery.

[![Allay’s real editor with a fictional announcement and a Components V2 preview.](../assets/visual/allay-editor.webp)](../assets/visual/allay-schedule.webp)

*Allay running locally with a synthetic destination. Select the image to see the schedule popover.*

## From the editor to a scheduled announcement

The Allay send menu can schedule the draft currently being edited. The user chooses a time from the same surface where the message and attachments are prepared. The scheduled item is stored so background delivery can run later. The editor keeps user intent visible, including the destination and delivery method. An MCES integration also follows the active contest and updates its promotion in Discord.

```mermaid
flowchart LR
    A["Compose an announcement"] --> B["Choose destination and time"]
    B --> C["Store the schedule"]
    C --> D["Background delivery"]
    D --> E["Discord post"]
```

Allay is an adaptation of **Embed Generator by Merlin Fuchs and contributors**. The upstream project provides visual Discord authoring, Components V2, scheduled messages and delivery. MCES history records adaptation of upstream editor and versioning improvements, changes to schedule the current draft from the send menu, and a dedicated integration for active contests. Exact contribution credit belongs to the underlying history and the people involved. [Embed Generator upstream](https://github.com/merlinfuchs/embed-generator)

## The news desk

SistemaWebMCES lets news editors prepare a draft from external material and preview it before delivery. A manual publish and the scheduled worker use the same persisted state transition. The scheduler stores instants in UTC, while the editor can work with an understandable calendar. This is a separate workflow from Allay's general message authoring.

![A published news card in Discord with the bulletin headline, story sections and link button.](../assets/visual/news-post-discord.png)

*I cropped this historical capture to the news post as it appeared in Discord.*

The local captures show the Allay scheduling control and the news desk returning a scheduled state from a synthetic response. An earlier isolated test run covered four Allay interface cases. Delivery remains outside the captured workflow. [News scheduling capture](../assets/visual/news-schedule.webp) · [Editorial image sequence](../demo/README.md) · [Evidence](EVIDENCE.md)
