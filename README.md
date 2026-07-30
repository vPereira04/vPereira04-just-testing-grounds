# Hey, if you are here, take this INFO

A reference of common Git and GitHub commands and what each one actually does.

## Setup & cloning

- `git clone <url>` — downloads a full copy of a remote repository (all commits, branches, tags) into a new local folder.
- `git init` — turns the current folder into a new, empty git repository.
- `git remote -v` — lists the remote repositories your local repo is linked to (e.g. `origin`).
- `git remote add origin <url>` — links your local repo to a remote at `<url>`, named `origin`.

## Everyday changes

- `git status` — shows which files are changed, staged, or untracked.
- `git diff` — shows the exact line-by-line changes not yet staged.
- `git diff --staged` — shows the changes that are staged and about to be committed.
- `git add <file>` — stages a file so it will be included in the next commit.
- `git add .` — stages every changed/new file in the current directory.
- `git commit -m "message"` — saves the staged changes as a new commit in history.
- `git commit -am "message"` — stages all tracked, modified files and commits them in one step.

## Branches

- `git branch` — lists local branches.
- `git branch -a` — lists local and remote branches.
- `git branch <name>` — creates a new branch without switching to it.
- `git checkout <name>` / `git switch <name>` — switches to an existing branch.
- `git checkout -b <name>` / `git switch -c <name>` — creates a new branch and switches to it.
- `git branch -d <name>` — deletes a local branch (only if fully merged).
- `git branch -D <name>` — force-deletes a local branch, even if not merged.
- `git push origin --delete <name>` — deletes a branch on the remote (e.g. GitHub).

## Syncing with a remote

- `git fetch` — downloads new commits/branches from the remote without merging them into your work.
- `git pull` — fetches and then merges (or rebases) remote changes into your current branch.
- `git push` — uploads your local commits to the remote branch.
- `git push -u origin <branch>` — pushes a branch and sets it to track the remote branch for future plain `git push`/`git pull`.

## Undoing things

- `git restore <file>` — discards uncommitted changes in a file, reverting it to the last commit.
- `git restore --staged <file>` — unstages a file without discarding its changes.
- `git reset --soft HEAD~1` — undoes the last commit but keeps the changes staged.
- `git reset --hard HEAD~1` — undoes the last commit and permanently discards its changes.
- `git revert <commit>` — creates a new commit that undoes the changes from a previous commit (safe for shared history).
- `git clean -fd` — deletes untracked files and directories from the working tree.

## Inspecting history

- `git log` — shows the commit history for the current branch.
- `git log --oneline --graph --all` — shows a compact visual graph of all branches and commits.
- `git blame <file>` — shows who last changed each line of a file, and in which commit.
- `git show <commit>` — shows the full details and diff of a specific commit.

## Combining work

- `git merge <branch>` — merges another branch's changes into your current branch, creating a merge commit if needed.
- `git rebase <branch>` — replays your current branch's commits on top of another branch, producing a linear history.
- `git cherry-pick <commit>` — applies a single specific commit from another branch onto your current branch.
- `git stash` — temporarily shelves uncommitted changes so you can switch context, without committing them.
- `git stash pop` — reapplies the most recently stashed changes and removes them from the stash list.

## GitHub CLI (`gh`)

- `gh repo clone <owner>/<repo>` — clones a GitHub repository using your authenticated `gh` session.
- `gh repo create <name>` — creates a new repository on GitHub.
- `gh repo fork <owner>/<repo>` — creates your own copy (fork) of someone else's repository on GitHub.
- `gh pr create` — opens a new pull request from your current branch.
- `gh pr list` — lists open pull requests on the repository.
- `gh pr merge <number>` — merges a pull request.
- `gh issue create` — opens a new issue on the repository.
- `gh repo view --web` — opens the repository's GitHub page in your browser.
