**Cost of replaced attempts**: when a dialog, or a restart after an interrupt,
runs an agent again, the tokens and cost of the earlier attempt now stay in the
usage summary and count toward `budget_usd`. The same holds for an interrupted
validator call and for a sub-workflow that fails or stops on its own budget,
which now counts toward the budget of its parent. Previously only the last
attempt was counted, so a workflow with `budget_mode: enforce` can now stop
earlier than before at the same budget.
