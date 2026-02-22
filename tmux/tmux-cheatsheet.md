# Tmux Configuration Cheatsheet

This configuration is optimized for efficiency with Vim-like bindings and intuitive window management.

## Core Settings
- **Prefix Key:** `Alt + Space` (Replaces default `Ctrl + b`)
- **Mouse Support:** Enabled (Scroll, resize, select panes)
- **Window Indexing:** Starts at 1 (instead of 0)
- **Renumber Windows:** Enabled (Gaps are filled automatically when windows are closed)
- **Escape Time:** 0ms (No delay for escape sequences)

## Key Bindings

### Prefix Operations
Press `Alt + Space` followed by:

| Key | Action |
| :--- | :--- |
| `r` | Reload configuration file |
| `s` | Enter copy mode |
| `C-P` | Paste buffer |
| `e` | Show environment variables |
| `Enter` | Create new window |
| `v` | Split pane vertically (side-by-side) |
| `h` | Split pane horizontally (top/bottom) |
| `w` | Kill current pane |
| `W` | Kill current window |
| `f` | Toggle pane zoom (maximize/restore) |
| `+` / `=` | Resize pane Right / Left |
| `_` / `-` | Resize pane Up / Down |

### Navigation (No Prefix Required)
Direct shortcuts without pressing the prefix first:

| Key Binding | Action |
| :--- | :--- |
| `Alt + h` | Select pane Left |
| `Alt + j` | Select pane Down |
| `Alt + k` | Select pane Up |
| `Alt + l` | Select pane Right |
| `Alt + 1-9` | Switch to Window 1-9 directly |
| `Alt + \`` | Switch to the most recent window |
| `Alt + Tab` | Select next pane |
| `Ctrl + l` | Clear screen (Pass through) |

## Status Bar
- **Position:** Top
- **Style:** Minimalist with centered window list
- **Format:** Shows index and window name. Zoomed windows are marked with `[Zoomed]`.
