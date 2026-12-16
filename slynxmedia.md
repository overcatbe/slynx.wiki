<!-- made by tools/wiki-sync from data/doc/programs.md in the slynx repository: change it there -->

# slynxmedia: recording the screen and its sound

Records what's on the screen, what you hear and you, like streamers do: a game with your voice
and your face over it, a commentary on a video you show, just your voice.

It opens quiet: nothing is read, not the screen, the camera, the microphone nor the sound's
levels, until you press **▶ Preview** (the picture, the camera and the levels, live; ■ stops it
all) or **Record** (the levels show while it records).

- **Picture**: Off (sound only), the whole Screen, a Window (click it; recorded where it is now, a
  window moved afterwards isn't followed) or a Region (drag a frame). The preview shows it as it
  will be and rests while recording.
- **Camera**: On records it too; the corner (◰ ◳ ◱ ◲) and the size (S M L) are where the preview
  shows it and where the editor puts it to start with. Off at every start, like the microphone; ticked, it's
  still only read in the preview or a recording. Which camera, the corner and the size are kept.
- **Sound**: Screen sound (what's playing: games, videos, the browser) and the Microphone, each
  with its level and its recording level. Beside Screen sound: Everything, or one
  program's sound only (the programs playing now; one that's quiet for a while stays chosen, its
  sound comes back when it plays; a program with several sounds at once: its first). They follow the default output and input
  (slynxsys → Sound). The microphone is off at every start: nothing listens until you tick it, and
  while it's ticked slynxbar shows slynxmedia among who records from it.
- **Record, Pause, Resume, Stop.** A pause ends a part, Resume starts the next; Stop joins them into
  one file (no re-encoding). While it records, a red dot is in the tray (a ring while paused); a
  click on it stops and saves.
- **Keys**: none are taken. For your own (Keys → your own): slynxmedia --record starts or stops
  (slynxmedia opens if it isn't), slynxmedia --pause pauses, slynxmedia --replay saves the replay
  buffer.
- **Replay buffer** (off as it comes; slynxsys → Programs → slynxmedia): while slynxmedia is open
  and doesn't record, it keeps the last seconds of what its window says (30 as it comes), the
  microphone too if it's ticked; a thin ring with a dot in the tray shows it. Save the last … s
  (or a click on the ring) puts them into the project as Replay 1, Replay 2 …. Record stops it,
  and it comes back after. It costs: the graphics chip and the disk work all the time.

Everything goes into a **project**: a folder of its own in ~/slynxmedia. slynxmedia starts with
them: **New project** (its name, the date and time as it comes; Enter or Create) on the left, the
**projects** on the right (the newest first: when changed, how many recordings, how long; a double
click or Open opens one in Edit; Elsewhere… one in another folder, millerSX chooses). Nothing is
saved by hand: the recordings land in the folder, every change in the editor is kept at once. A new
project's folder is made at its first recording, so one left without any leaves nothing behind.
The recordings are Recording 1, Recording 2 … in it and are never changed afterwards.

The menu bar: **Project** (New project Ctrl+N, Open project… Ctrl+O, Open recent, Open from
elsewhere…, Rename…, Import from disk…, Open its folder (in millerSX), Export… Ctrl+E, Close project Ctrl+W: back
to the start, Quit Ctrl+Q), **Edit** (the editor's: Undo, Redo, Cut, Copy, Paste, Delete, Louder, Quieter, Razor, each with its
key) and **View** (Record or Edit, zoom, Play). The projects opened lately are kept in
~/.local/state/slynx/media.

In slynxsys → Programs → slynxmedia: the projects folder, 30 or
60 frames a second, and whether the preview is on at start (off as it comes).

**Every source is a track of its own**, nothing mixed: the screen, the camera, the screen sound,
the microphone, each named in the file. So the editor can turn each up or down, switch it off, cut
it or put the camera anywhere; the finished video comes out of the editor.

Video goes into an MKV (a crash never loses what was recorded so far): H.264 made by the graphics
chip where it can (VAAPI on AMD and Intel, NVENC on NVIDIA), so a game doesn't suffer; else in
software (libx264, VP9, MPEG-4). The sound in it is Opus; sound only is FLAC (two sources: an MKA
with two FLAC tracks). ffmpeg does the
recording, so it must be installed; X11 only. Each source has an ffmpeg of its own (all in one, the
screen loses frames waiting for the sound); Stop puts them side by side into the one file, by the
time each started, without re-encoding. Should slynxmedia crash, they stay in the project as they
are ("Recording 1 (part 1) (screen).mkv" and so on), each a good file the editor can use.

**Edit** (the second tab) works on the project: its recordings on the left (Add, or a double
click, puts one at the end of the timeline, each of its tracks on its row: Screen, Camera, Screen
sound, Microphone), the preview (the finished picture at the playhead: the camera in its corner,
rows switched off left out), the timeline under it. **Import…** (beside Add, or Project → Import
from disk…) copies a video or sound file into the project folder (mp4, mov, mkv, webm, mp3, m4a,
wav, ogg, opus, flac; a phone's upright video stays upright); then it's in the list like a
recording.

- **The playhead**: click or drag on the ruler (or in empty space); Home / End, ← → a frame
  (Shift: a second). **▶ Play** (Space) plays it with its sound from there.
- **Cut** (S): every row in two at the playhead; Shift+S only the chosen clip's row. Click a
  part to choose it (Shift+click: one more).
- **Razor** (C; V or Esc: back to the arrow): a click cuts a part right where the mouse is, only
  its row; with Shift every row. A line shows where; it snaps to the playhead and the other cuts.
- **Delete**: the chosen parts away, a gap stays (that row is black, see-through or quiet there).
- **Copy** (Ctrl+C) / **Paste** (Ctrl+V): the chosen parts, pasted at the playhead, each on its
  row, over what's there.
- **Right click** on the timeline: Normal (the arrow), Razor, Copy, Paste, Fade in, Fade out, Blend
  into the next, Delete. It works on what you chose with a left click.
- **Fade in / Fade out** (right click): from or to black or white, 0.5, 1 or 2 s (None takes it
  away). A picture fades its own part (a camera in its corner: that corner); a sound part fades
  its volume. Shown as a dark or light corner on the part.
- **Blend into the next** (right click, a part another follows right after on its row): the two
  run into each other across the cut, 0.5, 1 or 2 s, half before and half after it. It uses the
  recordings past the cut, so the timeline keeps its length; where a recording doesn't reach
  that far, the blend is shorter. Shown as a cross over the cut. Picture and sound alike.
- **Gain** (↑ / ↓, Shift: 6 dB; Edit → Louder / Quieter): the chosen sound parts louder or quieter,
  from silent up to +12 dB. The part shows it ("+4 dB"), its waveform follows.
- **The line on a part**: on a sound part its volume, on a picture part how much of it shows (at
  the top: all of it). A click on the line makes a point there, drag points along and up or down,
  a double click takes one away; between the points the line runs straight. Fades in and out,
  a picture fading over the one under it, the music dipped while someone talks: all with the line.
- **Clean the sound…** (a right click on a sound row's name): Hum (rumble and the mains hum, 50 Hz
  and its overtones), Noise (steady hiss and fans; the row's noise level is measured once when
  ticked) and Level (loud and quiet speech evened out), for the whole row, before each part's
  gain. **▶ Listen** plays only that row from the playhead, cleaned as ticked; a tick changes it
  as it plays.
- **Move**: drag a part along its row, or up and down onto another row of its kind (picture or
  sound); it snaps to the playhead and other parts' edges, never onto another part.
- **Rows**: the picture rows on top, a line, then the sound rows. The upper picture row is on top
  in the picture: drag a row by its name up or down to change that. The box switches a whole row
  off (not seen, not heard); a sound row's volume: drag its bar (0 … 200 %, a double click:
  100 %) or the mouse wheel over its header. A right click on the headers: **New video track**,
  **New sound track**, **Clean the sound…** (sound rows), **Remove track** (only an empty one).
  More rows than fit: a scroll bar at the right, or Shift+wheel.
- **Format** (beside Export): the finished picture's shape. As recorded (the first recording's
  size), 16:9 (1920 × 1080, YouTube), 9:16 (1080 × 1920, Shorts, Reels) or 1:1 (1080 × 1080). In
  the preview each picture is placed by hand: drag it to move it (it snaps to the middle and the
  edges), the wheel over it or a drag on its corners makes it bigger or smaller (bigger than the
  canvas too: what reaches past the edge is cut off; blown up, it gets softer), a double click
  puts it back. With Shift it's
  every part of that row at once. Each part keeps its place, so after a cut one part can show a
  detail close up. A frame shows the picture under the mouse, all of it.
- **Undo / Redo** (Ctrl+Z, Ctrl+Shift+Z), as far back as the project was opened.
- **Zoom**: Ctrl+wheel around the mouse, − / + around the playhead; a double click on the ruler
  shows all of it. The wheel alone goes along the timeline.
- **Export** asks every time: the format, the size, the name (the last ones chosen come first;
  a video's and the sound's apart), then makes it in the project. **Even loudness** evens the
  finished sound out to -14 LUFS (what YouTube and the others play at), the loudest peaks under
  -1 dB.
  - A video: MP4 (H.264 + Opus; YouTube, browsers, phones), MP4 with MP3 (for old devices that
    don't know Opus), MKV, WebM (AV1 + Opus, small; only where the graphics chip makes AV1). Size:
    as recorded (or the format's size), 1080p or 720p (the shorter side). H.264 and AV1 by the graphics chip where it can.
  - The sound only (a project without picture: only these; a video's mix as a podcast): MP3,
    Opus, FLAC (lossless), WAV (uncompressed, for other programs).
  - Only what this ffmpeg can make is offered: Slackware's has no AAC (so no M4A), and an AMD chip
    makes no VP9.

The timeline is kept in the project folder as slynxmedia.edit (plain text), saved with every
change; the recordings are never changed. **Open…** works on another project (Record records into
it then, too). Not yet: blends (to black, A/B), keyframes.

All programs: [Programs](Programs)
