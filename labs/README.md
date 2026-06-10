# Lab walkthroughs (instructor notes)

These notes accompany the eight hands-on tasks in the
[student lab template](https://github.com/CertyPro/certy-gh900-student-lab-template),
organised by exam domain. Use them to teach, to record videos, or to support
learners who get stuck. The learner-facing instructions live with each task; these
notes add the teaching angle and the common mistakes to watch for.

## Domain 1.0 - Git and GitHub basics

**Tasks:** 01 (first commit), 03 (create a branch).

- Demonstrate `git status` and `git diff` before staging so learners see the
  difference between the working tree, the staging area, and a commit.
- Common mistake: treating `git add` as a save. Make the staging idea concrete.
- Reinforce that a clone holds the full history (distributed), and the GitHub flow
  order: branch, commit, pull request, review, merge.

## Domain 2.0 - Working with repositories

**Tasks:** 02 (edit the README), 06 (enable GitHub Pages).

- Tour the key files live: README on the landing page, then LICENSE, CONTRIBUTING,
  CODEOWNERS, SECURITY, .gitignore.
- For Pages, the simplest reliable path is publishing from the root or a `/docs`
  folder on `main`. Show the published URL pattern.
- Common mistake: expecting Pages to serve from an arbitrary subfolder without
  configuration.

## Domain 3.0 - Collaboration

**Tasks:** 04 (open a pull request), plus a sandbox contribution.

- Show issues vs pull requests vs discussions and when each is right.
- Demonstrate a closing keyword (`Closes #1`) and watch the issue close on merge.
- Use the sandbox to show a real fork to pull request to review to merge cycle.

## Domain 4.0 - Modern development

**Task:** 07 (Actions hello).

- Read the sample workflow: events in `on:`, a job on a runner, ordered steps.
- Trigger via `workflow_dispatch` so nobody has to push to see a run.
- Mention secrets and matrix builds as the next ideas without overloading beginners.

## Domain 5.0 - Project management

**Task:** 05 (issues and a project board).

- Build a board live, add issues, move a card, set an assignee.
- Contrast a flexible Project with a simple repository milestone.

## Domain 6.0 - Privacy, security, and administration

**Task:** 08 (2FA and SECURITY.md).

- Walk through enabling 2FA and saving recovery codes.
- Map each control to the risk it reduces: 2FA to account takeover, branch
  protection to unwanted merges, roles to over-broad access, Dependabot to
  vulnerable dependencies, secret scanning to leaked credentials.

## Domain 7.0 - The GitHub community

**Activity:** sandbox contribution, then the capstone.

- Stress reading the README and CONTRIBUTING before doing significant work.
- Cover forking, codes of conduct, licences, Sponsors, Marketplace, and InnerSource.
