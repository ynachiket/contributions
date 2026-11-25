# Open-protocol contributions (agent-readable)

`contributions.json` is a machine-readable record of GitHub contributions by `ynachiket` (independent capacity) to Universal Commerce Protocol repos (`ucp`, `conformance`, `samples`), Poppy (`personal-agent-protocol/personal-agent-protocol`) and `igrigorik/ucp-contributors`. It mirrors the human-friendly wins Page (source: `wins-page-source.txt`) and adds items found by sweeping the repos. `contributions.schema.json` is its JSON Schema (draft 2020-12).

Each entry is one thread (PR or issue) where he did something. All data was read from GitHub with read-only `gh` calls. Nothing is claimed that GitHub does not show. Empty values mean "none found", not "unknown".

## Fields

| Field | Meaning |
| --- | --- |
| `id` | Stable slug, e.g. `ucp-conformance-pr-130`. Spec repo `ucp` uses `ucp-pr-N` / `ucp-issue-N`. |
| `repo`, `number` | `owner/name` and thread number. |
| `thread_type`, `thread_title`, `thread_url`, `thread_author` | The PR or issue. |
| `role` | `author` (own PR), `proposer` (opened issue), `reviewer` (submitted a PR review), `commenter`. |
| `contribution_type` | `authored_pr`, `review_approve`, `review_comment`, `review_changes_requested`, `issue_opened`, `comment`. The strongest one for the thread. |
| `contribution_urls` | Exact URLs of his PR/issue, comments and reviews in the thread. |
| `date_first`, `date_last` | UTC dates of his first and last activity (merge or close date for his own merged or closed PRs). |
| `status` | His contribution's state: `merged`, `draft`, `closed`, `adopted` (a thread author or maintainer verifiably took a point of his), `pending` (nobody has replied), `open` (thread open, engaged, no adoption). |
| `thread_state` | Live GitHub state: `open`, `closed`, `merged`. |
| `outcome` | One sentence on what changed because of it; `null` if nothing yet. |
| `adopted_in` | Full commit SHAs, or comment/PR URLs where the adoption is stated. Verified only. |
| `credited_by` | Handles who credited him in the thread. |
| `collaborators_credited` | Handles he thanked or credited in his own comments. |
| `maintainer_engagement` | Handles who engaged and are maintainers: on the UCP Shopping Tech Council roster (matched by public profile name), repo maintainers who merged, closed or approved, or Poppy's main committer. A conservative list, not exhaustive. |
| `topics`, `related`, `notes` | Tags, related entry ids or URLs, short free text. |

`summary` holds counts by contribution type, status, thread type and repo, plus `merged_prs` (authored PRs that are merged).

## Updating

1. Add or edit one object in `contributions` (keep it sorted by `date_last`, newest first). Re-check live state with `gh pr view` / `gh issue view` and list his activity with `gh api repos/OWNER/REPO/issues/N/comments`, `.../pulls/N/reviews` and `.../pulls/N/comments`.
2. Recompute `summary` (counts must add up to `total`) and set `generated_at` to the current ISO-8601 time with offset.
3. Validate: `python3 -m jsonschema -i contributions.json contributions.schema.json` (needs the `jsonschema` package).
4. Update the human Page to match; the two should agree.

Never put employer names in this file. Only read from GitHub; do not post to it.
