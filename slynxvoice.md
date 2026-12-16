<!-- made by tools/wiki-sync from data/doc/programs.md in the slynx repository: change it there -->

# slynxvoice: a voice tried on any text

slynxvoice says any text you write with a voice, through the voice server slynxsys runs (AI → Voice:
S2 Pro, started when needed). Start it from the menu (slynx group), from slynxsys → AI → Voice
(Open slynxvoice), or with `slynxvoice`. `slynxvoice <folder>` opens a voice (AIcoveSX → a persona
→ Voice → Edit… does that), `slynxvoice <sound file>` takes the file as Other clip…,
`slynxvoice name.voice.zip` imports it. It works on its own; AIcoveSX's voices are simply there
when you have any, and whatever you change for a persona's voice here, AIcoveSX follows at once.

- **Voice**: your own voices first, then your personas' (from AIcoveSX), or any sound file (Other
  clip…: its first 30 s), or ● Record (30 s at most). ▶ plays the clip. **Save** (under the table)
  saves the words and the table into the voice that's open, wherever it lives (a persona's or your
  own); on a clip that isn't a voice yet it's Save as…. **Save as…** makes the clip, its words and
  the table a new voice. **For** says whose: one of your
  own (for anything: narrating a video, a persona later through AIcoveSX → a persona → + New → From
  slynxvoice…) or a persona's. Opened from a persona's voice it starts on that persona, and the name
  is its next free one (Nate_1 …). It asks whose voice it is; 15 s of clip at least. Your own voices live in ~/.local/share/slynx/voices,
  a folder each (clip.wav and voice.txt, the same as a persona's).
- **Voice ▾** (next to Save as…): **Rename…** (its name and whose voice it is; a persona
  that speaks with it follows), **Delete…** (into the trash), **Export…**, **Import…**.
- **Export…** packs a saved voice into one file, `name.voice.zip` (a zip): its clip, its words and
  its settings for every model, for passing on or keeping (only with "my own or a made-up voice"
  ticked). millerSX shows it with a voice's icon, and a double click imports it into slynxvoice.
  **Import…** takes such a file, any zip with a voice in it, or the voice out of an AIcoveSX persona's zip, as one of your own voices: only the
  clip (15 to 30 s, 5 MB at most, made anew) and its voice.txt are taken, and it has to say whose
  voice it is.
- **Words**: what's said in the clip. The voice clones closer with them. Listen fills them in
  through slynxsys's speech server.
- **The table** (right), every row with what it does beside it. Its heading names the model the
  voice server runs (slynxsys → AI → Voice): the table is that model's. A voice keeps one set per
  model, so switching models loses nothing.
  - **Seed**: the dice. The same number gives the same take again; empty is a new one each time.
    Keep this seed (at the bottom) holds the last take's.
  - **How** the voice puts a text together: **carry on** (the one it starts with: in pieces, each
    hearing the piece before, so it sounds of a piece and stays level), **all at once** (cut only
    where it gets long), **in pieces** (also where the volume turns). It's the voice's own, kept
    with it; AIcoveSX speaks the same way.
  - **The model**: temperature (how daring, up to 3), top-p and top-k (how many likely sounds it
    may pick from), repetition and its window (how hard it avoids sounds it just made, over how
    many: 16 is about 0.75 s), fine detail (sampled: the voice's colour varies, as in Fish Audio's
    own code; safest: always the likeliest, flatter), and the max length of a piece (3000 is about
    2 minutes). Empty is the model's own (S2 Pro in llama.cpp: 0.8, 0.8, 30, 1.1 over 16). S2 Pro
    in llama.cpp as it comes uses only its own; a llama.cpp that takes them from the request is
    needed for these. A model that doesn't take them has them greyed out.
  - **The sound afterwards**, made by slynxvoice for every voice server: speed (0.5 to 2, the voice
    stays the same), loudness (each piece kept at that many LUFS, so the voice doesn't fade away;
    empty is -16, speech level; a piece that starts with a whisper, `[low voice]`, `[volume down]` …
    8 quieter, one with `[shouting]`, `[loud]` … 4 louder, and a sentence that turns the volume
    starts a new piece; 0 leaves the sound as the model made it), the gap between pieces, the
    piece (a long text is cut at a sentence's end after that many characters, which keeps the
    voice from drifting), and denoise (off, light, strong: hiss and hum taken out of the finished
    sound; strong can make the voice sound thin. Off is the default. A clean clip is the better
    cure: clean, about 15 s, and its exact words written down).
  - Each row has a slider and a box; empty is the model's own. **Reset** empties them all, **Fish
    defaults** sets Fish Audio's own (0.7, 0.7, 30, repetition off, window 10). **Save** writes
    the words and the whole table into the voice that's open, as that model's settings
    (its voice.txt: a `[s2-pro]` … section each; the others stay). AIcoveSX speaks
    with them: the same settings, sent the same way, for the model its voice server runs.
- The text goes to the model as How says; a `[pause 2s]` is always silence made by slynxvoice.
- **The text**: yours, as long as you like. **Tags…** (under it) opens the Tags window, a window of
  its own to put wherever you like (next to it, on another screen; it opens again where it was):
  Moods, Speaking, Sounds and Pauses, each folding, with its families (Anger, Sadness, Pace, Laughs
  …) and every tag as a small button; a click puts its tag where the cursor is:
  `[furious]`, `[speaking through tears]`, `[whisper]`, `[inhale]`, `[short pause]`, or your own
  words with Add (`[tired, a bit amused]`). S2 Pro knows the 34 its makers name (all in the window)
  and takes any description besides. A tag colours what follows it, up to the next one; two at once
  at most. Tags go anywhere, in the middle of a sentence too.
  `[pause 2s]` is that much silence (0.1 to 10 s), made by slynxvoice itself.
  Tags belong to the model: S2 Pro takes them anywhere in the sentence; a model that takes none
  gets the text without them (it would say "laughing" out loud), and the Tags window greys them
  out. Pauses work with every model.
- **Generate** says it, and it plays straight away. **Save sound…** keeps it as an MP3 (or a WAV).
  The text and what you chose are still there next time.

### Voices: what goes where, why llama.cpp, and the patch

**What a voice is.** A voice model is the engine: a big file (S2 Pro …) that has learned to
turn text into speech. A voice is what you give it: a clip of 15 to 30 s and the words said in it.
The model listens to the clip and speaks like it, no training needed (cloning). So a voice isn't
tied to one model: models come and go, your voices stay. Next to its clip a voice keeps its
settings, one set per model.

**What goes where.**
- slynxsys → AI → Voice: the voice server and its models (download S2 Pro there).
- slynxvoice: making voices and tuning them. Your own voices, and your personas'.
- AIcoveSX: personas speaking with their voice, with exactly the settings you saved in slynxvoice.

**To start, the way we use it ourselves:**
1. slynxsys → AI → Voice: Download S2 Pro (read Fish Audio's licence first: personal,
   non-commercial use). llama-server is found by itself, or choose it there.
2. slynxvoice: ● Record or Other clip… (15 to 30 s of one voice, clear, no music), Listen fills in
   its words, Generate, tune the table, **Save as…**
3. AIcoveSX → a persona → Voice: + New → From slynxvoice…, pick it, Save. (Or the other way
   round: + New → In slynxvoice…, and Save as… there is for that persona already.)

More when you want it: other voice models in AI → Voice (each its own line, its own settings in
every voice), every knob in the table, Export… and Import… to pass a voice on.

**Why llama.cpp.** One program for every model: the chat and the voice run on the same
llama-server, no Python, on AMD, NVIDIA or only the processor. A new model is a new file, not a new
program. Its voice support is new, though, and will change: some knobs aren't there yet, some
models can't do everything their makers' own code can.

**The patch.** llama.cpp as it comes runs S2 Pro with fixed settings: the table's model knobs do
nothing, and the fine detail of the voice is always the safest, which sounds flat. slynx brings a
patch for that, in two parts: `common.patch` (the server takes the knobs from the request, for any
model) and `s2-pro.patch` (S2 Pro uses them, and its fine detail is sampled as in Fish Audio's own
code). They're in /usr/local/share/slynx/llama/ (or /usr/share/slynx/llama/ from a package). In
llama.cpp's folder:

    git apply /usr/local/share/slynx/llama/common.patch
    git apply /usr/local/share/slynx/llama/s2-pro.patch

then build llama.cpp as its own guide says (docs/build.md, with the flags for your graphics card),
and choose that llama-server in slynxsys → AI → Voice if it isn't the one found. Without the patch
everything still works, with the model's own settings. `git apply --check` first says whether it
fits: llama.cpp changes every day, and when it moves on so far that the patch no longer applies,
a newer slynx brings a new one. Each patch says at its top which llama.cpp it was made for.

All programs: [Programs](Programs)
