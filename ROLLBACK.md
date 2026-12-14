# Rollback plan

Planning only. Before changes, record baseline commit, migration state and verified backup. Use a branch and review diff. For shared history use `git revert <commit>` rather than reset/force push. Rebuild from known-good commit and test before deployment. For database changes prefer additive migrations; restore into an isolated destination and verify integrity before switching traffic. Do not overwrite production data or discard new inquiries without explicit approval and reconciliation. Record incident and verification in BUGS.md and DIFFS.md.
