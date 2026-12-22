<!-- made by tools/handbook from handbook/slynxvoice.txt in the slynx repository: change it there -->

# slynxvoice: text to speech with cloned voices

Speaks any text with a voice cloned from a short clip, through the voice server set up in slynxsys (llama-server, for example with S2 Pro). The server starts when needed. A voice consists of a clip of 5 to 30 seconds, the words spoken in it, settings for each model. It isn't tied to a model, no training is needed.

## Start

- slynxnav: slynx group
- *slynxsys, AI, Voice*: Open slynxvoice
- AIcoveSX: in the AI persona's window under Voice

| Command |  |
| --- | --- |
| `slynxvoice` | the last state of the window |
| `slynxvoice folder` | open this voice |
| `slynxvoice file` | use this sound file as the clip |
| `slynxvoice name.voice.zip` | import this voice |
| `slynxvoice --for folder` | Save as… is preset to the AI persona with this folder |


## Create a voice

1. ● Record or Other clip…: one speaker, clear, no music, about 15 seconds. At most 30 seconds are used. 2. Words: the exact words of the clip. Listen fills them in through the *speech server*. 3. Generate, change the settings until it fits. 4. Save as…: For selects the user or an AI persona, Source states whose voice it is.

Save writes words & settings into the open voice. AIcoveSX uses exactly these settings. Voice ▾ contains Rename…, Delete… (to the trash), Export…, Import….

## Export, import

Export… writes clip, words, settings to one file, name.voice.zip. It has to be confirmed that the voice is the user's own or made up. Import… takes such a file or the voice from an exported AI persona: 5 to 30 seconds, 5 MB at most, only with a source. A double click in millerSX imports it too.

## Text

Tags in square brackets control the delivery: \[whisper\], \[furious\], \[inhale\]. Tags… lists them by group, a click inserts one at the cursor, Add inserts a free description such as \[tired, a bit amused\]. A tag applies until the next one.

\[pause 2s\] inserts silence, 0.1 to 10 seconds. It works with every model, the other tags only with S2 Pro. For other models they are removed from the text.

Save sound… saves the result as MP3 or WAV.

## Settings

Saved in the voice, separately for each model. Empty: the model's own value.

| Setting | What it can be | Default |
| --- | --- | --- |
| **Seed** | same seed, same settings: same result; empty: random | empty |
| **How** | carry on: each piece continues the one before; all at once: cut only by length; in pieces: also cut where the volume changes | carry on |
| **Temperature** | 0.1 to 3, higher: more varied | 0.8 |
| **Top-p** | 0.1 to 1, lower: safer | 0.8 |
| **Top-k** | 1 to 100 choices per token | 30 |
| **Repetition** | 1 to 2, penalty for repeated sounds, 1: off | 1.1 |
| **Window** | 1 to 64 tokens for Repetition, 16 is about 0.75 s | 16 |
| **Max length** | 500 to 6000 tokens per piece, 3000 is about 2 minutes | 3000 |
| **Fine detail** | sampled: varied; safest: flat | sampled |


Output, applied by slynxvoice, works with every model:

| Setting | What it can be | Default |
| --- | --- | --- |
| **Speed** | 0.5 to 2, the pitch stays | 1.0 |
| **Loudness** | -30 to -10 LUFS, 0: off | -16 |
| **Gap** | 0 to 2 seconds between pieces | auto |
| **Piece** | 100 to 1500 characters, cut at the end of a sentence | 600 |
| **Denoise** | off, light, strong; strong can sound thin | off |


Quiet pieces (\[whisper\]) are 8 LUFS below Loudness, loud ones (\[shouting\]) 4 above.

Reset empties the table. Fish defaults sets the values of Fish Audio: Temperature 0.7, Top-p 0.7, Top-k 30, Repetition off, Window 10.

## The llama.cpp patch

llama.cpp runs S2 Pro with fixed values: the settings from Temperature to Window & Fine detail have no effect. slynx includes two patches for that. In the folder of llama.cpp:

| Command |  |
| --- | --- |
| `git apply --check file` | test whether a patch fits |
| `git apply /usr/local/share/slynx/llama/common.patch` | settings from the request, for all models |
| `git apply /usr/local/share/slynx/llama/s2-pro.patch` | S2 Pro uses them |


Installed from a package they are in /usr/share/slynx/llama. Then build llama.cpp, select this llama-server under *AI, Voice*. Each patch names the llama.cpp version it was made for: git checkout that version before the patches. The tested one is under *AI → Check*, Tested versions.

## Licence

S2 Pro is for personal, non-commercial use, see the licence of Fish Audio.

## Files

| File |  |
| --- | --- |
| `~/.local/share/slynx/voices/name/` | the user's voices: clip.wav, voice.txt |
| `~/AIcoveSX/personas/name/voices/` | those of an AI persona |
| `~/.cache/slynx/slynxvoice/` | the last text, the last selection |
