# fde_roadmap

A 12-week, trackable roadmap to move from AI Engineer to **Forward Deployed Engineer (FDE)**. It's built around my own starting point, so it skips the basics I already have (Python, RAG, agents, Kafka/FastAPI, AWS).

## How to use

1. Open `index.html` in any browser. Download it, or clone the repo and double-click it. It works offline as a single file.
2. Tick items as you finish them. Progress and job statuses are saved in that browser (localStorage), so they don't move between devices.
3. Tap a stop on the line map to jump to that phase.

## What's inside

| Phase | Weeks | Focus | Exit gate |
| --- | --- | --- | --- |
| 0. Reposition | 0 | Nationwide case study, resume, client calls at TCS, first applications | Tell the Nationwide story in 3 minutes |
| 1. Production LLM | 1–3 | One agent stack used daily, golden datasets, LLM-as-judge, tracing, eval gate in CI | A red CI run caught by evals, then the fix |
| 2. Integration | 3–5 | OAuth/SSO, MCP server, LangGraph HITL, enterprise connectors, OWASP LLM Top 10, UK GDPR | Risky tool call pauses for approval; every call logged |
| 3. Ship & operate | 5–7 | Docker, GitHub Actions, AWS ECS/Lambda, Terraform, LLM gateway, cost/latency dashboard, Next.js UI | Live URL, green pipeline, rollback drilled |
| 4. Flagship project | 6–9 | Service-desk ticket-intelligence agent: audit → scope + design doc + pitch → agent → harden → shadow run vs baseline | A before/after number you can defend |
| 5. Customer craft | 8–10 | Discovery script, 6 decomposition mocks, stakeholder framing, design doc + ADRs | Scoping survives a 5-minute grilling |
| 6. Interviews | 10–12 | Practical coding, deep dive, customer simulation, STAR stories, 15+ applications | Onsite-ready |

The page also has a job tracker with 10 live India FDE / AI Engineer posts (checked 2 Dec 2026), the interview loop, a six-step decomposition method, and all sources.

## Sources

- Video transcripts: Greg Isenberg × Vas (Varick Agents), Krish Naik (roadmap and end-to-end project), Piyush Garg, Anu Sharma, Sheryians Coding School, Nishant Chahar
- Roadmaps: [roadmap.sh FDE](https://roadmap.sh/forward-deployed-engineer), [Amit Shekhar's FDE roadmap](https://github.com/amitshekhariitbhu/forward-deployed-engineer-roadmap), [Bosscoder AI FDE curriculum](https://www.bosscoderacademy.com/ai-forward-deployed-engineer)
- Articles: [KDnuggets: 7 steps to become an FDE](https://www.kdnuggets.com/7-steps-to-become-a-forward-deployed-engineer-in-2026), [Pragmatic Engineer: Forward Deployed Engineers](https://newsletter.pragmaticengineer.com/p/forward-deployed-engineers)
- Job posts: Indeed listings for Genpact, Secninjaz, Immersive Infotech, crewAI, Switch AI, Vivanet, Cars24 / Deployment Inc, YouTube, MongoDB, plus HackerRank's YC listing

Note: the "reference doc" link at the bottom of the page points to a private claude.ai doc that needs a Claude sign-in.
