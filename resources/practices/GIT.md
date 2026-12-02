# Git Cheatsheet (Basic → Advanced)

![Image](../images/git-workflow.png)

## Basic

| Command | Description |
|---------|-------------|
| `git init` | Start a new repository |
| `git clone <url>` | Copy a remote repository |
| `git status` | Check changes |
| `git add <file>` | Add a file to the stage |
| `git add .` | Add all files |
| `git commit -m "message"` | Save changes |
| `git log` | View commit history |
| `git diff` | View unstaged changes |

## Intermediate

| Command | Description |
|---------|-------------|
| `git branch` | List branches |
| `git branch <name>` | Create a new branch |
| `git checkout <name>` | Switch branch |
| `git switch <name>` | Modern alternative to checkout |
| `git merge <branch>` | Merge branch into the current one |
| `git stash` | Save uncommitted changes |
| `git stash pop` | Restore saved changes |
| `git reset --soft <commit>` | Undo but keep changes staged |
| `git reset --hard <commit>` | Reset and delete changes |
| `git pull` | Fetch and merge remote changes |
| `git push` | Send commits to remote |

## Advanced

| Command | Description |
|---------|-------------|
| `git rebase <branch>` | Reapply commits onto another branch |
| `git cherry-pick <commit>` | Apply a specific commit |
| `git revert <commit>` | Undo a commit with a new commit |
| `git reflog` | History of all actions |
| `git bisect` | Find the commit that introduced a bug |
| `git blame <file>` | See who edited each line |
| `git tag <name>` | Mark a commit |
| `git push origin --tags` | Push tags to remote |

## Mirror

| Command | Description |
|---------|-------------|
| `git clone --mirror <url>` | Clone the full repository (includes all refs) |
| `git remote update` | Update mirror with remote changes |
| `git push --mirror <url>` | Push all refs (branches, tags) to a new remote |
| `git remote add mirror <url>` | Add a second remote as a mirror |
| `git fetch --all` | Fetch from all remotes |
| `git push --all <remote>` | Push all branches |
| `git push --tags <remote>` | Push all tags |
