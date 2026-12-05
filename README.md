# Minecraft Español

![Minecraft Español in four figures. Approximately 168,000 members as of 5 December 2026, 189.7% membership growth since the handover, a team of 25, and a technology rebuild started in February 2026.](assets/cover.svg)

I lead Minecraft Español, an international community for people who play, create and organise around Minecraft in Spanish. The community began around 2019. When I took over around 2020, it had about **58,000 members**. By December 2026, membership had reached around **168,000**. My work spans product, engineering and day-to-day operations.

**Javi · Owner & Product Lead**

[Product walkthroughs](#product-walkthroughs) · [Case studies](#case-studies) · [Product design](#product-design--user-research) · [Technology](#technology-ecosystem) · [My role](showcase/CONTRIBUTIONS.md)

## Why I rebuilt the stack

For years, we relied on limited hosting and a handful of third-party tools. As the team took on more recurring work, I wanted us to be able to change the tools when the work changed. In February 2026, I began rebuilding the stack. My Computer Engineering studies and AI-assisted development made it practical to take on more of the engineering ourselves.

The rebuild grew out of work the team already did, including running contests, publishing announcements and supporting members. Those workflows now give us a way to turn a product decision into a change we can design, ship and maintain.

## Product walkthroughs

### From contest draft to community results

[![The contest editor with a real message preview and fictional competition data.](assets/visual/contest-compose.webp)](assets/visual/contest-compose.webp)

I use the contest workspace to review what members will see before an edition opens. The same workspace follows the entries through review and results. [Entry review](assets/visual/contest-review.webp) · [Results and progression](assets/visual/contest-results.webp) · [Published podium header](assets/visual/contest-podium-discord.png)

### Inside the editorial tools

[![Allay’s Components V2 editor alongside a live preview of a fictional announcement.](assets/visual/allay-editor.webp)](assets/visual/allay-editor.webp)

The editor keeps the structure of the announcement alongside its preview. The news desk uses its own story editor and publication controls. [Allay schedule](assets/visual/allay-schedule.webp) · [News editor](assets/visual/news-edit.webp) · [Mobile news preview](assets/visual/news-mobile.webp) · [Published news post](assets/visual/news-post-discord.png)

### Reading community activity

[![The dashboard heatmap shows presence in voice, with partial coverage and missing observations marked.](assets/visual/stats-heatmap.webp)](assets/visual/stats-heatmap.webp)

The dashboard makes it possible to spot busy hours and see where observations were incomplete. These screens come from the original applications running with synthetic data. [Voice history](assets/visual/stats-voice.webp) · [Historical dashboard capture](assets/visual/stats-observed.png) · [Explore all eight workflows](demo/README.md)

## Case studies

| Case | What I worked on |
| :--- | :--- |
| **[Contests](showcase/CONTESTS.md)** | I worked on the workflow from preparing an edition to reviewing entries and publishing the podium. The web panel, Discord event and rewards share a contest lifecycle. |
| **[Community analytics](showcase/ANALYTICS.md)** | I built aggregation for community activity. The dashboard exposes gaps in observation so the team can interpret a quiet period in context. |
| **[Editorial operations](showcase/EDITORIAL.md)** | I worked on scheduling announcements from the Allay editor and scheduling news through the web panel. Allay builds on Embed Generator. |

## Product Design & User Research

Minecraft Español brings together people from across the Spanish-speaking world. They use different expressions, follow different routines and join us from multiple time zones. Writing an announcement or choosing an event time is a product decision when the same choice has different effects across the community.

I run surveys twice a year and adapt them to a predominantly young audience. I use language members can readily understand and ask about experiences they can recognise. I pair their answers with quantitative data on participation and voice activity, paying attention to who is represented and how much of a period we actually observed.

Feedback helps me decide which problems deserve attention. The data helps me see when they recur. I also explore ideas the community has yet to ask for. One research direction is to test whether forecasting and optimisation can help us schedule events around member activity and staff availability. I would compare any model with simple calendar baselines before using it to make decisions.

## Security & Incident Response

We have dealt with real abuse, including an episode of mass mention spam. We investigated how the behaviour affected our community and developed our own mitigations. The experience informs how I think about moderation tooling. It has to support the team's response during a disruption and fit into their everyday work afterwards.

Creeper brings together moderation, support and appeals in Discord. The implementation history documents work on spam mitigation and moderation reliability. [Evidence behind the incident account](showcase/EVIDENCE.md#incident-response)

## Technology ecosystem

![Product architecture. Web tools and Discord workflows connect through shared data and jobs. Allay runs its own editorial storage, while community analytics feeds a dashboard.](assets/workflows.svg)

I use **React and Go** for the staff-facing web application and **Python** for much of the community automation. MongoDB stores participation and contest state. Redis handles short-lived state and coordination. Allay has its own PostgreSQL and object-storage domain for editorial work. The web panel, Enderman and Allay meet where the workflows need to share state, such as publishing and promoting an active contest.

Base supplies shared runtime components and container orchestration. Beyond the three case studies, the ecosystem includes voice rooms with music workers, moderation and support, Spanish-language assistance and translation, and tools that connect the community with Minecraft events. ChatForge is a complementary creation tool. [Architecture and integrations](showcase/ECOSYSTEM.md)

## Team & business

I coordinate a team of **3 administrators, 20 moderators and 2 news editors**. We operate the community, support members and run the editorial calendar. The business offers design and advertising services monetised through **Ko-fi** and **Patreon**.

[Responsibilities and credits](showcase/CONTRIBUTIONS.md) · [Evidence and figures](showcase/EVIDENCE.md) · [Visual gallery](demo/README.md)
