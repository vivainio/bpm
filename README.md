# bpm

Bloody Project Manager: a GUI take on
[ppm](https://github.com/vivainio/personal-project-manager), written in
[Blood](https://github.com/anomalyco/blood), for macOS and Windows. Early and rough.

| View | Shows |
| --- | --- |
| Dirs | [zoxide](https://github.com/ajeetdsouza/zoxide) directories with ppm pins and visits, branch, changes and open Herdr spaces |
| Repos | your GitHub repositories, and which of them are cloned |
| PRs | your open pull requests, or those of one repository, with checks and description |
| Sessions | recent Claude Code and Codex sessions |
| Jobs | pulls, clones and checkouts started here, with their output |
| Jira | issues from a [zaira](https://github.com/vivainio/zaira) snapshot |

ppm's Luau scripting is not supported.

## Install

Download a zip from [Releases](https://github.com/vivainio/bpm/releases):

- **macOS 15+, Apple Silicon:** `bpm.app`. It isn't notarized, so macOS blocks it the first time;
  allow it under System Settings → Privacy & Security.
- **Windows 10/11, x86-64:** `bpm.exe`. It isn't signed, so SmartScreen may warn. Blood's Windows
  support is experimental.

## Use

```sh
bpm [--view dirs|repos|prs|sessions|jobs|jira] [FILTER...]
```

It needs `git`. Directories come from zoxide 0.11 or newer. On Windows, ppm's pins and visits also
need `sqlite3` on `PATH`; macOS has it. Repos and PRs need a logged-in [`gh`](https://cli.github.com). Some actions need `claude`, `codex`,
`lazygit`, `yazi`, `herdr-app` or `zaira`.

## Keys

On Windows, ⌘ is Ctrl and ⌥ is Alt.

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

`terminal` is for macOS; Windows opens PowerShell in your default terminal.

## What it writes

Pinning a directory changes ppm's own database, `~/.local/share/ppm/ppm.db`, so both programs share
pins. bpm keeps its caches in `~/.cache/bpm` and Jira pins and sorting in `~/.local/share/bpm`.

## Build

Needs [Blood](https://github.com/anomalyco/blood#get-started) 0.0.28 and, on macOS, the Xcode
Command Line Tools or, on Windows, [LLVM and the Visual Studio Build Tools](https://github.com/anomalyco/blood/blob/v0.0.28/docs/windows-bootstrap.md#what-you-need).

```sh
blood test
blood build -o bpm
```

CI builds both on every push. To release, set `version` in `package.blood` and push a matching tag,
such as `v0.1.0`.

## License

[MIT](LICENSE). The directory ranking is adapted from zoxide, also MIT; see [LICENSE-zoxide](LICENSE-zoxide).
