# Meeting summaries with a small local model — measured

Question: can open-whisper install a model that writes the meeting notes (summary, decisions,
tasks) on the computer, and which one?

Setup: the development machine (Ryzen 7 H 255, Radeon 780M, 30 GB RAM), llama.cpp built with
Vulkan (`bench/.work/llama.cpp`), `llama-server` and its OpenAI-compatible API, Q4_K_M files.
The meeting (`meeting-es.md`) is an 8-minute Spanish planning meeting as open-whisper exports it
(notes, then the Me/Them transcript, 2,770 tokens) with known facts (`expected.json`): 4
decisions, 5 tasks with owner and date, 2 open questions, numbers, and traps ("Them" is three
people; one idea was dropped). `run.py` gives every model the same instructions.

## Candidates (all Apache-2.0)

| Model | File | Hugging Face |
|---|---|---|
| Qwen3.5 2B | 1.3 GB | unsloth/Qwen3.5-2B-GGUF |
| **Qwen3.5 4B** | **2.7 GB** | unsloth/Qwen3.5-4B-GGUF (base: Qwen/Qwen3.5-4B, 262K context) |
| Gemma 4 E4B | 5.0 GB | unsloth/gemma-4-E4B-it-GGUF (base: google/gemma-4-E4B-it) |

## Speed

| Model | Device | Load | Prompt | Writing | 8-min meeting | 1-hour meeting (estimate) |
|---|---|---|---|---|---|---|
| Qwen3.5 2B | GPU (Vulkan) | 1.5 s | 1,232 tok/s | 48 tok/s | 15 s | ~30 s |
| Qwen3.5 4B | GPU (Vulkan) | 2.4 s | 485 tok/s (440 at 16K) | 23 tok/s | 22–27 s | ~75 s |
| Qwen3.5 4B | CPU only | 2.1 s | 327 tok/s | 11.5 tok/s | 61 s | ~2.5 min |
| Gemma 4 E4B | GPU (Vulkan) | 3.9 s | 502 tok/s (445 at 16K) | 22 tok/s | 20–30 s | ~75 s |

1 hour ≈ 20,000 tokens of transcript; `llama-bench` pp16384 gives the long-prompt speed.
Memory: the file size plus a small cache (Qwen3.5 uses mostly linear attention): about 3 GB
for Qwen3.5 4B, 5.5 GB for Gemma 4 E4B, and only while it writes.

## Quality (counted by hand against expected.json)

Run 1 told the model "write in the language of the meeting" in English instructions: Qwen3.5 2B
and Gemma 4 E4B answered in **English**. Run 2 names the language ("Write in Spanish"; the app
knows it from Whisper or from its settings) and asks for a label per number. Run 2:

| Model | Decisions (4) | Tasks (5), right owner | Wrong or invented | Open questions (2) | Numbers |
|---|---|---|---|---|---|
| Qwen3.5 2B | 4 | 3 (Acme call missing) | 4 tasks with a wrong or invented owner (e.g. the security review given to Martín) | 1, plus 2 invented | partly labelled |
| **Qwen3.5 4B** (GPU) | 4 (+ "Team price not decided") | **5** | 1 (the revenue table given to Sofía, not Lucía); "security ticket" in the summary (it was payments) | 2 (pricing in the summary and decisions) | labelled, right |
| Qwen3.5 4B (CPU) | 4 | **5** | 1 (the table given to Me); two odd numbers | 2 | labelled, two wrong labels |
| Gemma 4 E4B | 4 (tasks also listed as decisions) | 4 (the Acme call given to Lucía, in both runs) | 1 | **2** | labelled, right |

The full answers are in `run1/` and `run2/`.

## Result

- **Qwen3.5 4B is the pick**: every task with the right owner (the main thing in meeting
  notes), Spanish without being forced in run 1, a 2.7 GB download, ~25 s for 8 minutes and
  ~75 s for an hour on this GPU, and it still works on a CPU (~1 min for 8 minutes).
- Gemma 4 E4B is as fast and better at open questions and numbers, but it gave the recorder's
  own task to someone else twice, and it is a 5 GB download.
- Qwen3.5 2B is fast but invents owners: not good enough for notes that people act on.
- Small models still make small mistakes (one wrong owner in an extra task). The app must show
  the notes as a draft next to the transcript, and it must never hide the transcript.

## Notes by topic (run3, 2026-11-03)

