---
name: experiment-setup
description: Optimize a metric or system (latency, startup time, size, cost, throughput, accuracy) by setting variables, building a tight benchmark harness, and hill-climbing.
---

# Experiment Setup

1. **Set the objective.** Ask the user which variables to optimize, their priority order (or Pareto trade-off), hard guardrails that must not regress, and a stop target or budget. Skip asking only when the prompt already defines all of them.
2. **Build a tight harness.** Create a repeatable, isolated measurement command that prints every target variable and verifies every guardrail. Record the **baseline** before editing anything.
3. **Hill-climb.** On each iteration, form one falsifiable hypothesis, make one small change, run the harness, keep the change only when the objective improves without breaking a guardrail, and revert otherwise. Log every kept or reverted attempt with measured numbers.
4. **Stop cleanly.** Stop when the target holds, the budget ends, or two consecutive iterations show diminishing returns. Return the baseline-to-final delta table, the harness command, and what was kept or discarded.
