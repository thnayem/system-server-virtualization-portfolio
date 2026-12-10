# Linux Terminal: Practical Tips & Tricks

A collection of Bash keyboard shortcuts and small workflow habits drawn from hands-on Linux administration experience. These are practical productivity tips, not a claim that shortcuts replace diagnosis, change control or verification.

The examples below assume an interactive Bash shell with the usual Readline key bindings. Terminal emulators, shell configuration and keyboard layouts can affect some shortcuts.

## 1. Search command history with Ctrl + R

Use reverse history search to find a command you have run before.

1. Press `Ctrl + R`.
2. Type a distinctive part of the command.
3. Press `Ctrl + R` again to move to an older match.
4. Press `Enter` to run the displayed command, or the right arrow to bring it onto the prompt for editing.
5. Press `Ctrl + G` to cancel the search and return to the prompt.

**Practical note:** Read the full command before executing it. A matching history entry may contain an old hostname, path, interface, service name or option that is not appropriate for the current task.

## 2. Reuse the previous command's last argument with Alt + .

When typing a new command, `Alt + .` inserts the last argument from the previous command. Press it repeatedly to cycle through earlier commands' final arguments.

For example:

```bash
ls -lh /var/log
less <press Alt + .>
```

The second command can reuse `/var/log`.

If your terminal captures Alt differently, try pressing `Esc`, then `.`.

## 3. Move quickly within a command line

| Shortcut | Action |
|---|---|
| `Ctrl + A` | Move to the beginning of the line |
| `Ctrl + E` | Move to the end of the line |
| `Alt + B` | Move back one word |
| `Alt + F` | Move forward one word |
| `Ctrl + W` | Delete the word before the cursor |

These are useful when editing a long command without clearing and retyping it.

## 4. Cut and restore parts of a command

| Shortcut | Action |
|---|---|
| `Ctrl + U` | Cut from the cursor to the beginning of the line |
| `Ctrl + K` | Cut from the cursor to the end of the line |
| `Ctrl + Y` | Paste (yank) the most recently cut text |

This can help rearrange a command safely. Review the edited command before pressing Enter.

## 5. Edit a long command in your configured editor

Press `Ctrl + X`, then `Ctrl + E` to open the current command line in the editor configured for Bash (commonly through `$EDITOR` or `$VISUAL`). Save and close the editor to return the command to the shell prompt.

This is handy for long or multi-line commands. Check which editor is configured and remember that returning to the prompt does not execute the command until you submit it.

## 6. A few habits that matter more than speed

- Read a command before running it, especially one recalled from history.
- Confirm the current user, host, directory and target before making a change.
- Understand whether a command is read-only or changes system state.
- For production changes, assess impact, follow the approved change process, prepare a backup or rollback path where appropriate, and verify the service afterward.
- Avoid pasting commands you do not understand. Break complex work into steps and inspect the output.

## Personal observation

A lot of useful Linux knowledge comes from watching how experienced administrators work, asking questions and practising small techniques regularly. I still look up things and learn new approaches. The goal is not to type faster at any cost; it is to work more clearly and carefully.

---

**Scope:** These notes focus on Bash interactive command-line shortcuts. They may behave differently in other shells or terminal applications.

**Documentation note:** This page reflects practical learning and hands-on experience. It is not a record of a specific customer incident or a claim that every example has been tested on every distribution.
