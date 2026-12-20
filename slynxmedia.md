<!-- made by tools/handbook from handbook/slynxmedia.txt in the slynx repository: change it there -->

# slynxmedia: screen recording, video editing

Records screen, camera, system sound, microphone & edits the recordings. Every source is a track of its own.
Requires ffmpeg, X11 only.

## Start

| Command |  |
| --- | --- |
| `slynxmedia` | the projects |
| `slynxmedia --record` | start or stop a recording |
| `slynxmedia --pause` | pause or resume |
| `slynxmedia --replay` | save the replay buffer |


For keys of its own, these commands are added under *Keys*.

## Projects

Everything belongs to a project, a folder in \~/slynxmedia. Recordings & changes are saved automatically, the
recordings themselves are never changed. Import… copies video, sound, picture files into the project.

## Record

- Picture: Off, Screen, Window, Region. A window is recorded at its position, it isn't followed
- Camera: with position & size, these can be changed later in Edit
- Screen sound: everything or one program
- Microphone

Camera & microphone are off at every start. Nothing is read before Preview or Record. A red dot in the tray
shows a recording, a click on it stops it.

Format: MKV, H.264 by the graphics card (VAAPI, NVENC), else in software; sound as Opus. Sound only: FLAC.

The replay buffer keeps the last seconds while slynxmedia is open, off by default. It uses the graphics card
& the disk all the time.

## Edit: keys

| Key |  |
| --- | --- |
| **Space** | play, stop |
| **←, →** | one frame, Shift: one second |
| **Home, End** | start, end |
| **S** | cut all tracks at the playhead |
| **Shift+S** | cut only the track of the selected clip |
| **C** | razor: a click cuts, Shift+click cuts all tracks |
| **V, Esc** | back to the arrow |
| **Delete** | delete the selected clips, the gap stays |
| **Ctrl+C, Ctrl+V** | copy, paste at the playhead |
| **↑, ↓** | gain 1 dB, Shift: 6 dB |
| **+, -, Ctrl+wheel** | zoom |
| **Ctrl+Z, Ctrl+Shift+Z, Ctrl+Y** | undo, redo |
| **Ctrl+E** | export |
| **Ctrl+N, Ctrl+O, Ctrl+W, Ctrl+Q** | new project, open, close, quit |


## Edit: timeline

Add places a recording on the timeline, each source on its own track. Picture tracks are above, the top one
covers those below; sound tracks are below.

- Clip: drag to move, also to another track of its kind. Shift selects several
- Pictures: drag the end to change the length, 5 seconds at first
- Line on a clip: volume or opacity; a click sets a point, a double click removes it
- Blend at the start, Blend at the end: 0.5 seconds, drag the end to change it. Across a cut it blends both
  clips. Right click: See-through, Black, White, Remove
- Keys: a click in the lane below a selected picture sets one. Position, size, angle change evenly from key to
  key
- Add text…: a title with font, size, colour, optionally a box. A double click edits it
- Add mask: only the picture inside is visible, as a Rectangle or an Ellipse, with keys of its own
- Track header: on or off, volume, right click: New video track, New sound track, Remove track (if empty)
- Clean the sound… on a sound track: Hum, Noise, Level
- Tone… on a sound track: an equaliser with the spectrum of the track, -36 to +12 dB

In the preview a picture is moved by dragging, resized at its corners or with the wheel, turned outside the
corners. A double click resets it, Shift applies it to the whole track.

## Export

- Format of the picture: As recorded, 16:9, 9:16, 1:1
- Video: MP4 (H.264 with Opus or MP3), MKV, WebM (AV1, only if the graphics card supports it); as recorded,
  1080p, 720p
- Sound only: MP3, Opus, FLAC, WAV
- Normalise (-14 LUFS): evens out the loudness of the finished sound

Only formats the installed ffmpeg supports are offered.

## Settings

| Setting | What it can be | Default |
| --- | --- | --- |
| **Folder** | for new projects | \~/slynxmedia |
| **Frames a second** | 30, 60 | 30 |
| **Preview on at start** | on, off | off |
| **Keep the last seconds** | the replay buffer | off |
| **How many** | 10 to 600 seconds | 30 |


## Files

| File |  |
| --- | --- |
| `~/slynxmedia/` | the projects |
| `slynxmedia.edit in a project` | the timeline, plain text |
| `~/.config/slynx/media` | settings |
| `~/.local/state/slynx/media` | recent projects |
