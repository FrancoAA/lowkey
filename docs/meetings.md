# Meetings

The Meetings section records a call or a talk and shows it as text next to your notes, like
the AI note-takers that join no call (Granola and others). Here everything runs on the
computer: no account, no cloud, and the audio is not kept (with Who is speaking on, the
computer's sound is kept in a temporary file until the voices are told apart after Stop; see
[voices.md](voices.md)).

This is phase 1: recording, live transcript, notes, saving and export, on Linux. Phase 2 adds
notes written by a language model (a local server such as Ollama or LM Studio by default; a
cloud API only when you choose it, with a clear warning). Phase 3 adds the computer's sound on
macOS and Windows, a prompt when a call starts, and questions over past meetings.

## The meeting key and the capsule

- Settings → Meetings → **Meeting key**: Super+Ctrl+M on Linux, Ctrl+Alt+M on macOS and Windows
  (`meeting_hotkey` in config.toml). It runs `lowkey --meeting toggle`: a tap starts a
  meeting, the next tap stops and saves it. A tap while it starts is remembered (it stops
  right after the start). On Hyprland a closed app starts in the background for it; on X11,
  macOS and Windows the key lives in the running app.
- Hyprland: one bind (no release bind), described "Meeting recording (Lowkey, added by
  the app)". The dictation key and the meeting key never share a combination: each counts the
  other's bind as someone else's, and the app refuses the dictation key as the meeting key.
  X11, macOS, Windows: the global-shortcut plugin, as for dictation.
- The **capsule** is the dictation overlay's window (same Hyprland rule: floating, pinned,
  never focused) at 184×40 (`hyprland::OVERLAY_CAPSULE`). The app makes the window this size
  when a meeting records (`set_overlay_capsule`), keeps it while "saved" shows, and gives the
  strip its own size back when the meeting's strip goes; it never changes `overlay_collapsed`.
  A call offered and a meeting that did not start need words: they show in the strip.
- The window is transparent: the capsule is 30 px high and only as wide as what it shows,
  with its own shadow; on hover it grows by the width of its buttons. A press on the
  transparent edge drags it too (else Hyprland would focus the window for nothing).
- At rest the capsule shows a red dot, Lowkey's mark and the time. The mark's five bars move
  with the meeting's levels and take the colour of who talks (`LiveMark`: the louder source
  for 0.2 s; green for Me, blue for Them; grey after 1.2 s of quiet). Speaker 2, 3… are told
  apart only after Stop, so the live colours are Me and Them. Muted, a red crossed microphone
  shows and only the computer's sound moves the bars. On hover: Record screen (when this build
  records the screen), Mute and Stop, right after the time. A click elsewhere opens the meeting in
  the window; a drag moves it (the place is kept, as for the strip). A call that ended shows
  "Call ended" in place of the time for 20 s. At Stop it says "Saving", then a check and
  **Open the notes**. A dictation during a meeting shows in the capsule as the pill does (the
  dot and the time) and gives it back when it is done. A meeting started in the window shows
  the capsule too (with no keys at all, the app adds the window rule itself). The time is not
  in the screen-reader region, so it is not read out every second.
- If the meeting key cannot be added (e.g. `config.toml` gives it the dictation key's
  combination), Settings → Meetings shows it "not active" with the reason; moving the dictation key
  adds it again.
- A meeting started with the key gets the title "Meeting"; the list shows its date.

## The Meetings section

- The list is grouped by day (Today, Yesterday, then dates), newest first, with the time, the
  length, the first words, and marks for "Recording" and "Interrupted". With no
  meetings, it says how to start, and names the meeting key.
