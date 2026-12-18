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
from disk…) copies a video, sound or picture file into the project folder (mp4, mov, mkv, webm, mp3, m4a,
wav, ogg, opus, flac; a phone's upright video stays upright); then it's in the list like a
recording. A right click in the list has Add and Import… too.

**Pictures** (png, jpg, webp) come in the same way. Add puts one on the row Pictures, over the others,
at the playhead (or right after the picture that's there): 5 seconds, as big as it is, a big one as
big as fits. **Drag its end** to show it longer or shorter. What's see-through in it stays so: a logo
shows the video round it. Moving, sizing, turning and blending go as with a video.

- **The playhead**: click or drag on the ruler (or in empty space); Home / End, ← → a frame
  (Shift: a second). **▶ Play** (Space) plays it with its sound from there.
- **Cut at the playhead** (S, or the Edit menu): every row in two; Shift+S only the chosen clip's
  row. Click a
  part to choose it (Shift+click: one more).
- **Razor** (the blade button, a right click, or C; V or Esc: back to the arrow): a click cuts a part right where the mouse is, only
  its row; with Shift every row. A line shows where; it snaps to the playhead and the other cuts.
- **Delete** (the key, or a right click): the chosen parts away, a gap stays (that row is black, see-through or quiet there).
- **Copy** (Ctrl+C) / **Paste** (Ctrl+V): the chosen parts, pasted at the playhead, each on its
  row, over what's there.
- **Right click** on the timeline: Normal (the arrow), Razor, Copy, Paste, Blend at the start,
  Blend at the end, Add mask, Add text…, Delete. It works on what you chose with a left click.
- **Keys**: a picture that moves, grows or turns. A chosen picture has a dark lane along its foot: a
  click in it makes a **key** (a diamond) with the place, size and angle it has there. Then go to
  another time and move, size or turn it in the preview: that makes the next key by itself, and it
  goes evenly from one to the other; before the first and after the last it stays. A click on a key
  takes the playhead to it, so what you change in the preview is that key; dragging it makes it
  sooner or later. A right click on it: **Edit** (the playhead there) and **Delete** (a double click
  too). A clip with keys takes longer to export.
- **Add text…** (right click on the timeline): a title. It comes on the row Text, over the others, at the
  playhead, for 5 seconds, and its window opens: the words (Enter: a new line), font, size (how high
  the letters are in the finished picture), colour and, if you like, a dark box behind. The preview
  shows it as you type. A double click on it in the timeline opens the window again. Otherwise it's
  like a picture: drag its end, move, size and turn it, blends, keys, a mask. It's drawn anew for the
  size it's shown in, so it stays sharp.
- **Add mask** (right click, on a chosen picture or video): only what's inside shows, round it you see the
  rows below. A thin amber row opens over the layer, and in the preview the mask has an amber frame:
  drag its sides or corners, or all of it (the wheel: bigger or smaller); it catches at the picture's
  edges and middle. Esc or a click beside it: done; a click on the thin row: back to it. A right click
  on it: **Rectangle**, **Ellipse** (with equal sides it catches as a circle), **Remove mask**. It sticks
  to its picture, moved, sized or turned. **Keys of its own**: while it's worked on, a click in its thin
  row makes one, then as with a picture's keys. Half and half: two videos, each with a mask over its
  half; what shows catches at the middle.
- **Blend at the start / Blend at the end** (right click, on the chosen parts): half a second, there at
  once. Where another part follows right after, it goes across the cut: one runs into the other.
  **Drag its end** to make it shorter or longer (it catches at 0.25, 0.5, 1 and 2 s). A **right click on
  the blend**: **See-through** (from or to nothing, the rows below show; on the lowest row that's
  black), **Black**, **White**, and **Remove**. A picture blends its own part only (a camera in its
  corner: that corner); a sound gets louder or quieter. See-through is drawn as a slope, across a
  cut as a cross, black and white as a corner of the part. The timeline keeps its length: a blend
  uses the recordings past the cut, and where one ends there, its last (or first) picture is held.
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
- **Tone…** (a right click on a sound row's name): what's in the row's sound from low (left) to high
  (right), the loud parts as hills: a mains hum is a spike at 50 Hz, hiss a carpet at the right. **The
  line over it**: click it and pull that point down or up, and that part of the sound gets quieter or
  louder (-36 to +12 dB; a double click: the point away). **Its two ends** pulled in cut the lows and
  the highs. For the whole row, after its cleaning; a flat line changes nothing. **▶ Listen** plays only
  that row with it; what you change is heard when you let go.
- **Move**: drag a part along its row, or up and down onto another row of its kind (picture or
  sound); it snaps to the playhead and other parts' edges, never onto another part.
- **Rows**: the picture rows on top, a line, then the sound rows. The upper picture row is on top
  in the picture: drag a row by its name up or down to change that. The box switches a whole row
  off (not seen, not heard); a sound row's volume: drag its bar (0 … 200 %, a double click:
  100 %) or the mouse wheel over its header. A right click on the headers: **New video track**,
  **New sound track**, **Clean the sound…** and **Tone…** (sound rows), **Remove track** (only an empty one).
  More rows than fit: a scroll bar at the right, or Shift+wheel.
- **Format** (beside Export): the finished picture's shape. As recorded (the first recording's
  size), 16:9 (1920 × 1080, YouTube), 9:16 (1080 × 1920, Shorts, Reels) or 1:1 (1080 × 1080). In
  the preview each picture is placed by hand: drag it to move it (it snaps to the middle and the
  edges), the wheel over it or a drag on its corners makes it bigger or smaller (bigger than the
  canvas too: what reaches past the edge is cut off; blown up, it gets softer). Just outside a
  corner the mouse turns it, to any angle (it catches at 0°, 45°, 90° …); a right click on it has
  **Turn left** and **Turn right**, a quarter each, and one that filled the canvas fits it again.
  A double click puts it back, straight. With Shift it's
  every part of that row at once. Each part keeps its place, so after a cut one part can show a
  detail close up. A frame shows the picture under the mouse, all of it.
- **Undo / Redo** (Ctrl+Z, Ctrl+Shift+Z), as far back as the project was opened.
- **Zoom**: Ctrl+wheel around the mouse, − / + around the playhead; a double click on the ruler
  shows all of it, from the start.
- **More room**: drag the line between the recordings and the preview, or the one over the timeline (a
  double click on it: as it was). slynxmedia remembers both. View → Reset view puts them back and
  shows the whole timeline. The wheel alone goes along the timeline.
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
change; the recordings are never changed. **Open project…** works on another one (Record records into
it then, too).

All programs: [Programs](Programs)
