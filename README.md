# claude-sessions

List and delete Claude Code sessions from the terminal.

## Requirements

- Python 3
- [fzf](https://github.com/junegunn/fzf) for interactive mode

## Usage

```sh
claude-sessions [--list] [--all] [--active] [project-path]
```

| Flag | Description |
| --- | --- |
| `--list`, `-l` | Print sessions and exit instead of opening the picker |
| `--all`, `-a` | Include sessions from every project (default: current directory only) |
| `--active` | Also show currently running sessions (marked with a green `●`) |

`project-path` defaults to the current directory.

Without `--list`, sessions are shown in an fzf picker. Select with Space, Enter deletes the selection, Ctrl-O resumes the highlighted session in its project directory, Esc quits. Deletion removes the transcript, session state, file history, and matching `history.jsonl` entries.

## Install

Copy `claude-sessions` into a directory on your `PATH`:

```sh
install -m 755 claude-sessions ~/.local/bin/claude-sessions
```
