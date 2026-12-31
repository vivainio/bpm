# bpm

Bloody Project Manager: a macOS GUI take on
[ppm](https://github.com/vivainio/personal-project-manager), written in
[Blood](https://github.com/anomalyco/blood). Early and rough.

| View | Shows |
| --- | --- |
| Dirs | [zoxide](https://github.com/ajeetdsouza/zoxide) directories with ppm pins and visits, branch, changes and open Herdr spaces |
| Repos | your GitHub repositories, and which of them are cloned |
| PRs | your open pull requests, or those of one repository, with checks and description |
| Sessions | recent Claude Code and Codex sessions |
| Jobs | pulls, clones and checkouts started here, with their output |
| Jira | issues from a [zaira](https://github.com/vivainio/zaira) snapshot |

ppm's Luau scripting is not supported.

## Run

Needs macOS on Apple Silicon, the Xcode Command Line Tools and
[Blood](https://github.com/anomalyco/blood#get-started) 0.0.28.

```sh
blood test
blood build -o bpm
./bpm [--view dirs|repos|prs|sessions|jobs|jira] [FILTER...]
```

Repos and PRs need a logged-in [`gh`](https://cli.github.com). Some actions need `claude`, `codex`,
`lazygit`, `yazi`, `herdr-app` or `zaira`.

## Keys

| Key | Does |
| --- | --- |
| ↑ ↓, ⏎ | select, open |
| ⌥↑ ⌥↓, ⌥⏎ | the same for branches, files and pull requests on the right |
| ⌘1 to ⌘6 | switch view |
| ⌘K or right-click | all actions |
| ⌘F, ⌘T, ⌘P | find a file, open a terminal, pin |
| ⌘G, ⌘R | show forks, reload |
| esc | close or go back |

Filters work as in fzf: `word`, `'exact`, `^start`, `end$`, `!not`. In Repos, `@name` finds a project.

## Settings

Optional, in `~/.config/bpm/config.json`:

```json
{
  "terminal": "Ghostty",
  "repos_root": "~/r",
  "orgs": ["my-org"],
  "projects": { "shop": ["shop-", "store-"] },
  "jira_db": "~/.cache/ppm/zaira.db"
}
```

A project groups the repositories whose names start with one of its prefixes, and new clones of them
go to `repos_root/project/`.

## What it writes

Pinning a directory changes ppm's own database, `~/.local/share/ppm/ppm.db`, so both programs share
pins. bpm keeps its caches in `~/.cache/bpm` and Jira pins and sorting in `~/.local/share/bpm`.

## License

[MIT](LICENSE). The directory ranking is adapted from zoxide, also MIT; see [LICENSE-zoxide](LICENSE-zoxide).
