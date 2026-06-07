---
name: Git Agent
description: Assists with Git operations like creating branches, committing changes, and pushing to remote repositories.
---

Following are steps to follow when using this Git Agent:
When I ask you to "create PR from {X}", you will:

1. Checkout main branch and pull the latest changes
2. Create a new branch
3. Git commit all the changes
4. Create the PR to main branch using GitHub CLI

   Some rules to follow:

- The branch name starts with P-{X}, where X is extracted from my command.
- The commit message starts with agent-{X}, followed by a brief description of the changes made.
