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
| `--remove`, `--rm`, `-rm` | Delete sessions by list number, id, or unique id prefix, without prompting |
| `--help`, `-h` | Show help |

`project-path` defaults to the current directory.

`--list` numbers the rows so you can delete by number:

```sh
claude-sessions -l
claude-sessions --remove 2
claude-sessions -a -rm 1 3 ace1
```

Without `--list`, sessions are shown in an fzf picker. Select with Space, Enter deletes the selection, Ctrl-O resumes the highlighted session in its project directory, Esc quits. Deletion removes the transcript, session state, file history, and matching `history.jsonl` entries.

## Install

Copy `claude-sessions` into a directory on your `PATH`:

```sh
install -m 755 claude-sessions ~/.local/bin/claude-sessions
```
