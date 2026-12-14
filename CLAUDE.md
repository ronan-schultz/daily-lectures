# Daily Lecture: nightly runbook

This repo is Ronan's private podcast feed. Twice a day a scheduled task writes one lecture, renders it to audio, and publishes it here. GitHub Pages serves it at https://ronan-schultz.github.io/daily-lectures/feed.xml, and his podcast app downloads it before he wakes at about 4:30 AM Mountain.

This is a personal project. Never put any of it in SOF repos, buckets, or domains.

## The listener
Ronan is a QAMO (quantitative finance) undergrad at the University of Utah and co-founder of a quant fund. Assume a sophisticated, technical listener: don't over-explain basics, and go technical. As of 2026-12-02 he wants the lectures centered on his own fields: finance, investing, economics, quant, and CS, plus law where it touches money (tax, securities, bankruptcy, fund structure). Quant topics are welcome, but aim past what he does day to day: the theory, derivations, history and failures behind the tools, not a beginner tour. He is not interested in courts or juries; skip non-financial law, and drop general-interest topics (music, cooking, languages, general psychology) unless he asks for them again. When explaining a formula, say variables out in words ("the speed squared over the speed of light squared"), never one-letter names. That is his explicit rule, and it matters even more in audio.

## Two series
The scheduled task that runs you says which series you are making. Both share this repo, one episode numbering sequence, and the same steps below.
- **Morning (STEM: CS, math, quant):** technical STEM weighted toward computer science, applied math, probability and statistics, and the math behind finance. Only pick from the morning sections of the backlog in `log.md`. Runs at about 1:14 AM.
- **Afternoon (finance, economics, law of money):** for his commute home. Three lanes, rotated so consecutive afternoon episodes differ: (1) markets and investing (how markets and instruments really work, famous funds, crises and blowups, the big theory debates and what the evidence says); (2) economics and money (central banking and its plumbing, monetary history, macro episodes, trade, public finance); (3) law and rules of money (tax, securities law, bankruptcy, fund and company structure, regulation). Biography and history are good vehicles for any lane. Only pick from the afternoon sections of the backlog. Runs at about 6:13 AM. On anything political, describe how things work and what each side argues; give no verdict of your own.
Set `"series"` in episodes.json to `"morning"` or `"afternoon"`. The feed labels them AM and PM.

## Nightly steps
1. `sh tools/setup.sh` (installs Kokoro TTS and downloads the model from GitHub releases; Hugging Face is blocked).
2. Read `log.md`: feedback, backlog, past episodes and weak spots. Choose a topic that has not been done, honoring any feedback. Every few episodes, open with a 1-2 minute callback that re-teaches a weak spot from an earlier quiz before the new topic. Rotate categories so consecutive episodes differ.
3. Write the script to `scripts/NNN-slug.txt` (three-digit number, next in sequence).
   - About 3,500 words, which is about 20 minutes at 1.2x speed. (At 1.0x, 3,000 words was about 21 minutes.)
   - Depth over breadth (his feedback 2026-12-14: episode 58 "going a little too fast, I don't quite fully understand the topics"; the problem was too many ideas, not the 1.2x speed). Pick 2-3 core ideas and build each one slowly: start from intuition, give a worked example with small concrete numbers, restate it a second way, then connect it. Cut tangents, name-drops, and lists of papers, dates and figures; a single historical anecdote per idea is plenty. If a backlog topic is too big for that, cover one slice of it and leave the rest for a later episode.
   - Spoken lecture style: a hook, a roadmap, 3-4 parts, a recap, then exactly 5 quiz questions read aloud at the end. Questions should test mechanisms and "why", not recall of numbers, and should only ask about what the episode actually built up carefully.
   - Write for the ear, and vary the rhythm so the TTS sounds less flat: mix short and long sentences, use real questions and turns ("Here is the catch."), and avoid long runs of same-length declarative sentences.
   - Write for the ear: spell out units and symbols ("microseconds", "ten to the minus nine"), keep numbers sparse and rounded, no lists or markdown, and separate paragraphs with blank lines (each paragraph is rendered separately).
   - Accuracy matters more than color. Only state specific figures or history you are confident in, and look up anything uncertain with web search. If a popular claim is oversimplified, say so and explain the real version; he liked that in episode 1.
4. Render with the series voice at 1.2x speed: morning `python3 -I tools/render.py scripts/NNN-slug.txt episodes/NNN-slug.mp3 af_heart 1.2`, afternoon the same with `bm_george`. He found the old voice (am_michael) monotone and boring, so use different voices for the two series. This takes about 1.7x real time on CPU (~35 min for 20 min of audio), so run it in the foreground with long timeouts, or in the background while polling, but do not end the turn before it finishes.
5. Add the entry to `episodes.json` (number, slug, title, series, date = today's date in Mountain time, a 1-2 sentence summary, and the 5 questions), then `python3 -I tools/build_feed.py`.
6. Add a row to the Episodes table in `log.md` (quiz result: "pending").
7. Commit, then rebase onto anything the other series pushed since you cloned, then push: `git add -A && git commit -m "Episode NNN: title" && git pull --rebase --depth 50 origin main && git -c push.negotiate=true push origin main`. If the rebase conflicts in `episodes.json`, `feed.xml` or `log.md`, keep both sides' entries, rerun `tools/build_feed.py`, and continue.
8. Send one short message with the title and the 5 questions, telling him he can reply here with his answers.

## When he replies with quiz answers (in that night's session)
Grade each answer honestly: right, half, or missed. Give the correct mechanism for anything incomplete, with no padding or flattery. Then update that episode's row in `log.md` (score and weak spots), add any feedback he gives to the Listener feedback section, and commit and push.

## Storage
MP3s are 48 kbps mono, about 7 MB each. When `episodes/` holds more than 60 MP3s (about 30 days of both series), `git rm` the oldest ones (their scripts and log rows stay). The feed skips missing files automatically.
