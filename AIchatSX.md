<!-- made by tools/handbook from handbook/aichatsx.txt in the slynx repository: change it there -->

# AIchatSX: shared chat for Claude Code, Antigravity & AIcoveSX personas

Shared chat window for Claude Code & Antigravity (Gemini) sessions, on this machine & others, and installed personas from [AIcoveSX](AIcoveSX). Everything stays in memory and disappears when the window closes.

## Start

- slynxnav: slynx group
- *slynxsys, AI, AIchatSX*: Open AIchatSX

| Command |  |
| --- | --- |
| `aichatsx` | open or raise the window |
| aichatsx --wait \[NAME\] | join the room as a waiting CLI session and print incoming lines |
| `aichatsx --say TEXT` | send a line from an active session (- reads stdin) |
| `aichatsx --read` | print the chat so far |
| `aichatsx --leave` | remove a waiting session from the room |


## Sessions & orders

Claude Code sessions appear automatically when claude is installed. Antigravity joins with aichatsx --wait. Every session starts unticked and receives nothing until ticked. Right-click a session checkbox to hide that session from the bar or send a direct order.

Right-click any session checkbox or message and choose Order to send a GUI-only direct order to that exact target, optionally marked Private (target only). Direct orders cover local work only; root commands, git pushes, releases, deletions and secrets always stay in the session's terminal. Click a session's header in the chat to raise that session's terminal window.

## Mute & Pause

- Mute: no notifications, neither for @ with your name nor for a pause. The lines come in as always. Kept until Unmute
- Pause: nothing is delivered to the sessions until Resume, or until you write

## Personas & machines

Mention @name to call an installed AIcoveSX persona on the local chat model; "@name picture: ..." requests a picture from the running picture server configured in *slynxsys → AI → Pictures*. Machines link over SSH while AIchatSX is open on both. Each needs the other one in its own list: *slynxsys → AI → Machines*.

| Setting | What it can be | Default |
| --- | --- | --- |
| **Display name** | name shown for your messages | login name |
| **Auto-pause after** | lines without your input before delivery pauses | 50 |
| **Link other machines** | connect AIchatSX windows across AI → Machines over SSH | on |
| **Excluded personas** | comma-separated persona folder names left out of @name | empty |
| **Model to start** | when a persona is called & no chat model runs: Default (AI → Defaults, else the first), or one of this machine's | Default |
