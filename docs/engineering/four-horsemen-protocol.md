# ACool engineering agent protocol v1
Status: PROPOSED; pending review and machine validation. 2026-12-10.
## Authority
Rights → Disclosure → Proof. Existing repository ownership, security rules, data restrictions, build gates and human release approval take precedence over all upstream skills. Use one task owner and one authorized repository per task. Never disclose secrets or private source to an external provider without authorization.
## Upstream registry
- Karpathy-inspired guidelines: https://github.com/multica-ai/andrej-karpathy-skills — baseline behavioral discipline; verify licensing before copying.
- Matt Pocock skills: https://github.com/mattpocock/skills — requirements, issues, domain modeling and test-first work.
- pstack: https://github.com/cursor/plugins/blob/main/pstack/README.md — task routing and bounded execution.
- gstack: https://github.com/garrytan/gstack — planning review, independent review, QA and release evidence.
## Routing
1. Intake: establish rights, repository, issue, data classification, objective, scope, permitted tools, budget and acceptance tests.
2. Requirements: use Matt Pocock skills when needed. Preserve the six-document build kit (PRD, TRD, app flow, design brief, backend schema, implementation plan) and open questions where adopted.
3. Architecture: use gstack plan review selectively; document interfaces, dependencies, alternatives and risks.
4. Implementation: use pstack bounded feature/bug-fix playbooks; baseline Karpathy principles apply at all times. One branch/worktree per task; no automatic merges, deployments, destructive commands or cloud delegates. Stop if a required permission or evidence is missing.
5. Verification: run existing repo tests first, then targeted regression, lint/type checks and applicable security scans; gstack review/QA only in authorized environments. Independent reviewer must inspect actual evidence and exact head SHA.
6. Release: human approval required before push to protected branch, merge, deployment, migration or publication. Prepare draft PR and rollback plan only after scope allows.
7. Documentation: record issue, base/head SHA, tool and model versions, tests/results, risk, reviewer, unresolved items and rollback. Never log secrets.
## Installation
Install first in a separate OS account or disposable workspace without production credentials. Review upstream licenses, scripts, dependencies, hooks, network calls, update policy, and data egress. Record approved commits and hashes before activation. Disable automatic updates, outside-model reviews, autonomous shipping and background automation unless explicitly authorized. Install one distribution per skill/host. Compare settings before/after; do not overwrite existing agent configuration. Use upstream documented install procedures; native plugin installs may require separate version controls. Validate with synthetic fixtures; do not claim install success from a plan.
## Host mapping
Claude Code and Cursor: native adapters when documented. Codex: documented native gstack and Matt Pocock support; baseline rules adapted to AGENTS.md after review. Gemini CLI: documented Matt Pocock skills; other skills require adapter tests. Other hosts and local model runners: no assumed compatibility; explicit adapter and tool-call evaluations required.
## Adoption
ACoolECOSYSTEM owns the common standard; AI infrastructure maintains approved skill registry; agent infrastructure maintains task routing and evaluation. Each project owns its own scoped adoption PR and acceptance tests. Existing client agreements, ownership and repo-specific policies prevail. Roll out one sandbox, one pilot repo, then approved applications in waves.
## Required evidence
Approved source revisions, host versions, settings diff, permission matrix, synthetic test logs, review result, rollback steps and operator sign-off. Until these exist, status is PROPOSED, not installed or operational.
