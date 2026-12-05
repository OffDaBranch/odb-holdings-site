# Holdings site contributor and agent instructions

This repository contains the public-facing corporate site and inquiry intake implementation. Keep work focused on accurate public content, accessible navigation, reliable inquiry capture and secure administration.

## Execution
- Inspect current code, open issues and pull requests before editing. Use the smallest appropriate authorized change and test it.
- Use relevant expertise directly; independent review is required where existing security, legal or release gates require it. A handoff is needed only for a real transfer of responsibility.
- Preserve existing route ownership, intake contracts, protected admin routes and public/private boundaries. Do not publish private operating records, personal data, secrets or unsupported entity, ownership or product claims.
- Use focused review branches. No direct default-branch commits, automatic merges, production deployments or database migrations without the applicable owner approval.
- Validate using `npm run build` and `npm run test`; follow the README's guarded deploy commands only with authorization. If unable to run checks, report the limitation rather than claiming a pass.
- Report the actual change, files, commit/PR, checks, remaining risks and deployment status. Do not claim work completed or live based solely on a plan or a branch.

See [README.md](README.md) for the repository's runtime and validation commands.
