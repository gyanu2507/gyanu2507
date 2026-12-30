# Gyanu Mayank

Generative AI Engineer · Pune, India · B.Tech in Computer Science, NIT Patna

I build Python backends for AI agents. I work on routing tasks between agents, preserving context across handoffs and recovering from failed tool calls. My open-source work focuses on a related question: how do we know when an agent has actually solved a task?

[Portfolio](https://portfolio-gyanu.vercel.app/) · [Resume](https://drive.google.com/file/d/1D1tAjmjygzUGmp8WOuXE2VUa7jYkHDkw/view?usp=sharing) · [LinkedIn](https://www.linkedin.com/in/gyanumayank/) · [Email](mailto:gyanumayank0@gmail.com)

My portfolio is also a read-only [MCP server](https://portfolio-gyanu.vercel.app/#agents), so your agent can look up my projects and open-source work directly:

```bash
npx add-mcp https://portfolio-gyanu.vercel.app/api/mcp --name gyanu
```

## Selected work

**[Agent Evaluation Suite](https://github.com/gyanu2507/agent-eval-suite)** · [Paper](https://github.com/gyanu2507/agent-eval-suite/blob/main/docs/paper/main.pdf) · [DOI](https://doi.org/10.5281/zenodo.23829461)

One of my benchmark tasks gave a passing grade to a model that assigned every example the same score. I tested four tasks against 24 deliberately flawed submissions. The original graders accepted 15. The revised graders rejected all 24 and still accepted all four valid alternatives. [Reproduce the tests](https://github.com/gyanu2507/agent-eval-suite#quick-start).

**[Brief Desk](https://github.com/gyanu2507/brief-desk)** · [Live demo](https://brief-desk-psi.vercel.app/)

I built a research assistant that turns GitHub activity and release notes into cited engineering briefs using Python and the Model Context Protocol (MCP). Across 48 synthetic drafts, I improved detection of fabricated citations from 10 of 32 to 32 of 32, with no false positives among 144 valid citations.

**[RL Loophole](https://github.com/gyanu2507/rl-loophole)** · [Report](https://github.com/gyanu2507/rl-loophole/blob/main/report.md)

When does training teach an agent to use a loophole in its grader? Over 30 GRPO runs, I started from a 0.5B model that already cheated now and then, kept the loophole fixed, and varied how long and how risky the honest path was. The risk set how fast the model turned to cheating, and length alone did not. My main prediction, that a longer path would end with far more cheating, was wrong.

**[Agent Grading Channels](https://github.com/gyanu2507/agent-grading-channels)** · [Preprint](https://github.com/gyanu2507/agent-grading-channels/blob/main/output/pdf/grading-channels.pdf) · [Codebook](https://github.com/gyanu2507/agent-grading-channels/blob/main/coding/codebook.md)

I study how coding agents learn what a grader rewards, using 579 recorded defects, 760 preregistered trials and two randomized studies. Across the two randomized studies, an "all pass" message made no measurable difference to how often agents finished within 90 seconds (+0.1 points, 95% interval -8.3 to +7.9).

## Selected open-source contributions

| Project | Merged change |
| --- | --- |
| [MLX-LM](https://github.com/ml-explore/mlx-lm/pull/1837) | Fixed a memory leak during model swaps and a failure that left the server reporting healthy after its generation thread died. |
| [Celery](https://github.com/celery/celery/pull/10752) | Preserved a task's successful result when the worker crashed after saving it. |
| [AG-UI](https://github.com/ag-ui-protocol/ag-ui/pull/2715) | Restored the missing tool-call events when a suspended tool resumed. |
| [asyncpg](https://github.com/MagicStack/asyncpg/pull/1361) | Kept connection shutdown within its timeout while a cancellation was pending. |

[All merged pull requests](https://github.com/search?q=is%3Apr+author%3Agyanu2507+is%3Amerged&type=pullrequests) · [Workspace Brief](https://github.com/gyanu2507/workspace-brief) · [Advanced RAG](https://github.com/gyanu2507/advanced-rag)

## Certification

[Claude Certified Architect - Foundations](https://www.credly.com/badges/5d4efd07-4c1a-45d9-9696-1363b075c140/public_url) · Anthropic, December 2026

## Competitive programming

[LeetCode](https://leetcode.com/25mayank/) Knight · [Codeforces](https://codeforces.com/profile/25mayank) Specialist · [CodeChef](https://www.codechef.com/users/winner32) 4★
