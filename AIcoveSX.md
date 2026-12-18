<!-- made by tools/wiki-sync from data/doc/programs.md in the slynx repository: change it there -->

# AIcoveSX: AI on your own machine

Chat with your own AI models, on your own computer: nothing goes to a cloud. The models are set up
in slynxsys → AI, AIcoveSX starts and stops them; nothing starts by itself, except
the jobs you give a persona. Which ones it takes when a persona doesn't say:
slynxsys → AI → Defaults; what nobody uses stops after a while.

- **Personas** on the left, each with its own character, settings and chats, the chat on the
  right, the answer word by word as the model writes it. Mark words with the mouse (a double click:
  one word) and copy them with Ctrl+C or a right click → Copy: as you see them. The Copy icon under
  an answer gives all of it, with its Markdown.
- **Web/links, Pictures, Voice** under the field: yes or no for each message.
  Web/links on: a link in your message is opened and read first, and the persona searches and opens pages
  itself, as it needs them (localhost and your own network too); grey lines say where it went. Pictures
  on: the answer gets a picture (the persona describes it, AIcoveSX paints it; when the chosen image
  server can't be reached, one on this machine paints it, and a line under the answer says so, or
  that there's none). Voice on: the answer is read aloud, after its picture. Off: none of it. An
  answer you stop gets neither (its speaker button still reads it).
- **Voice**: answers read out loud, in the persona's voice. Through Fish Audio S2 Pro
  (slynxsys → AI → Voice downloads it; moods and sounds in brackets, such as
  [laughing] or [whisper]). S2 Pro is Fish Audio's, under their
  research licence: personal, non-commercial use only. Built with Fish Audio.
- **Everything of a persona is in its folder** (~/AIcoveSX/personas/<persona>): its prompt,
  memories, picture, knowledge, jobs, chats, **its LoRAs** (loras/) and **its voices** (voices/).
  **Every chat has a folder of its own** (chats/<when it began>): its words in chat.json (every
  message, its title and settings, its Story so far: every summary of the older messages, the
  newest in use), the pictures it made and the ones you sent along (pictures/), what was read aloud
  (audio/; what each sound was made from is in chat.json with its answer: the voice, the seed, its
  settings, and for each piece what went to the voice server and its reference, so a good take can
  be made again). Deleting a chat puts
  the whole folder into the trash; trashed, exported or copied, all of it goes along. Chats from
  before chat.json (a chat.txt) aren't opened any more. What a persona used from the shared ~/loras and
  ~/AIcoveSX/voices before is copied into its folder once; those places stay as they were.
- **Story so far**, each chat's own, folded at the top of the chat: when a chat grows long, its
  oldest messages are summed up and the persona gets the summary instead of them; right-click a
  message → Add to this chat's story puts its words in by hand. Open it to read it, edit or drop
  it; ◀ older · newer ▶ show the ones before (kept in the chat, not in use). What holds in every
  chat goes into the persona's memories instead (About me, World, Style and rules).
- **Pictures** (in a persona's window): its LoRA and trigger word, **Add LoRA…** (a .safetensors
  copied into its folder), **Remove** (into the trash), Pictures with: its own image server (a LoRA
  works with one picture model only), else as in Defaults. On another machine, its LoRA is copied
  there before the first picture, once.
- **Voice** (in a persona's window): the voice it speaks with, one of its own (a persona can have
  several). **Edit…** opens it in slynxvoice: its clip, words and settings, Rename…, Delete….
  **+ New**: In slynxvoice… (make one there; Save as… is for this persona already), From
  slynxvoice… or From another persona… (a voice's folder, its clip.wav and voice.txt, never the clip
  alone, copied in at once as Buddy_1, Buddy_2 …, its settings with it). Voice from (else as in
  Defaults), and Sound tags: [laughing] … in its answers are for the voice only, not shown in the
  chat (there only for a voice model that takes tags).
- **Voice cues** (a persona's window → Voice cues…): one short how-to for every persona whose voice is Fish Audio
  S2 Pro with Sound tags on: which cues in square brackets it may use ([laughing], [whisper],
  [calm, a bit slower] …) and how sparingly. Change it there for all of them at once; slynx's own
  wording comes back with one click. The Sound tags switch is there only when the persona's voice is
  S2 Pro.
  An answer that has its sound made gets ▶ under it, next to the speaker: it plays that sound again,
  never makes a new one. Right-click → Show its sound (millerSX, the file picked) or Copy its sound's
  path. A take that went wrong (S2 Pro rolls the dice): right-click the answer, Say it again: new
  dice, a new seed. The first take: the voice's own seed if it keeps one, else new dice; an edited
  answer keeps the seed its sound had, so only your change makes the difference. Each answer
  remembers its sound's seed in the chat (chat.json).
- **An answer's window** (✎ under it, or right-click → Voice text…), with four tabs:
  **Answer** (its words, to change and Save), **Thinking** (what it thought first, the same),
  **Voice** (what the voice gets, its cues and a mood in front if you give one; the seed of its last
  take with 🎲 for another throw, empty for new dice; Speak makes the new take, kept as the answer's;
  Save sound… copies it where you choose, your Music folder first; under it what went to the voice
  server for each piece), **Picture** (the description that went to the image model, the Picture
  window to change it and paint again, Save picture… into your Pictures folder; none yet: Paint one
  has the persona describe one for this answer and paints it). Your own messages' ✎ only edits them.
  While its voice is made, the persona's portrait has a green ring and the line under the title says
  which part; it's heard in one go once all of it is made, so there are no gaps. Stop all stops it too. The ring's colours come from the theme (ok, dim,
  theme-color2, theme-color3), else green, grey, orange and purple.
- **Knowledge**: a persona's own material (texts, PDF, EPUB) in its folder.
- **Writing**: longer texts and stories, chapter by chapter, with a memory of what happened in
  each; exported as Markdown, text, HTML, EPUB or Word.
- **Jobs**: tasks a persona does on its own (daily, weekly, hourly or once), with a note when one is
  done. Each run is a chat: talk on in it, and the task's rules (how short, what form) were for its
  first answer only.
- **Export… and Import…** under + New: a persona as one zip, to pass on. You tick what goes along
  (its picture, its memories, its LoRA as the file or only a link, knowledge, jobs, its voice); what's
  private or big starts unticked. An imported persona arrives with no rights (no files, no machines),
  its jobs paused, a LoRA by link only downloaded when you say so and checked against its checksum.
  Its voice goes only with a second tick (your own or a made-up voice, and you're responsible for
  it): its clip as a plain WAV (5 to 30 s, 5 MB at most) with the words said in it, which any voice
  server can clone from. On import it's checked again and lands in its voices, its LoRA in its loras.

All programs: [Programs](Programs)
