# What companies actually want from Forward Deployed Engineers

Looking to become an FDE? I analyzed 276 job postings from 151 companies. The most requested skill is not a technical one.

**New:** [The FDE Universe: an FDE engagement, week by week, the decisions and the trade-offs](the-fde-universe.md) · [video](https://youtu.be/dmEHXO9L0Wk)

## What an FDE is

A Forward Deployed Engineer is an engineer who works inside the customer's world. You sit with the customer, find the workflow that hurts, build something against their data, wire it into their systems, and get it running in their environment. Then you carry what you learned back to the product team. The title is new in many companies, but the work looks familiar to anyone who has delivered software into a client's organisation.

## How I collected the data

I pulled postings from public job-board APIs: Greenhouse, Lever and Ashby, plus the monthly Hacker News "Who is hiring?" threads. I did not scrape LinkedIn or Indeed. After removing duplicates I had 303 postings. I kept the 276 that were first published in the 12 months before collection, 16 September 2025 to 14 September 2026. The 27 older ones were dropped. Those 276 come from 151 companies, and every percentage in this article uses 276 as the base.

Each posting was split into responsibilities, requirements and nice-to-haves. Then Claude Sonnet 5 tagged the skills in each one against a fixed list of 81 skills, quoting the line as evidence.

The limits, plainly:

- The sample leans toward companies that use public job boards or post on Hacker News.
- The tagging is done by a model. I did not check every quote by hand.
- 72 of the 276 postings had no section headers, so I inferred which part was which. Where I need that split, I use only the 204 postings with real headers.
- A posting shows what a company writes down. It does not show what happens in the job.

![The 15 most requested skills in FDE postings, coloured by skill group.](article/images/top-skills.png)

## The most requested skills

Customer-facing engineering is at the top. It appears in 78% of postings. Next are implementation and onboarding (59%), cross-functional collaboration (59%), feeding insight back to product (58%) and ownership (57%).

Look at the top ten. Seven of the ten are about delivery and working with people. Only system design, LLM APIs and Python are plainly technical. Python shows up in 53% of postings, LLM APIs in 55%, and agents and tool use in 50%.

AI skills are present but concentrated. Evals appear in 33% of postings. RAG appears in 17% and vector databases in 6%. About 80% of postings name at least one AI application skill. 93% name at least one customer delivery skill.

## Asked often versus what is the job

A skill can be asked for in many postings and still not be the work. So I measured a second thing. For each skill, I looked at its mentions and counted how many sit under responsibilities, the things you will actually do. The rest are requirements or nice-to-haves. Call that share how much the skill is the job.

![Asked for often versus actually the job: share of postings that ask, and share of mentions that are responsibilities.](article/images/asked-vs-job.png)

Python is asked for in 53% of postings, but only 8% of its mentions are responsibilities. TypeScript is 33% and 12%. Verbal communication is 48% and 19%. These are entry tickets. Everyone asks, and few postings describe them as the work.

The other direction matters more. Five skills asked for in at least 40% of postings are framed as responsibilities more than 70% of the time: rapid prototyping (41% asked, 75% the job), scoping (55%, 74%), implementation (59%, 79%), cross-functional work (59%, 72%) and feeding insight back to product (58%, 91%).

Some skills are rare but are the job whenever they appear. Technical support is in 16% of postings and 87% of its mentions are responsibilities. Testing is 15% and 62%. Guardrails and safety is 15% and 60%.

From leading delivery teams, the ones I see people underestimate are customer-facing work, verbal communication and rapid prototyping. In most organisations they get buried under a lot of process.

![Frequency versus criticality for 79 skills. Each dot is a skill, and the lines mark the median.](article/images/frequency-vs-criticality.png)

## The lifecycle the postings describe

Read enough postings and the same loop appears: discover, scope, prototype, integrate, deploy, evaluate, improve, feed back. The eight steps are my reading of the postings, not a field I counted. But the numbers line up with the loop.

Scoping and discovery are in 55% of postings. Rapid prototyping is in 41%. Implementation and onboarding is in 59%. REST and API integration is in 38%, and evals in 33%. Then the loop closes with feedback to product, at 58%.

The highest "the job" scores sit at the two ends of the loop. Scoping and prototyping are 74% and 75%. Feedback to product is 91%, the highest of any skill asked for in at least 40 postings. Evals, in the middle, are 33% asked and 48% the job.

## What surprised me

Only what the data shows.

First, the role is senior. 49% of postings say senior and another 9% say staff or above. Of the 211 postings that state a level at all, 76% are senior or staff. But when postings state years of experience, 60% of them (90 of 151) ask for three to five. So senior here seems to mean ownership more than a long career.

Second, travel is common. 31% of all postings expect frequent travel. Half the postings say nothing about travel, so among the 137 that do, it is 62%.

Third, the verbs. "Build" is the most common responsibility verb by far, 167 mentions, then own (83), design (72), partner (68), deploy (56) and lead (53). Building is expected. Owning and partnering come right behind.

Fourth, startups and enterprises ask for different things. Enterprise postings ask for Java far more often (41% against 5%) and for data pipelines (50% against 11%). Startup postings lean on prototyping (57% against 34%). Those groups are small, 111 startup and 44 enterprise postings, so read this as a direction and not a measurement.

## If you are hiring or moving into the role

If you are hiring, here is my reading. A coding screen alone tests the entry ticket. The data says the work is scoping an unclear request, getting something working on the customer's data, and landing it inside their systems. A good interview should test those.

If you are moving into the role, Python and an LLM API are necessary, and 53% and 55% of postings will check for them. But do not stop there. Practise the parts that are the job: take a vague request, shrink it to a first deliverable you can measure, build it in days, and write down what the customer actually needed.

When I build a delivery team, I look at a few things. How strong are they on AI engineering and software engineering basics? How good are they with DevOps, infrastructure and deployment? How well can they explain issues, designs and progress? Can they design a system that covers the customer's real pain points? And can they prototype quickly and convince a customer?

## Where I land

The headline is simple. The most requested skill in FDE postings is customer-facing engineering, and the skills that read as "the job" are scoping, prototyping, implementation and feedback to product. Python and the AI tools are what you need to get in the door.

I have led delivery teams, founded a startup, and I now build AI agent systems. That mix is why I wanted to count this and not guess. The postings do match the real work, especially the customer-facing side of it. Nobody teaches that part. It comes with experience.

## Method and code

The full method, the 81-skill list and the code are in this repository, described below.

The interactive report with every chart is at https://www.owlhub.dev/articles/fde-2026

---

## About this repository

What Forward Deployed Engineer roles actually ask for — a skills report built from 276 FDE job postings (first published in the 12 months before collection) across 151 companies.

**Report:** open [`fde-roadmap.html`](fde-roadmap.html) in a browser. It is a single self-contained file (inline CSS/JS; Chart.js loaded from cdnjs).

### What it shows

1. The FDE lifecycle every posting describes (discover → scope → prototype → integrate → deploy → evaluate → improve → feed back)
2. Most requested skills, coloured by capability cluster
3. Frequency vs criticality — how often a skill is asked for vs how often it *is the job* — as a quadrant panel and a scatter
4. Coverage of six capability clusters
5. A staged learning roadmap (Python for FDE, AI application engineering, integration & deployment, customer delivery & communication)
6. Market insights: seniority, years, travel, customer-facing intensity, skill stacks that travel together, startup vs enterprise, and what FDE demands that AI-engineer roadmaps do not teach
7. Four proof projects that exercise all six clusters
8. Methodology and limitations

### How it was built

Postings were collected from public job-board APIs only (Greenhouse, Lever, Ashby, Hacker News "Who is hiring?" via Algolia, Remotive, Arbeitnow — no LinkedIn or Indeed), de-duplicated, segmented into responsibilities / requirements / nice-to-have, and passed once each to Claude Sonnet 5 with a fixed prompt and a closed 81-skill taxonomy (`taxonomy.yaml`). Because extraction was restricted to that taxonomy, a separate open-vocabulary pass on a 30-posting sample estimates what it misses (88% of freely named skills map to a node; the main gap is AI coding assistants). Aggregation and rendering are deterministic Python. The full method, numbers and limitations are in section 8 of the report.

Extraction ran inside Claude Code as subagents (Claude Sonnet 5 via the `sonnet` alias) rather than through the API; the runbook is `.claude/skills/fde-extract/SKILL.md`.

### Reproducing

    uv sync
    uv run python main.py discover   # resolve company ATS boards (cached)
    uv run python main.py collect    # fetch + dedupe -> data/processed/postings.jsonl
    uv run python main.py prepare    # render one extraction prompt per posting
    # extraction: run /fde-extract in Claude Code (see .claude/skills/fde-extract/SKILL.md)
    uv run python main.py validate
    uv run python main.py aggregate  # -> data/processed/report_data.json
    uv run python main.py render     # -> fde-roadmap.html   (--fixture renders sample data)

Every HTTP GET is cached under `data/raw/` and is never re-fetched unless you pass `--refresh`.

Tests: `uv run pytest`

### What is and is not in this repository

- Tracked: the pipeline, the taxonomy, the authored prose (`render/content.yaml`), the per-posting skill extractions with short evidence quotes (`data/processed/extractions/`), the aggregated `report_data.json`, and the rendered report. `render` reproduces the report from `report_data.json` without any network access.
- Not tracked: raw API responses (`data/raw/`) and the collected posting texts (`data/processed/postings.jsonl`). Job descriptions belong to the employers that wrote them; run `collect` to rebuild the file locally (a few minutes, no credentials needed). `aggregate` needs it.

The full list of job-board APIs, company ATS boards and Hacker News threads used is in [`docs/sources.md`](docs/sources.md). Design notes and the implementation plan are under `docs/superpowers/`.
