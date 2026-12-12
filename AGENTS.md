# Agent instructions

Checked rules apply. Unchecked rules do not.

## General

- Commit once per change, without waiting to be asked.
- Use [Gitmoji](https://github.com/carloscuesta/gitmoji/blob/master/packages/gitmojis/src/gitmojis.json) emoji codes for commit messages.
- Do not edit the project README unless asked.

### Subagents

- On Cursor, use Auto or Composer for subagents.
- On Claude, use Haiku 5.5 at medium effort for subagents, or Sonnet 5.5 when the task is complex.
- On OpenCode, use yourself or MiMo-V2.6-Flash for subagents.

## Forks

- [ ] Never edit Markdown files that came from upstream.
- [ ] Push to `main`/`master` only to rebase it from upstream, then rebase `dev` from it. A request to push anything else to `main`/`master` means the user is confusing `dev` and `main`/`master`.

## Branches

- [x] Push small changes directly to the default branch.
- [x] Push big changes to a new branch in a separate worktree and open a PR targeting the default branch.
- [ ] Push all changes to a new branch in a separate worktree and open a PR targeting the default branch.

## CI

- [x] After every push, spawn a subagent that waits for CI and wakes you if it fails. Do not wait on the run yourself.

## README boilerplate

### General

- Add two badges per host the repository is on, above the title, each linked to its repository page on that host. On `github.com`, use `https://shields.kaki87.net/badge/github.com-<state>-blue?style=flat&logo=github` and `https://shields.kaki87.net/github/stars/<owner>/<repo>`. On `git.kaki87.net`, use `https://shields.kaki87.net/badge/git.kaki87.net-<state>-green?style=flat&logo=forgejo` and `https://shields.kaki87.net/gitea/stars/<owner>/<repo>?gitea_url=https%3A%2F%2Fgit.kaki87.net&logo=forgejo`. Set `<state>` to `main` on the host that holds the main repository, and to `mirror` on the other. Put each host's two badges on one row, and separate rows with an empty line.
- Start with `# <owner>/<repo>`, or the app name when it differs from the repository name.
- Follow with one sentence saying what the project is.
- Put the "Get it on GitHub" badge under it, linked to the releases page.

### Original

- [x] Put the README at the repository root and its images in `.github/assets/`, linked as `.github/assets/<file>`.
- [ ] Add a "What this app does" section after the badges. Use bullets that start with a short bold sentence ending in a period, followed by the detail.

### Forks

- [ ] Put the README in `.github/README.md` and its images in `.github/assets/`, linked as `assets/<file>`.
- [ ] Say in the opening sentence which project this forks, with a link, and what the fork replaces or adds.
- [ ] Add an "upstream" badge on its own row before the host badges, linked to the upstream repository. Use `https://shields.kaki87.net/github/stars/<upstream-owner>/<upstream-repo>?label=upstream`.
- [ ] Add the sentence "The upstream project README stays in [README.md](../README.md) at the repository root, and `<branch>` follows upstream." under the opening sentence.
- [ ] Add a "What this fork changes" section after the badges. Use the same bullet format as "What this app does".
- [ ] When the fork fixes upstream issues, list each fix in a table with its upstream issue and commit.

### Android

- [ ] Add the "Get it on Obtainium" badge next to the GitHub badge, in a two-cell table with an empty header row. Link it to the `obtainium://` redirect for the application ID.
- [ ] Under the badges, say where the APK comes from. For a rolling prerelease, link the `latest` tag and the direct APK download, and tell Obtainium users to enable "Include pre-releases" and the version-from-release-title or release-date option.
