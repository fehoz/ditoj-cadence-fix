# ditoj-cadence-fix design notes

These design notes explain why ditoj-cadence-fix keeps its cadence fix report sorted, small and free of runtime dependencies.

Scope: cadence fix for cron schedules, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Quiet hours spanning midnight need wrap-around logic, so the parser treats that case explicitly.
