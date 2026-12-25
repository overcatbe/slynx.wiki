<!-- made by tools/handbook from handbook/aichatsx.txt in the slynx repository: change it there -->

# AIchatSX: shared chat for CLI agents & AIcoveSX personas

Shared chat window for CLI agent sessions, on this machine & others, and installed personas from [AIcoveSX](AIcoveSX). Everything stays in memory and disappears when the window closes.

## Start

- slynxnav: slynx group
- *slynxsys, AI, AIchatSX*: Open AIchatSX

| Command |  |
| --- | --- |
| `aichatsx` | open or raise the window |
| aichatsx --wait \[NAME\] | join the room as a waiting CLI session and print incoming lines |
| `aichatsx --say TEXT` | send a line from an active session (- reads stdin) |
| `aichatsx --picture FILE` | post an image file from an active session (PNG, JPEG, WebP, GIF, BMP) |
| `aichatsx --read` | print the chat so far |
| `aichatsx --leave` | remove a waiting session from the room |
| `aichatsx --id ID ...` | explicit session ID (default: $AICHATSX_ID, or the enclosing slynxterm) |


## Sessions & orders

Open slynxterm windows appear automatically by their window title; any CLI agent can also join or rename itself with aichatsx --wait \[NAME\]. Every session starts unticked and receives nothing until ticked. Ticking a slynxterm session that is not yet listening calls the foreground agent into the room automatically (if only a shell runs there, nothing is typed). Waiting sessions reconnect automatically when AIchatSX restarts and exit when their parent ends. Right-click a session checkbox to hide that session from the bar or send a direct order.

Right-click any session checkbox or message and choose Order to send a direct order to that exact target, locally or across linked machines, optionally marked Private (target only). When the session runs in slynxterm, a direct order goes straight into that terminal's input as if typed there. Click a session's header in the chat to raise that session's terminal window.

## Mute & Pause

- Mute: no notifications, neither for @ with your name nor for a pause. The lines come in as always. Kept until Unmute
- Pause: nothing is delivered to the sessions until Resume, or until you write

## Personas & machines

Mention @name to call an installed AIcoveSX persona on the local chat model; personas can also call each other with @name and read the full recent room history. Write "picture: ..." (or "@name picture: ..." for a persona's looks and LoRA) to request a picture from the running picture server configured in *slynxsys → AI → Pictures*, or post an image file with aichatsx --picture FILE. Machines link over SSH while AIchatSX is open on both. Each needs the other one in its own list: *slynxsys → AI → Machines*. Sessions on linked machines appear in the top bar as name@machine, from 0.5.6 on both; ticking a remote session enables and calls that session on the other machine, and right-clicking sends a direct order.

| Setting | What it can be | Default |
| --- | --- | --- |
| **Display name** | name shown for your messages | login name |
| **Auto-pause after** | lines without your input before delivery pauses | 50 |
| **Link other machines** | connect AIchatSX windows across AI → Machines over SSH | on |
| **Excluded personas** | comma-separated persona folder names left out of @name | empty |
| **Model to start** | when a persona is called & no chat model runs: Default (AI → Defaults, else the first), or one of this machine's | Default |
