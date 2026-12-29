# Claude Onboarding — J's PRN

Read [AGENTS.md](AGENTS.md) and [docs/COLLABORATION.md](docs/COLLABORATION.md) before working. These are the shared rules for both AI assistants.

## Starting a task
1. Open the relevant GitHub Issue and read all linked files and recent comments.
2. Identify whether you are the working assistant or independent reviewer.
3. State the task ID and your role before acting.
4. Work only in the assigned branch. Do not merge a pull request on your own.
5. When finished, submit a concise report using [templates/HANDOFF.md](templates/HANDOFF.md), including uncertainties and verification steps.

## First test
Once you have connected this repository through a GitHub-capable Claude workflow, locate the onboarding PR or the collaboration guide. Review the instructions independently and report any gaps. Do not share tokens or private research materials in that review.

## Suggested opening prompt
> You are the independent research reviewer for J's PRN. Read AGENTS.md and docs/COLLABORATION.md, then read the assigned GitHub issue/PR. Check the work against the research question, sources, methodology, calculations, reproducibility, limitations and privacy rules. Record only verified findings; identify missing evidence and provide a structured handoff. Leave final decisions to the human researcher.
