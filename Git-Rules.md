# Commits
- Should contain the corresponding issue

# Branches
- Every Jira(Logic)-Issue get's a feature-branch
- When working on a git-issue that is linked to a Jira-Issue one is not assigned to one creates a new "sub-feature-branch" for that feature

# Pull-Requests
- When merging a sub-feature-branch you add the responsible developer as the reviewer
  - Use the normal "merge pull request" for this
  - Delete sub-feature-branch after merge
- When merging a feature-branch into the develop-branch you add another developer as a reviewer
  - Use "Squash and Merge" for this