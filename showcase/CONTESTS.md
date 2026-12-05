# Running a contest from draft to podium

[Showcase](../README.md) · [Analytics](ANALYTICS.md) · [Editorial](EDITORIAL.md)

A recurring building contest has two audiences. Organisers need to prepare and review an edition. Members need to know what to build, when to submit and what happened to their entry. In Minecraft Español, both paths belong to the same contest.

## The organiser's view

The web editor separates a draft, its schedule and its publication. The organiser can prepare category, instructions and dates and preview the announcement before opening entries. Keeping the current edition and the next edition distinct lets the team work ahead while the active contest retains its own dates and entries. Enderman keeps the recurring Discord event in sync and Allay can promote the active edition.

![Actual contest editor on a local run. A fictional Bridges of the Valley edition is selected.](../assets/visual/contest-compose.webp)

*Actual SistemaWebMCES interface, captured locally with a fictional edition and intercepted API responses. The screenshot shows the editor. The later stages are also captured from the real review interface with staged exercises. [Review and results](../demo/README.md)*

## The participant's view

After publication, participants can submit their work and receive progress notifications. Staff review and score entries. The system can produce a podium and reflect progress in levels and profiles. A reward that requires a claim remains visible as pending while progression already applied by the system has its own record.

| Stage | What the product records or shows |
| :--- | :--- |
| Prepare | Edition definition, dates and preview |
| Open and submit | Active edition, submission and participant-facing state |
| Review | Review decision, score and pending entries |
| Publish results | Podium, eligible progression and claimable rewards |

## The published podium

![Header of a historical Minecraft Español contest podium post in Discord.](../assets/visual/contest-podium-discord.png)

*I included the header of a published podium in Discord. The crop ends above the participant entries.*

## Why the state is separate from the message

The admin panel writes definitions and work to persistent storage. Enderman performs the Discord updates and reconciles the rendered revision with the stored contest. Recording the effect of awarding experience with the experience update helps retries preserve the result. A recorded incident showed the value of keeping the contest and its Discord projections separate. Organisers could continue with the same stored entries and scores after a visible review item was lost. This is a historical observation, with the fix and its later deployment continuity tracked independently.

A real edition with public-ready assets would help explain what changed for the team and participants. Until then, the interface capture and the walkthrough use fictional data. [Contest image sequence](../demo/README.md) · [Evidence](EVIDENCE.md)
