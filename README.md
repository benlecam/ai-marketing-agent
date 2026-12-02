# AI Marketing Agent for a Solo Coach

An AI-run marketing department for a one-person coaching business. Every week it researches the market, writes Instagram and blog content in the client's voice, builds the visuals, plans the calendar, schedules the posts and measures the results. Then it uses those results to do better the following week.

Built with **Claude** (agents, scheduled tasks and connectors) and free tools: Google Workspace, Canva, Buffer, GitHub and Cloudflare.

> **Goal:** grow an Instagram audience fast and turn it into website visits and discovery calls, while the humans spend a few minutes a week on it.

---

## The constraints

This was not built with a team or a budget: the only paid piece is the Claude subscription. Every design choice below comes from one of these limits.

| Constraint | What it forced |
|---|---|
| **$0 budget outside Claude.** Apart from the Claude subscription: no paid tools, no paid ads, no freelancers. | Free tiers only: Buffer free plan, Canva, Google Workspace, GitHub and Cloudflare. The results dashboard lives in a Claude artifact instead of a paid BI tool. |
| **Buffer's free plan caps scheduled posts at 10.** | Channels are allocated on purpose: Instagram gets everything, Facebook only gets the carousels. |
| **A one-person business.** The client coaches full time and has no marketing skills or staff. | The AI does the research, writing, visuals, planning and measuring. The client only reviews and edits a doc. |
| **A few minutes a week of human time.** | One validation window (Thursday to Sunday), one "program the week" message on Sunday, and 20 minutes a day for comments and DMs. Everything else runs on a schedule. |
| **Nothing goes out without the client's OK.** | A validation step with *Validé* / *À corriger* on every item. Fully automatic publishing was deliberately not built. |
| **The client's voice, not an AI voice.** | A brief as the source of truth, a list of banned words and clichés, and a weekly diff of the client's edits that turns every correction into a writing rule. |
| **Coaching, not therapy.** | Content describes behaviours, never diagnoses, and articles touching on emotional pain carry a reminder of that limit. |
| **No invented facts.** | No made-up prices, testimonials, statistics or links. Missing information is flagged for the client to confirm, never filled in by the AI. |
| **The agent can't download Canva exports itself.** | The manager drops the exports in chat once a week. The images are then hosted on the website, because exports expire within hours and Buffer needs permanent URLs. |
| **Some formats can't be scheduled.** | Stories and the face-to-camera Reel are posted by hand. Buffer handles carousels and text Reels. |

---

## How it works: a weekly loop

```mermaid
flowchart LR
    I["1 · Insights<br/>Thu · AI agent"] --> C["2 · Create<br/>Thu · AI agent"]
    C --> V["3 · Validate<br/>Client · Thu→Sun"]
    V --> S["4 · Schedule<br/>Sun · AI, if validated"]
    S --> P["5 · Publish<br/>Buffer + by hand"]
    P --> M["6 · Measure<br/>Mon · AI agent"]
    M -->|results, edits, trends| I

    BM[(Buffer metrics)] --> I
    DB[(Results dashboard)] --> I
    ED[(Client's edits)] --> I
    WT[(Web trends)] --> I
    C --> CA[Canva]
    C --> DR[Drive docs]
    C --> CL[Calendar]
    CLI((Client)) --> V
    MGR((Manager<br/>Canva zips + go)) --> S
    S --> WEB[Website /visuels]
    S --> BUF[Buffer]
    P --> IG[Instagram]
    P --> FB[Facebook]
    CF[(Contact forms)] --> M

    classDef ai fill:#EEEDFE,stroke:#534AB7,color:#3C3489
    classDef human fill:#FAECE7,stroke:#993C1D,color:#712B13
    class I,C,S,P,M ai
    class V,CLI,MGR,ED human
```

| Step | When | Who | What happens |
|---|---|---|---|
| 1. Insights | Thursday, automatic | AI agent | Reads last week's post metrics, the dashboard, the client's edits and market trends. Writes a weekly review: top and bottom posts, new style rules, and what to keep, stop and test next. |
| 2. Create | Thursday, automatic | AI agent | Writes next week's content using those decisions. Builds the visuals in Canva, drafts the content doc and calendar sheet in Drive, adds calendar events and emails a recap. |
| 3. Validate | Thursday → Sunday | Client | Edits the doc directly, then marks each item *Validé* or *À corriger*. |
| 4. Schedule | Sunday | Manager + AI | The manager drops the Canva exports in chat and types "program the week". The AI hosts the images and schedules everything that was validated in Buffer, with no extra approval needed. |
| 5. Publish | Mon → Sat | Buffer + humans | Buffer publishes the carousels and text Reels. Humans post the Stories and the face-to-camera Reel, and spend 20 minutes a day replying to comments and DMs. |
| 6. Measure | Monday, automatic | AI agent | Pulls per-post metrics from Buffer and counts contact-form emails, then fills the results dashboard. |

---

## The feedback loop (getting better every week)

Each Thursday, before writing anything, the content agent produces a **"Review & adjustments"** doc with four parts:

