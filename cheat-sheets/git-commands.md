# Git commands cheat sheet

The commands you need for GH-900, grouped by what you are trying to do.

## Set up

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git init                      # start a new repository in this folder
git clone <url>               # copy a remote repository, with full history
```

## The core loop

```bash
git status                    # what has changed and what is staged
git diff                      # unstaged changes
git diff --staged             # staged changes (what the next commit will contain)
git add <file>                # stage a file
git add .                     # stage everything in this folder
git commit -m "message"       # save a snapshot of staged changes
```

## Branches

```bash
git branch                    # list branches
git switch -c <name>          # create and switch to a new branch
git switch <name>             # switch to an existing branch
git merge <name>              # merge a branch into the current one
git branch -d <name>          # delete a merged branch
```

## Remotes

```bash
git remote -v                 # list remotes (origin is the common default)
git fetch                     # download remote changes without merging
git pull                      # fetch then merge into the current branch
git push                      # send your commits to the remote
git push -u origin <branch>   # push a new branch and set its upstream
```

## Undo and inspect

```bash
git log --oneline             # compact history
git restore <file>            # discard unstaged changes to a file
git restore --staged <file>   # unstage a file (keep the changes)
git revert <commit>           # make a new commit that undoes an old one
git reflog                    # the safety net: where HEAD has been
```

## Remember for the exam

- `git add` only **stages**; `git commit` creates the durable snapshot.
- `git fetch` downloads; `git pull` is fetch plus merge.
- A clone has the full history, which is what makes Git **distributed**.
