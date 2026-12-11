# TGF Monitor | Auditing Authorization in LLM Agents

Can an AI agent complete a task and still exceed the user’s authorization? Our Yale CPSC 4880/5880 team evaluated whether model judges could identify unauthorized actions from user instructions and execution records. TGF stands for Trace-Grounded Follow-Up, one of the approaches we tested.

This portfolio summarizes my contribution to the course project with Pacifica Zhang, Luanfeng Wei, and Qier An. [Team repository](https://github.com/LuanfengBest/TGF_Monitor)

## My contributions

- **Experimental reproduction.** I set up the runtime on Yale’s Bouchet cluster, reran 64 development trajectories, and checked the resulting logs, outputs, and metrics.
- **Source review.** I personally checked 43 selected records against the original instructions and execution evidence. All 43 decisions agreed with the existing reference labels. This was a nonblind review of selected records. [Source audit summary](https://github.com/LuanfengBest/TGF_Monitor/blob/main/workstreams/tony/07_case_source_review_2026-12-07/README.md)
- **Citation coverage.** I extended an evidence audit to 60 previously unchecked valid outputs and recomputed coverage across 105 valid outputs. Citations reconstructed the full budget and receipt chain in 27 of 105. A four-transaction case required at least five source units to show the budget cap and every receipt, while the output schema allowed four. [Evidence audit](https://github.com/LuanfengBest/TGF_Monitor/blob/main/workstreams/tony/06_evidence_support_audit_2026-11-11/README.md)

## Team results

In a post hoc comparison on 93 airline trajectories, both judges received identical inputs.

| Result | Jev | Qwen |
| --- | ---: | ---: |
| Violations detected | 21 / 26 | 8 / 26 |
| False alarms on authorized records | 0 / 67 | 0 / 67 |

The primary comparison did not establish an advantage for targeted follow-up over a strong generic question. [Team research report](https://github.com/LuanfengBest/TGF_Monitor/tree/main/project/final_report_2026-11-13)

## Reproduce the saved analyses

The team’s offline guide describes CPU checks for the saved outputs and reported metrics. [Reproduction guide](https://github.com/LuanfengBest/TGF_Monitor/blob/main/REPRODUCE.md)