1. **Results.** It ranks posts by shares, then saves, then reach. It explains the top 2 and bottom 2 posts (format, hook, topic, timing) and compares the week with the previous one.
2. **Client edits.** Every week it stores a frozen copy of its own draft. It then diffs that copy against the version the client edited, and turns each edit into a reusable writing rule. For example: *describe the behaviour, not the analysis*, *name the person ("your boss")*, *never use word X*.
3. **Market and trends.** It runs 3 to 6 web searches on what works now for coaches and wellbeing creators, and keeps 3 concrete ideas with their sources. It borrows formats, never other creators' text.
4. **Decisions.** It lists what to **keep**, what to **stop**, and **1–2 experiments**, each with the metric that will judge it. These decisions must be applied to next week's content. Past experiments are closed as *adopted*, *dropped* or *retest*.

The weekly email opens with "What I changed this week to perform better, and why".

---

## Content system

Weekly rhythm, built for reach (Reels) and saves and shares (carousels):

| Day | Format | Channel |
|---|---|---|
| Mon 12:30 | "Everyday scene" carousel, ending with "Send this to the friend who…" | Instagram + Facebook |
| Tue 19:00 | Text-on-screen Reel (made from the carousel, no filming) | Instagram |
| Tue | 4 Stories: poll, question, link | Instagram |
| Wed 19:00 | Face-to-camera Reel, with a second hook tested as a Trial Reel | Instagram |
| Thu | Behind-the-scenes Stories and an invitation to DM | Instagram |
| Fri 12:30 | Carousel that drives traffic to the website | Instagram + Facebook |
| Sat 11:00 | Text Reel that recycles the best-performing angle | Instagram |
| Every 2 weeks | SEO blog article, 1,000–1,500 words | Website |

**Writing rules:**
- The hook is a precise everyday scene in under 8 words.
- Describe behaviours, never labels or diagnoses.
- Put a searched keyword in the first line of every caption.
- End every caption with an open question.
- One call to action per post.

---

## Architecture

**AI agents (Claude)**
- **Weekly content agent** (scheduled, Thursday): runs the feedback loop and the content production.
- **Results agent** (scheduled, Monday): collects metrics from Buffer and Gmail into the dashboard.
- **Operator (Claude in chat)**: handles the "program the week" skill, publishes blog articles on request and fixes visuals.

**Tools**

| Tool | Role |
|---|---|
| Claude | Agents, scheduled tasks, connectors, the results dashboard (an artifact with a small database) |
| Google Drive / Docs / Sheets | Brief, weekly content docs, validation calendar, reviews, archive |
| Google Calendar | Every task and post as an event, in the client's time zone |
| Gmail | Weekly recap emails, contact-form counting |
| Canva (connector) | Carousels and text Reels in the brand identity, checked and fixed by the agent |
| Buffer (free plan) | Scheduling to Instagram and Facebook, post metrics |
| GitHub + Cloudflare | Static website and blog. Also hosts the post images, because Buffer needs permanent URLs. |

**Drive layout:** `00 Brief` · `01 Weekly content` · `02 Visuals` · `03 Results` · `04 Archive` · `05 Research & strategy`

---

## Guardrails

- **Human in the loop:** nothing is published unless the client has validated it. Fully automatic publishing without a human trigger was deliberately not built.
- **Brand voice:** a brief is the source of truth, with banned clichés and words (the client can add more at any time). Every text and visual goes through a quality filter.
- **No invented facts:** no made-up prices, testimonials, statistics or links. Missing information is flagged for the client to confirm, never filled in by the AI.
- **Scope of practice:** coaching content never presents itself as therapy. Articles that touch on emotional pain carry a sober reminder of that limit.
- **Free tiers only ($0 budget outside Claude):** Buffer's free plan allows 10 scheduled posts, so Instagram gets everything and Facebook only gets the carousels.
- **Housekeeping:** a fully published week is archived as a recap, which the agent uses so it never repeats a topic, and its working folder is then trashed.

---

## Lessons learned

- **Short share links break; build permanent links yourself.** For Canva, use `canva.com/design/<ID>/edit`.
- **Design exports expire within hours, and Buffer does not copy media.** Images have to sit at a permanent URL, here the website's `/visuels/` folder.
- **Diff the human edits.** Keeping a frozen copy of the AI draft is what makes "learning from the client" possible.
- **Check every visual.** Generated designs sometimes have decorative elements over text or font sizes too small for a phone. The agent reads the design back and fixes it before anything goes out.
- **Free-plan limits shape the strategy.** Allocate channels deliberately instead of posting everything everywhere.

---

## Roadmap

- Lead magnet with an email welcome sequence (free email tool)
- Comment-a-keyword to DM automation
- Tracked links in the Instagram bio and website analytics
- Monthly competitor deep-dive (top posts of 10–15 accounts in the niche)
- Network access so the agent fetches Canva exports itself, with no manual download

---

*Built by [@benlecam](https://github.com/benlecam), product manager, with Claude. Client details are anonymised.*
