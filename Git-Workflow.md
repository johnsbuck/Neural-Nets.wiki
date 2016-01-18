# Introduction
Git and GitHub offer many tools when it comes to managing commits which allows for contributors to manage their projects well. However, due to these tools having their default to merging, thus mucking up different branches, I feel it is better come up a better workflow to follow than the [Gitflow as defined by Atlassian](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow/).

For this reason, we will be using a rebase version of this flow, having contributors agree to squash/rebase their code beforehand. This works well for this group as the contributors involved should be trust, making us rely less on forking.

# Workflow
1. Update Version
  * `git checkout <branch>`
  * `git pull origin <branch>`
2. Create a new feature branch and tag the start position
  * `git checkout -b <BranchName>`
  * `git tag <BranchName>-start`
3. Start Development
  * `git add .`
  * `git commit`
4. After finishing feature, update branch
  * `git pull --rebase origin <branch>`
5. Checkout the start position of your branch
  * `git checkout <BranchName>-start`
  * `git checkout -b <BranchName>-review`
6. Merge all progress to one stage
  * `git merge --squash <BranchName>`
7. Commit all changes in branch
  * `git add .`
  * `git commit`
8. Add feature to master version
  * `git push origin <branch>`

