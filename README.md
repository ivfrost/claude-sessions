# claude-sessions

List and delete Claude Code sessions from the terminal.

## Requirements

- Python 3
- [fzf](https://github.com/junegunn/fzf) for interactive mode

## Usage

```sh
claude-sessions [--list] [--all] [--active] [--remove TARGET...] [project-path]
```

| Flag | Description |
| --- | --- |
| `--list`, `-l` | Print sessions and exit instead of opening the picker |
| `--all`, `-a` | Include sessions from every project (default: current directory only) |
| `--active` | Also show currently running sessions (marked with a green `●`) |
| `--remove`, `--rm`, `-rm` | Delete sessions by id or unique id prefix, without prompting |
| `--help`, `-h` | Show help |

`project-path` defaults to the current directory.

Delete sessions by id or unique prefix:

```sh
claude-sessions -a --rm 414a61d7
claude-sessions --remove 414a61d7-f114-4b1c-aeee-6776e3e63e1a
```

Without `--list`, sessions are shown in an fzf picker. Select with Space, Enter deletes the selection, Ctrl-O resumes the highlighted session in its project directory, Esc quits. Deletion removes the transcript, session state, file history, and matching `history.jsonl` entries.

## Install

Copy `claude-sessions` into a directory on your `PATH`:

```sh
install -m 755 claude-sessions ~/.local/bin/claude-sessions
```
