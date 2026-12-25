# Lean engineering workflow v1

This is an additive, repository-native guide. It does not replace the project's existing acceptance criteria, security, rights, approval, or release rules. It borrows useful practices from [Karpathy's LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f), [Matt Pocock's skills](https://github.com/mattpocock/skills), [PStack](https://github.com/cursor/plugins/tree/main/pstack) and [GStack](https://github.com/garrytan/gstack). No plugin installation or external service is required.

## Work loop

1. **Orient and remember (A).** Read the existing agent contract, current state, active backlog, decisions and last verified release/rollback. Confirm the actual source. Resolve contradictions explicitly against newer owner direction and evidence; never infer approval from a draft. Update the existing records at closeout, with links and no credentials, private records or unauthorized content.
2. **Define and implement (M).** Name the concrete user/player outcome, observable acceptance criteria, boundaries and dependencies. Reproduce a defect before fixing; choose the smallest maintainable solution and test the relevant behavior at its actual entry point. Prefer existing mechanisms to speculative abstractions. Add a regression test where it protects a meaningful invariant.
3. **Coordinate (P).** One integration owner. Delegate only independently scoped work, claim exact files/issue and branch, use isolated worktrees or branches, preserve unrelated work and avoid overlapping writes. Review effort and compute are proportional to risk; no duplicate cloud builds or redundant successful tests.
4. **Verify and release (G).** Keep draft, implemented, tested, merged, deployed and verified distinct. Use the established release gates, independently review high-risk changes, publish only through the documented authorized workflow, and record exact source/commit, build/deployment identity, commands/results, known rollback target and remaining gaps. A build or merge never proves production behavior. Stop at any missing approval or unsafe live/paid test; do not claim proof that was simulated or unavailable.

## Choose the lightest lane

- **Editorial / docs-only:** exact diff and link review; project-required validation still applies; do not gratuitously rebuild or deploy an unchanged app.
- **Standard feature/fix:** scoped acceptance, relevant regression and entry-point tests, concise review.
- **High-risk:** explicit plan and dependencies, independent review, safe staging/synthetic proof, documented release/rollback and actual entry-point check. Includes persistence/schema, authentication, permissions, private data, deploys, rights/asset and irreversible changes.

## Closeout

Record in the existing project issue/current-state mechanism: outcome; branch, PR and exact commit; validation commands with results and failures; deployed version and recovery target only when applicable and verified; untested device/provider or acceptance gap; accountable owner and next action. No duplicate source-of-truth files. Do not silently clear a blocked release, rights or playtest gate.

## Command Rex acceptance

- Follow [START_HERE](../COMMAND_REX_START_HERE.md), the [ordered backlog](../COMMAND_REX_BACKLOG.md), [decision log](../COMMAND_REX_DECISIONS.md) and the task-specific mission and content contracts. The backlog's current priority and release boundaries remain binding.
- A playable slice must protect the full operation/theater state graph and deterministic victory, defeat, checkpoint, retry, save/resume and sequential unlock behavior; test actual input/selection/orders on mouse and touch. A passing menu or first operation is not proof of a finished campaign.
- Verify the actual playable view, readable controls and HUD at representative phone/desktop sizes, and relevant performance with a recorded scene/device and comparable measurements. Reuse existing simulation tests and the Sites Lifecycle instructions in [README](../README.md).
- Keep original or cleared assets and source/provenance labels. Do not treat a fan interpretation as fact or copy protected assets.
- Use the existing hosting identity. Record the exact tested GitHub checkpoint and the separate verified Sites version/source/deployment when product publication is authorized. If source parity cannot be established, leave it explicitly open; do not create a replacement Site.
