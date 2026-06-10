# Solutions and expected outcomes

Reference outcomes for the eight tasks in the student lab template. These describe
what "done" looks like rather than a single correct answer, since most tasks are
about your own repository. Kept here, out of the template, so learners are not given
the answers up front.

## Task 01 - First commit

- `about-me.md` edited with personal details.
- History shows a commit created with `git add` then `git commit`, pushed to GitHub.

## Task 02 - Edit the README

- README has a new section using a heading, a list, and a link.
- Change renders on the repository landing page.

## Task 03 - Create a branch

- A branch created with `git switch -c`, with at least one commit.
- Branch visible on GitHub; `main` unchanged.

## Task 04 - Open a pull request

- An issue exists and is linked from the pull request with `Closes #n`.
- Pull request merged; the linked issue closed automatically.

## Task 05 - Issues and a project board

- Three labelled issues, all added to a Project board.
- A card moved across columns; an assignee set.

## Task 06 - Enable GitHub Pages

- `portfolio/index.html` personalised.
- Pages enabled; site reachable at `https://<username>.github.io/<repo>/`.

## Task 07 - Actions hello

- The sample workflow run, logs read.
- A second step added; the new run passes.

## Task 08 - Security and 2FA

- 2FA enabled on the account.
- `SECURITY.md` completed describing private reporting.
- Learner can explain what branch protection prevents.

## Common support points

- Pages not loading: check the source branch and folder, and wait a minute.
- Issue did not auto-close: confirm the closing keyword was in the pull request
  description and the pull request actually merged into the default branch.
- Workflow did not run: confirm the file is under `.github/workflows/` and the
  trigger matches what the learner did.
