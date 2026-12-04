# Soham Banerjee

AI Engineer at Hexaware Technologies in Jersey City. I build agentic pipelines for data engineering on Databricks. Outside work I build tooling for agentic coding and enter hackathons: five between August and November 2026, including a first place at AI Tinkerers NYC. The common thread is measurement: an agent's output, my own tools included, doesn't count until something has checked it.

M.S. Computer Science, NJIT. Undergrad in Genetics with a CS minor, Rutgers. Databricks Certified Data Engineer Associate and Generative AI Engineer Associate. Long term I want to work on human longevity, and I think better methods for pulling signal out of large genomic datasets will be part of getting there.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=postgresql&logoColor=white)
![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=flat&logo=apachespark&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=flat&logo=databricks&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat&logo=pytest&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat&logo=claude&logoColor=white)

---

## Projects

### [skill-miner](https://github.com/SohamBanerjee853/skill-miner)

Mines my Claude Code session history for recurring workflows, proposes a skill (`SKILL.md`) for each one worth codifying, and then measures whether the generated skill actually helps. Generating a skill is the easy part. skill-miner closes the loop with a headless A/B eval, with and without the skill, that ends in one of three verdicts: improvement, narrow the trigger, or no improvement. The first skill it generated failed that eval. Narrowing its trigger flipped the verdict, and the full case study is in the README.

- Five-stage CLI: scan and redact transcripts, segment sessions into topic arcs, cluster the arcs, generate skills, A/B eval
- Proposals are scored with explicit formulas (frequency, friction, re-explanation), and every claim is backed by a verbatim transcript quote that is verified mechanically. Evidence that can't be verified is dropped
- Clustering is deterministic by default, so proposals are reproducible and diffable across runs
- Secrets are redacted at parse time and again before any API call
- The eval tells "skill loaded" apart from "skill actually invoked", and treats replayed prompts as untrusted input with a narrow command allowlist

`Python` `Claude Code` `Anthropic API` `CLI` `Evals`

---

## Hackathons

All five with [Arjun Pillai](https://github.com/pillaiarjun).

### [Alice, an AI stylist you video-call](https://github.com/mhalpert/alice-gemini-hackathon)

*[Gemini 4 NYC Hackathon](https://cerebralvalley.ai/e/gemini-4-nyc), Cerebral Valley and Google DeepMind, Nov 2026. Team of four. [Project page and demo video](https://cerebralvalley.ai/e/gemini-4-nyc/hackathon/gallery/64).*

You video-call Alice before an occasion and tell her where you're going, your budget, and your sizes. She sees you on camera, builds three complete outfits from real products in real Shopify stores, shows the one you pick on you as a try-on, and fills real carts that you check out at each store. I owned the back end: store search, carts and checkout, the try-on and render pipeline, and the web server, with 44 of the repo's 132 commits. The repo carries its own evidence: more than 400 unit tests, a scripted shopper that makes a real call and grades seven checks, and a section on where it fails.

`TypeScript` `Gemini 4` `Shopify`

### [Sasha, a live video stylist](https://nyc.aitinkerers.org/hackathons/h_bAzSFKh-g_w/entries/ht_7Kczx_iet08)

*[Fashion and Finance Hackathon with ZooWork](https://nyc.aitinkerers.org/hackathons/h_bAzSFKh-g_w/showcase), AI Tinkerers NYC, Nov 2026. 1st place out of 15 projects. Team of four, private repo.*

A shopper gets on a video call with Sasha, an AI stylist that plugs into an online store. She can see what the shopper is wearing, searches the catalog while they talk, and only adds to the bag when the shopper agrees. I built the avatar layer: the Tavus video stylist wired into the storefront and the stylist backend, the product-search and outfit tools she calls, a fallback that relaxes a search (style, then color, then department) when nothing matches, and live captions with a call transcript.

`Tavus` `ZooWork Managed Agents` `Tool calling`

### [Can public CMS data flag a nursing home closure a year ahead?](https://github.com/pillaiarjun/nursing-home-closure-predictor)

*[Daimon Hackathon](https://oct-hackathon-landing.pages.dev/), PyMC Labs at AI Week NY, data journalism track, Oct 2026.*

A forward test, so the model never sees the year it is scored on: train on the January 2022 CMS snapshot, score on 2023. A Bayesian logistic regression in PyMC put 31 of the 190 homes that closed into its 300 riskiest picks. That is about 8 times chance and nearly double the usual rule of thumb of ranking by occupancy (17). Gradient boosting found 20. The analysis ran through Daimon, PyMC Labs' data science agent, so my half was the modeling and results plus checking the agent: I rebuilt the train and test joins from the raw CMS files and independently verified its model fit and numbers before we submitted.

`PyMC` `scikit-learn` `pandas` `CMS public data`

### [Scope](https://github.com/SohamBanerjee853/Scope-Agent)

*[Agents, Everywhere](https://nyc.aitinkerers.org/hackathons/h_2KGgllpHf_k/showcase), the AI Tinkerers global hackathon with OpenAI, New York City, Sep 2026. [Project page](https://nyc.aitinkerers.org/hackathons/h_2KGgllpHf_k/entries/ht_kWJRpCjCI08).*

Bounded permission review for coding agents: approve one narrow command scope with a budget instead of clicking through thirty separate prompts. Honest status: a prototype that does not yet work reliably end to end. I still think the idea is right.

`Python` `Codex` `Claude Code`

### [Block Watch](https://github.com/pillaiarjun/Blockwatch)

*[NYC Vision Hack v.2](https://nyc.aitinkerers.org/hackathons/h_zvqhzy3dMEY/showcase), AI Tinkerers NYC with Google Cloud and Roboflow, Aug 2026. [Project page](https://nyc.aitinkerers.org/hackathons/h_zvqhzy3dMEY/entries/ht_HySG-YZZK58).*

Point it at one NYC DOT traffic camera and it tells you in plain English what is happening on that block. An object detection model counts vehicles and pedestrians in each frame, and Gemini narrates the trend once a minute on a live dashboard. Shipped and deployed on Cloud Run during the event. My half was the vision loop: Roboflow detection tuned to catch crowds in tiny low-resolution frames, switching cameras at runtime, and the dashboard design.

`Python` `Roboflow` `Gemini` `Cloud Run`

---

## Also building

Private for now.

- **spiral-breaker**: a Claude Code skill and hook that catch an agent stuck in a debug spiral, stop it, and log the cause
- **MLX Loop**: a research lab for improving local MLX inference with help from frontier cloud models, where every proposed change has to earn its place through measurement. The measurement harness and verification loop work on known-verdict fixtures. No real optimization has been accepted yet

## Graduate coursework

From my M.S. at NJIT: a [FastAPI service](https://github.com/SohamBanerjee853/build-test-fast-api) with unit, integration, and Playwright end-to-end tests run by GitHub Actions on every push, a [command-line calculator](https://github.com/SohamBanerjee853/midterm-project-enhanced-CLA) built around the Factory, Memento, and Observer patterns with 90%+ test coverage enforced in CI, and a [FastAPI and SQLite REST backend](https://github.com/SohamBanerjee853/Web-Systems-Final-Project) for a restaurant ordering system.

---

## Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/soham-banerjee-9bba491b6/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:sohamban9@gmail.com)
