# Video roadmap

The planned YouTube series for GH-900, one video per lesson, mapped to exam
domains. URLs are filled in as each video is recorded and published.

When a video goes live:

1. Update the **URL** column below.
2. In the Certy content, set the matching entry in
   `content/github-foundations/youtube-videos.json` (replace `pending` with the
   real URL, add `duration_seconds`).
3. Attach it to the lesson by adding `{ "type": "youtube_video", "ref": "<slug>" }`
   to that lesson in `courses.json`, then re-run the importer.

| # | Video | Domain | Certy slug | URL |
| --- | --- | --- | --- | --- |
| 1 | What is version control? Git and GitHub in plain English | 1.0 | `ghf-video-version-control` | pending |
| 2 | Git vs GitHub: CLI, Desktop, Mobile and the web | 1.0 | `ghf-video-git-vs-github` | pending |
| 3 | Anatomy of a healthy repository | 2.0 | `ghf-video-repository-anatomy` | pending |
| 4 | Issues, pull requests and discussions | 3.0 | `ghf-video-issues-and-prs` | pending |
| 5 | Actions, Copilot and Codespaces | 4.0 | `ghf-video-modern-development` | pending |
| 6 | Planning work with GitHub Projects | 5.0 | `ghf-video-projects` | pending |
| 7 | Securing your account and repositories | 6.0 | `ghf-video-security` | pending |
| 8 | Joining the GitHub community | 7.0 | `ghf-video-community` | pending |

## Recording notes

- Keep each video tight: teach the concept, then demo it live in the student lab
  template so viewers can follow along.
- End each video by pointing to the matching hands-on task.
- British English in captions and on-screen text. No em dashes.
- Playlist: add the link here once created, and to each repository README.
