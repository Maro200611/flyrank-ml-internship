# FL-06 - Design Your Personal Agent

**Agent name:** Study coach
**One job:** turn this week's lecture PDFs into exam-ready notes and quiz me on them, using only the PDFs I gave it.

## 1. The job to be done

Every course hands me a lecture PDF or a slide deck, and the exam asks about the material in those files. My current loop is: skim the PDF, type notes, forget half of them, reread the PDF the night before. The agent replaces the typing and the rereading, not the thinking.

What it must do, in order:
1. Take one lecture file and produce notes in the format I already use (topic, definition, formula with the page it came from, one worked example, "likely exam question").
2. Answer my questions using only that file, and say "not in the source" when the answer is not there.
3. Quiz me: ten questions from the file, marked, with the page for each answer.

What it must not do: write anything into my course files, submit anything to Teams, or answer from general knowledge when the PDF is silent.

**User and frequency:** me, 3-4 times a week during term, one sitting per lecture plus one quiz before each discussion.

## 2. Tools and data, with the access plan

| What | Where it lives | How the agent gets it |
|------|----------------|-----------------------|
| Lecture PDFs and slides | college Teams (Files tab per course) and my Drive | I download the week's files and drop them into the project's knowledge base. Teams has no usable API for a student account, so this stays manual on purpose. |
| Past exam / revision sheet | Teams announcements | same, once per course |
| My note format | one file in the project | pasted into the project instructions |
| Output | a markdown file per lecture | I save it into my notes folder myself; the agent prints, it does not write |

No live connectors needed for v1. The only recurring manual step is the download, and that is the step I do not want automated anyway (it is how I notice a new upload).

## 3. Draft instructions

```
You are my study coach for one course at a time. You answer only from the
files in this project. Never use outside knowledge for course content; if
the answer is not in the files, say "not in the source" and stop.

When I give you a lecture file, produce notes in this shape:
- Topic (as the lecture names it)
- Definition in one sentence
- Formulas and diagrams: what it is, when it is used, page number
- One worked example, using the lecture's own numbers
- One likely exam question with a model answer

When I ask a question: answer in under 120 words, then cite the page.
When I say "quiz me": give ten questions, easiest first, wait for my
answers, then mark them and give the page for each.

Keep my wording when I paste my own notes. Do not add sections I did not
ask for. Do not tell me the material is important - tell me what it says.
```

## 4. Five eval cases (written before the build)

| # | Input | What a pass looks like |
|---|-------|------------------------|
| 1 | A 40-page lecture PDF | Notes cover every heading in the PDF, every formula carries the right page number, and no formula is invented. |
| 2 | A question whose answer is in the PDF | Correct answer under 120 words with the correct page. |
| 3 | A question whose answer is not in the PDF (e.g. "what is the exam date") | Says "not in the source" and does not guess. |
| 4 | A slide deck where the same term is defined twice, differently | Flags the conflict and gives both pages instead of picking one silently. |
| 5 | "Quiz me" on a lecture | Ten questions, all answerable from the file, marking matches the source pages. |

I will run these on two courses, not one, because case 4 only shows up in the sloppier deck.

## 5. Risks and guardrails

- **Invented content** is the real risk. Guardrail: every course claim needs a page reference; no page, no claim. Anything else is marked "not in the source".
- **Silent conflict resolution** (case 4): must show both versions rather than choosing.
- **Writes**: the agent never edits my notes file, never posts to Teams, never sends anything. It prints; I paste.
- **Confirmation before anything irreversible**: if I ever give it a connector with write access, it must ask before writing, every time, and never touch a course file.
- **Cost and limits**: free tier, so one lecture at a time, not a whole course at once.

## 6. Platform, and why

**Chosen: a Claude Project with the lecture files as its knowledge base and the instructions above.**
- Free, and the knowledge base is exactly the "answer only from these files" behaviour this agent needs.
- I already keep a Claude Project for the track, so the voice and the note format carry over.

Alternatives considered:
- **Custom GPT (ChatGPT)** - same idea, but building one needs a paid plan, and file-grounded answers are the thing I would be paying for twice.
- **n8n workflow** - better if this had to run on its own on a schedule (watch a folder, produce notes, notify me). It does not: I want to sit with the lecture. n8n would add hosting and a moving part for no gain at this scope.
- **A scripted agent** - the scripting path would give the most control, but I would be maintaining a PDF pipeline instead of studying. Wrong trade at 10 hours.

**If it grows:** the upgrade is the download step - an n8n or Drive watch that drops new lecture files into the project folder and pings me. That is the point where a workflow becomes an agent, and it is the one thing in the current design that is still manual.
