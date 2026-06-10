# GitHub CLI (gh) cheat sheet

The `gh` command brings common GitHub actions to your terminal. Optional for the
exam, but it makes the workflow click.

## Set up

```bash
gh auth login                 # sign in to GitHub
gh auth status                # check who you are signed in as
```

## Repositories

```bash
gh repo create <name> --public        # create a repository
gh repo clone <owner>/<name>          # clone a repository
gh repo view --web                    # open the current repo in a browser
gh repo fork <owner>/<name>           # fork a repository
```

## Issues

```bash
gh issue list                         # list issues
gh issue create --title "..." --body "..."
gh issue view <number>
gh issue close <number>
```

## Pull requests

```bash
gh pr create --fill                   # open a PR from the current branch
gh pr list
gh pr view <number>
gh pr checkout <number>               # check out someone else's PR locally
gh pr merge <number> --squash
```

## Handy

```bash
gh browse                             # open the repo or a file on github.com
gh run list                           # list GitHub Actions runs
gh run watch                          # follow a run live
```

## Remember for the exam

The exam does not test `gh` syntax, but knowing the CLI exists alongside GitHub
Desktop, GitHub Mobile, and github.com helps you answer "which tool" questions.