- A window 1100 px or wider shows the list and the open meeting side by side: the list is a
  340 px column on the left (the meeting key at its foot), the meeting on the right ("Choose a
  meeting" when none is open; Esc closes it and puts the focus back on its row). The list's
  width can be changed from 260 to 560 px (the meeting keeps at least 560 px): drag its line, or
  focus it with Tab and use the arrow keys; a double click puts 340 px back. The width is kept on
  this computer.
- One meeting is a page that reads like a note: **Meetings** (back, or Esc), the **Copy** menu
  (the summary, your notes, the transcript; Export as Markdown; Save to the notes folder; Open
  in Obsidian) and the **⋯** menu (Write the summary again… with an optional instruction;
  Delete) at the top; then the title (click to change it), chips for the date, the length and
  the people (the names given in the transcript; "Recording", "Interrupted" and "Telling the
  voices apart…" show there too), and three tabs (the tabs pattern: the arrow keys move between
  them): **Transcript**, **My notes** and **Summary** (the AI notes; the file, the export and
  the AI agents still say "AI notes"). It opens on the summary, or on the transcript while it
  records. **My notes** is a plain text box saved as you type (`meeting_update` with `notes`);
  the summary is written with it (see AI notes). The foot says which model wrote the summary
  or, while one is written, what it does, with **Cancel** next to it. Its **Ask about this
  meeting** button (Ctrl+J) opens the questions on the right (300–380 px). A wide meeting (1100 px or more inside it, as
  on a full-HD screen) opens them by itself. Open or closed is kept on this computer for every
  meeting, one choice for a wide meeting and one for a narrow one: closed on a wide meeting,
  they stay closed there. Each pane scrolls on its own; under 720 px one above the other. While it
  records, a panel shows the clock, the two-colour wave (the same colours as the transcript's Me
  and Them) and Record screen; Stop is at the top. The summary and the questions start when it
  stops. (The page follows Yogurt's, MIT.)
- The panels can be resized: drag the line between the notes and the chat (with a screen video,
  also the line between the video and the chat), or focus it with Tab and use the arrow keys
  (Shift: bigger steps; Home and End: smallest and largest). A double click puts the normal size
  back. The sizes are kept on this computer, and always leave the other panel at least 320 px
  (`frontend/src/splitter.ts`). In one column there is nothing to resize.
- A point of the notes (a bullet's own text, without its sub-bullets) is a button: a click or
  Enter shows under it up to three transcript paragraphs it most likely comes from, with the
  speaker, the time and the shared words marked; **Show in transcript** switches to the
  transcript at that paragraph (marked for a moment, with the focus), and the Notes tab comes
  back where it was. No model and no network (`frontend/src/crossref.ts`): each word counts by
  how rare it is in the meeting (IDF), compared without case or accents by its first 5 letters;
  the topic's heading and the point above a sub-point help with less weight; a time such as
  (04:19) picks its paragraph first. Nothing found: "No part of the transcript matches this
  point", a cue to check it.
- With a screen video (**Record screen** during the meeting): the player on the left, with the
  chat under it, and the notes and the transcript on the right; under 900 pixels, one column
  with the video on top (it stays in view while the rest scrolls). It can be collapsed (the
  choice is kept); its codec and size next to it, and a button for each video when the screen
  was recorded more than once. A click on a paragraph moves the video to its moment (playing
  or not, as it was; a double click fixes the text); each transcript time plays the video from
  there; the places under a point of the notes get **Play**, and **Show in transcript** shows
  the video at that moment too. While it plays, or when it is moved, the paragraph said at that
  moment is marked and kept in view in the Transcript tab (not while you scroll it yourself).
  See [screen.md](screen.md).
- There is no notes field: the AI notes take its place. Notes typed in older versions stay in
  the file, in the export and in what the model reads.

## Two sources

| Source | Label | How |
|---|---|---|
| Microphone | **Me** | cpal, the same as dictation (`mic::new_tap`: no samples kept, no 10-minute limit) |
| Computer's sound | **Them** | Linux: the monitor of the default output (`@DEFAULT_MONITOR@`) through `libpulse-simple.so.0`, loaded at run time. PipeWire serves it through pipewire-pulse. 16 kHz mono float, 100 ms blocks |

Without the library (or without a sound server), the meeting records the microphone only and
says so. macOS (ScreenCaptureKit) and Windows (WASAPI loopback) are not built yet.

## From audio to lines

`meeting.rs`, `Chunker`, one per source:

- Frames of 100 ms. A frame with an RMS level under 0.003 is **silence** (nothing plays gives 0).
- Silence in front of speech is dropped (0.3 s stays), so a short word after a long quiet
  time is kept. Audio with no frame above the silence level is never transcribed.
- "Loud" is the level that 80% of the non-silent frames stay under. A piece ends at a
  **pause** (6 frames under 20% of "loud") once it has **4 s**; long speech is cut at **20 s**,
  at the quietest frame of the last quarter.
- Each block carries its time by the clock: when a source stops sending for over a second, its
  next audio starts at the right time.

One thread sends the pieces, in order, to the model chosen in Settings → Speech (Parakeet or
Whisper; the VAD drops pieces with no speech). `Engines` runs one transcription at a time, so
the meeting, dictation and files share the model safely. Lines are kept in time order; sound
labels such as `[Music]` are dropped.

**Echo.** Without headphones, the microphone also hears the others, at the same time. A "Me"
line of 3 or more words is removed when it lies inside the time of the "Them" lines (1.5 s of
slack) and 80% of its words are in them, in the same order. Words that you repeat after the
others spoke stay. Chinese and Japanese count each character as a word.

## Saving

- A meeting is saved when it starts, after each piece, and when your notes change (0.6 s after
  you stop typing), with its length so far. One write at a time; each file is synced before it
  replaces the old one. A crash keeps what was transcribed; the list then says "interrupted".
  When a save of your notes fails, the page keeps them and tries again at the next change.
- Files: `~/.local/share/lowkey/meetings/m-<unix ms>.json` (the folder is 0700). The id
  is `m-` plus digits only, so a command never names a path outside the folder.
- Quitting the app during a recording keeps what is transcribed and does not wait for the rest.
- The screen videos: `m-<unix ms>-<n>.webm` (or `.mp4`; n = 1, 2… for each Record screen) next
  to the JSON, mode 0600; the meeting's `videos` list has, for each, its name, its offset from
  the meeting's start, its length, its size in pixels, its codec and its bytes. Deleting the
  meeting deletes them.
- **Export .md** and **Copy**: the title, the date in your time zone, the length, your notes,
  then the transcript in paragraphs (`**Me** (00:12): …`).

## Measured

The e2e test (`scripts/e2e_desktop.py`, nested Hyprland, fake sources: `hello.ogg` as the mic,
`tests/fixtures/jfk.ogg` (JFK's inaugural address, public domain) as the computer's sound,
Whisper large-v3-turbo-q5_0 on the Radeon 780M): text from both sources 13 s after the start;
Stop saved in under a second (the model kept up, so nothing waited). Screenshots:
`docs/screenshots/21-desktop-meeting-live.png`, `22-desktop-meeting-saved.png`.

The real monitor read is checked by an ignored unit test (it reads 1 s, plays nothing, keeps
nothing): `cd desktop/src-tauri && cargo test --lib system_audio -- --ignored`.

## AI notes

`llm.rs`. A language model reads the meeting as Markdown (title, date, your notes, the
transcript; never older AI notes) and organizes it by topic, in the meeting's order: a `##`
section for each topic, a bullet for each decision, fact, figure or task (a task starts with
the person in bold), one level of sub-bullets for the reasons, the dropped options and the next
dates; no summary, no introduction. A line by **Me** that says "I" will do something is a task
for **Me**. Each bullet ends with the time of its transcript line, e.g. (12:40); when the meeting
comes back to a topic, its new bullets go in that topic's section. Then the app sorts by these
times (`llm::in_meeting_order`): the bullets of each section in time order (sub-bullets stay
with their bullet), and the sections by their first bullet. The 4B model alone put a point from
minute 7 under a topic of minute 29, and a topic of minute 4 after topics of minute 13
(bench/summary/results.md, "Time order"). A bullet without a time stays after the bullet before
it; notes without times stay as written. The notes are written at temperature 0: at 0.2 the 4B model gave the recorder's
call to someone else in half of the runs (bench/summary/results.md, "Notes by topic"). **Write notes** shows when a meeting has no notes (not written, or the writing
failed), **Write notes again** when the transcript was fixed after them, and **Regenerate**
otherwise (it asks first). The notes are saved only when the model is done: an error, a cancel
or an empty answer keeps the notes there.

Settings → Meetings → Notes → **Instructions for the notes** (`ai_prompt` in config.toml; ""
= the built-in `llm::NOTES_PROMPT`). The box shows the app's text until it is changed; saving
the app's text again stores "" (so later improvements reach it), and **Restore the original**
(it asks first) goes back to it. `{language}` becomes the meeting's language; without it, "Write
in <language>." is added at the end (the measurement above). The Vocabulary's names are always
added. Notes without times in brackets are not sorted (see above). The language is named in the instructions (Settings → Speech,
else found in the transcript with whatlang): with "the language of the meeting" two of three
models wrote English notes for a Spanish meeting (bench/summary/results.md).

- **Built in**: Qwen3.5 4B Q4_K_M (Apache-2.0, 2.74 GB, SHA-256 pinned, HF revision e87f176) and
  llama.cpp's `llama-server` from the pinned release b12047 (Vulkan on Linux and Windows, Metal
  on macOS; SHA-256 as GitHub publishes it). Both download on the first **Write notes** with
  progress in the meeting, into `~/.local/share/lowkey/models/llm`. The server runs in its
  own process on 127.0.0.1 with a random 192-bit API key from the system's random generator,
  given through its environment (`LLAMA_API_KEY`; the command line is readable by other users,
  the environment is not), so no web page and no other user can use it. 64K context (about four
  hours of meeting), all layers on the GPU when the app found one. The KV cache is 8-bit
  (`-ctk q8_0 -ctv q8_0`): 1.1 GB at 64K instead of 2 GB, about 4.4 GB in all with the 4B model.
  The cost: in a 55-minute meeting the notes had fewer points (24 and 36 bullets, not 51) and
  missed one topic; in shorter meetings they were as good (bench/summary/results.md,
  "Quantized KV cache"). It stops 2 minutes after the
  last use (never during a job), on Cancel, and when the app quits; a pid file lets the next
  start stop one that a crash or a kill left behind (only if that pid is our llama-server).
- **The built-in model** (Settings → Meetings → Notes → Notes model, `ai_builtin_model`; its status, "Ready · Qwen3.5 4B
  on GPU" or "downloads on first use", is next to the heading): Qwen3.5 4B
  (`qwen3.5-4b`, 2.7 GB, recommended), Qwen3.5 2B (`qwen3.5-2b`, 1.3 GB) or Gemma 4 E4B
  (`gemma-4-e4b`, 5.0 GB), each pinned to a Hugging Face commit and its SHA-256, with the
  note of its test in the menu. A model downloads the first time it writes notes; the runner
  restarts with the new model when the choice changes.
- **Own server**: any OpenAI-compatible API (`ai_provider = "custom"`, `ai_url`, `ai_model`; its
  key in `api_keys.custom`). Ollama: `http://localhost:11434/v1`, LM Studio:
  `http://localhost:1234/v1`. Settings warns when the address is not on this computer. The key
  stays in config.toml (written 0600 from its first byte) and never goes to the page.
- **A provider in the cloud**: OpenAI, Anthropic, OpenRouter, Vercel AI Gateway, Groq, Gemini or
  Mistral (`ai_provider`; its key in `api_keys`). The transcript goes there; Settings says so.
  Up to 32,000 tokens per answer (a reasoning model's thinking counts too). See [providers.md](providers.md).
- The text streams into the meeting while it is written. **Cancel** works at every step: the
  download (the partial file stays and resumes), the start, the model's reading, the writing.
  One job at a time; deleting the meeting cancels its job. Notes cut at the length limit say so.
- **Long meetings** (bench/summary/results.md, "Loops in long meetings"). The built-in model and
  your own server get the transcript in even parts of at most 20,000 characters
  (`LOCAL_PART_CHARS`, about 25 minutes), each with the title and your notes, and a short reminder
  of the instructions after the transcript (`llm::reminder`): with an hour of transcript after
  them, the 4B model forgot the instructions, retold the meeting line by line or wrote one bullet
  up to the token limit. The parts' notes are joined by code (`join_parts`: sections with the same
  title become one). Your own instructions, or an instruction for one rewrite, get a merge pass by
  the model, since they can ask for something of the whole meeting; a merge that loops or is cut
  is not used. A cloud model gets parts of 150,000 characters, the merge pass and no reminder.
- **A loop is stopped** (`llm::looping`, for every engine, also in the chats): five lines one after
  the other that were all written before (their times do not count), or the same words again and
  again in one line. The text is cut where the repeats began. With a local model, a part that
  looped or ran into the length limit is written again in two halves, and those in halves again
  (until about 5,000 characters); notes that still lost something say so at the end. Then
  `without_repeats` drops a bullet said twice in its section.
- The model reads the title, the length, your notes and the transcript, but not the date (the
  app does not always know your time zone, and a wrong date would end up in the notes).
- **Automatic**: when a meeting stops (`ai_auto`, on by default). The first time, the built-in
  model downloads first (2.7 GB, progress in the meeting; Cancel stops it).
- The notes are saved in the meeting file (`ai_notes`, `ai_model`, `ai_at`); Copy and Export put
  them first, as "AI notes (model, a draft)", their headings one level down.
- The e2e test (cached model): notes written 7–9 s after Stop for a 16-s test meeting, streamed,
  saved; screenshot `docs/screenshots/25-desktop-meeting-ai-notes.png`.

## Ask about this meeting

`llm::chat`, the `meeting_chat` command. The chat on the right of a saved meeting sends a
question to the same engine as the AI notes (built in, your own server, or a provider). The model reads:

1. instructions (only what the meeting says; say so when the answer is not in it; the
   transcript wins over the AI notes; answer in the language of the question; give times like
   (04:19)), then the meeting as Markdown with its AI notes, in one first message, so the next
   question reuses what llama.cpp read already (its prompt cache);
2. the earlier questions and answers of this meeting, the newest that fit in 16,000
   characters (an answer whose question does not fit is left out);
3. the question (up to 4,000 characters).

- The answer streams in (`ai-chat` events). When it is complete, the question and the answer
  are saved in the meeting file (`chat`: role, text, time); an answer that fails or is stopped
  saves nothing, and the question goes back in the box. **Clear** (a dialog asks first) deletes
  them. Search and Copy/Export leave the chat out.
- One AI job at a time: no question while notes are written (the box says so), and no notes
  while an answer is written. The send button stops an answer. Deleting the meeting stops it.
- No questions while the meeting records: the box says to ask when it stops.
- Suggestions over the box: a follow-up email, a TL;DR, your tasks (each asks for the
  meeting's language). <kbd>Ctrl</kbd>+<kbd>K</kbd> puts the focus in the box.
- The e2e test asks "what did they say about the country" (Ctrl+K, typed, Enter) and checks
  the streamed answer and the saved chat; screenshot `docs/screenshots/34-desktop-meeting-chat.png`.

## Limits now

- **Stop waits for the pieces that are not transcribed yet.** A model slower than the speech
  (Whisper turbo on a CPU: two sources need 2× real time) falls behind; the meeting then shows
  a notice, and Stop can take long. Parakeet (36× real time on the CPU) and Small keep up.
- The list reads every meeting file, and each live update carries the whole meeting. Fine for
  tens of meetings and calls of a few hours; a summary index comes when it is needed.
- If the sound server hangs in a read, stopping does not wait for it more than 1 s; that
  thread ends when the read returns.

Review 14 (`docs/reviews/14-30b299c.md`) lists what was checked and fixed.
