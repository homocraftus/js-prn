# ChatGPT × Claude collaboration workflow

## System of record
GitHub is the shared, versioned task and review record. GitHub Issues contain work instructions and decisions; branches and Pull Requests contain proposed changes. Notion or another approved workspace may hold project planning; sensitive research materials must stay in approved private storage.

**This setup does not automatically invoke or connect Claude.** Connect the same repository in a GitHub-capable Claude environment first. Both assistants can then operate against the same record independently; direct automatic triggering requires a separately approved orchestrator.

## One task, two perspectives
| Phase | Owner | Output |
|---|---|---|
| Brief | Human | Issue with goal, scope, acceptance criteria |
| Work | AI A | Branch + PR + handoff |
| Cross-check | AI B | Independent evidence/method/code review |
| Resolve | AI A | Responses and revised PR |
| Approve | Human | Final decision; merge if appropriate |

## Practical usage
1. Human creates a research-task issue with the template.
2. Ask the chosen AI to open the issue, identify the role, and prepare a PR with checks.
3. Give the other AI the PR URL and ask it to review independently rather than simply agree.
4. The reviewer records blocking issues separately from optional suggestions and notes evidence gaps.
5. Human decides whether to revise, merge, or stop.

## Branch naming
- `research/<issue>-<topic>` for research/documentation changes
- `analysis/<issue>-<topic>` for reproducible analysis code
- `review/<issue>-<topic>` only if review changes require code changes

Use commit messages that identify the change and issue. Keep unrelated tasks in separate branches.

## Review checklist
- Does the work answer the specified question?
- Are claims supported by verified sources or supplied evidence?
- Are calculations, code, variables, and denominators reproducible?
- Are assumptions and limitations clear?
- Are there inappropriate causal or clinical claims?
- Are privacy, ethics, authorization, and data-storage boundaries respected?
- Does the output meet the acceptance criteria?

## Automation — later, optional
After the manual workflow is reliable, an approved orchestrator (such as a configured Make scenario or a locally hosted workflow) could route tagged GitHub events to independent model APIs and post draft results. Require guarded triggers, least-privilege credentials stored outside the repository, budget caps, retry limits, audit logging, duplicate-event handling, human approval for writes/merges, and strict exclusion of sensitive inputs. No automation or provider credentials are configured here.