The app's notes changed from fixed sections (Summary, Decisions, Action items, Open questions,
Numbers) to the meeting's own topics: a `##` section for each topic, a bullet for each
decision, fact, figure or task (the person in bold), one level of sub-bullets. The prompt is
`run3/prompt.txt` (the app's `llm::system_prompt`). Qwen3.5 4B on the GPU, the same meeting,
~30 s for each run. The check: who calls Acme (the recorder: "**Me** (03:50): Yo hablo con Acme").

| Prompt | Temperature | Runs | Acme call for **Me** |
|---|---|---|---|
| Fixed sections (run2's prompt) | 0.2 | 2 (`run3/old-prompt-*.md`) | 2 of 2 |
| By topic, no owner example | 0.2 | 4 (2 in `run3/qwen3.5-4b-*.md`) | 2 of 4 (once given to Sofía only, once to both) |
| By topic, owner rule as its own paragraph | 0.2 | 3 | 2 of 3 |
| **By topic** (`run3/prompt.txt`) | **0** | 1 (`run3/qwen3.5-4b-temp0.md`) | **yes**, and every other owner right |

- Inside a topic, the task sits among the talk about it, and at 0.2 the model sometimes gives
  the recorder's task to the person Me talks to. A separate "Action items" list did not have
  this problem. At temperature 0 the answer is the same each time, and it is right here.
- The app writes the notes at temperature 0; the chat answers at 0.2.
- One meeting only: check the owners in your notes, as before.

## Time order (run4, 2026-11-11)

The problem: in long meetings a point said in the middle came at the end of the notes, under
another topic. In a 55-minute meeting the 4B model put a point from 07:26 in a section about
29:12, and the talk of 42:00 in a section of 12:00. Without a time on a bullet, nothing could
put it back in its place.

The fix has two parts. The prompt (`run4/prompt.txt`, the app's `llm::system_prompt`) asks for
the time of the transcript line at the end of each bullet, e.g. (12:40), and puts the bullets of
a topic that comes back in that topic's section. Then the app sorts by these times
(`llm::in_meeting_order`): the bullets of each section, and the sections by their first bullet.
The model alone does not keep the order, also when the prompt asks for it (07:30 after 09:53,
13:23 after 15:13); the sort is what makes it right.

Qwen3.5 4B on the GPU, temperature 0, one run for each prompt and meeting. The bench meeting
(`meeting-es.md`) and five recorded meetings (16 to 55 minutes; not in the repository, they are
private):

| Where the time goes | Bench: owners right | Bold names | Recorded meetings |
|---|---|---|---|
| End of the bullet, its rule before the task rule (`run4/time-rule-before-tasks.md`) | no: the Acme call to Sofía | no | good topics |
| Start of the bullet: "- (12:40) …" (`run4/time-first.md`) | yes | yes | of 5: one copied the transcript line by line ("X dijo que …"), one repeated bullets in two sections |
| Start, and a rule that only a task has a bold name | yes | yes | the 55-minute meeting copied every line until the token limit (2 tries of 2) |
| **End of the bullet, its rule after the task rule** (`run4/time-at-end.md`) | **yes**, all five tasks | no | **good topics in all**; a chat with no decisions is weak but does not loop |

- In the bullets checked by hand, each time was the time of the right line, or a few seconds from it.
- The cost: the names of the task owners are no longer in bold (the owners are right). Some
  points come twice in other words (Salesforce, Postgres in the bench).
- The notes are about a third longer with the times: `max_tokens` is 3000 now (2000 before).
- A small model is not stable here: one sentence more in the prompt changed a good answer into a
  copy of the transcript. Test a change on a long meeting before it goes in.

## Quantized KV cache (run4, 2026-11-11)

`-ctk/-ctv` on the built-in server (llama.cpp b12047, Vulkan, flash attention on), 64k context,
the `run4/prompt.txt` prompt, the same six meetings as "Time order". The KV cache at 64k: f16
2,048 MB, q8_0 1,088 MB, q4_0 576 MB; the speed did not change (~490 tokens/s read).

| KV cache | Bench owners | 55-minute meeting (2 runs) | Other meetings |
|---|---|---|---|
| **f16** (the app) | all right | 51 bullets, 11 topics, the same both times | — |
| q8_0 | all right | 36 and 24 bullets; the scheduling topic (20-25 min) missing both times | as f16 |
| q4_0 | the Acme call to Sofía | 28 bullets, 7 topics | a casual chat looped (the same 10 bullets) until the token limit |

- f16 at temperature 0 changes a few words from run to run, no more: these are not that noise.
- Both quantized caches lose content where the input is longest (~15k tokens). The app uses
  q8_0 all the same, for the memory (about 4.4 GB in all, not 5.4 GB): a choice, not a free gain.
  q4_0 is out: a wrong owner and a loop.

## Loops in long meetings (2026-12-02)

The problem: 4 of 35 recorded meetings (49 to 71 minutes) had notes with the same bullet up to 40
times ("… (40:05)", "… (40:06)"), up to the token limit. Run again, the same meeting gave another
failure with the same cause: one section with 120 to 130 bullets, a copy of the transcript line by
line, and nothing about the last 25 minutes. Qwen3.5 4B, GPU, temperature 0, KV cache q8_0. The
meetings are private and not in the repository; the numbers are counted by a script. "Gaps": the
5-minute ranges with speech and no bullet.

| What | Result |
|---|---|
| The app until now | of two of the four, both ran into the limit: 111 repeated bullets of 123; a line by line copy of 129 bullets |
| A sampler penalty (DRY 0.8, allowed length 8) | no exact repeats, but these two copied the transcript line by line up to the limit: it hides the loop, it does not fix the notes |
| Parts of 15,000 characters, the same prompt | one part of three still looped up to the limit (119 repeats) |
| **A reminder after the transcript** (`llm::reminder`) | no loop in seven meetings, 464-1,692 tokens; but with over an hour of meeting the model stopped early (gaps up to the last 25 minutes) |
| A longer reminder with counts ("4 to 10 sections, 2 to 7 bullets") | as good against loops, but on the bench meeting the Acme call lost its owner (**Me**) |
| **The reminder, and parts of 20,000 characters** | no loop, and the end of the meeting is there |

Joining the parts (three meetings):

- A merge pass by the model: the same sections and bullets came back (41 of 41, 52 of 52), for 70 s.
- The earlier titles given to the next part: all the points went in 2 sections in one meeting.
- **By code** (sections with the same title become one): the titles of the parts were all different
  in the three meetings. The app does this.

The app's code (`real_meetings_do_not_loop` in llm.rs) on the four meetings and four more of 44 to
77 minutes: 108 to 150 s each, 41 to 72 bullets in 6 to 14 sections, no repeats in a section, none
cut, the last bullet in the last minutes of the talk. Gaps: one meeting, 10 to 20 min; before, four
of the eight had some (one of them had no times at all). One part went wrong and was written again
in halves. The bench meeting keeps its five owners; the model copied the prompt's example time
(31:05) once, so the app drops it when the transcript does not have it.

The others, on the worst of the four meetings: Gemma 4 E4B good (77 bullets, 11 sections, no loop).
Qwen3.5 2B looped also in the smallest parts; the notes end with a line that says so. On the
71-minute meeting the 2B model did not loop, but it wrote no times, so its points are not sorted.

## Cloud models (OpenRouter, 2026-11-11)

`cloud.py`: the app's instructions (notes by topic, a time on each point), no temperature (the
provider's own), up to 32,000 tokens. 15 checks from expected.json, counted by the script: 4
decisions, 5 tasks with the right owner in bold, the 2 open questions, 41 customers and the
3.2% churn, no task for "Them", the Acme call for **Me**. Three runs of the six best; one run
of the others. Seconds and dollars for one meeting.

| Model | Thinks | Score (runs) | Seconds | Cost | Note |
|---|---|---|---|---|---|
| **moonshotai/kimi-k2-0905** | no | **15, 15, 15** | 18–19 | $0.004 | **the default for OpenRouter**; reasons and dropped options as sub-bullets |
| anthropic/claude-sonnet-5.5 | yes | 15, 15, 15 | 17–19 | $0.035 | as good; some sub-bullets without a time |
| google/gemini-3.8-flash | yes | 15, 15, 15 | 33–70 | $0.02–0.035 | slow |
| anthropic/claude-haiku-5.5 | yes | 13, 15, 13 | 14–22 | $0.002 | writes **Yo** for **Me** (2 of 3 runs): the Acme call has no owner |
| mistralai/mistral-medium-3.1 | no | 14, 11, 14 | 3–5 | $0.001–0.002 | the fastest; drops facts (the figures, January) |
| google/gemini-3.1-flash-lite | no | 13, 12, 12 | 3–4 | $0.0015 | drops the figures |
| openai/gpt-5-mini | yes | 12 (1 run) | 46 | $0.011 | copies transcript lines ("Por mí bien"), numbers as words |
| openai/gpt-4.1-mini | no | 9 (1 run) | 5 | $0.002 | no owner in bold |
| qwen/qwen3.8-flash | yes | 12 (1 run) | 486 | $0.016 | thought to the 32,000-token limit |
| deepseek/deepseek-v4.1-flash-1017 | yes | (the app's live test) | 53–147 | $0.009–0.016 | at temperature 0 it thought in a loop and wrote nothing |
