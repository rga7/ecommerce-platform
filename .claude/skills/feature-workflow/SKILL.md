---
name: feature-workflow
description: Use when building a new feature or non-trivial change in this project; runs plan, build, test and security review in order.
---

# Feature workflow

1. **Plan.** Run the `planner` subagent with the request. Show the plan to the user and wait for approval. Revise if asked.
2. **Branch.** Create a branch named `feature/<short-name>`.
3. **Build.** Run the `builder` subagent with the approved plan.
4. **Test.** Run the `tester` subagent. If tests fail, send the failures back to the builder and repeat. After three failed rounds, stop and ask the user.
5. **Security review.** Run the `security-reviewer` subagent. Send blocking findings back to the builder, then re-test and re-review.
6. **Wrap up.** Open a pull request with: what changed, how it was tested (with pass counts), and the security verdict. Never merge without the user's approval.
