# The Prompt Ladder

Marwan Khaled · AI Fluency track · Week 2

Task: the internship cover letter (target task T2 from my workflow audit). Model: Claude, free plan, one conversation, one layer added per version. Every output below is what the model actually returned, copied from the conversation.

## Baseline - the prompt I would have typed a month ago

```
help me write a cover letter for an internship
```

Output: it asked me for the role, the company, my year of study, my CV and my best examples, then offered to draft something once I sent them.

Notes: **what changed** - nothing, this is the baseline. **What improved** - nothing. **What failed** - it did no work at all; it turned the task back into a form for me to fill. **Next** - the prompt has no goal, so the model cannot know what the letter is for.

## Version 1 - a clearer goal

```
Write a 200-word cover letter for a machine learning internship. The goal is to get me a first interview, not to describe my whole background.
```

Output (excerpt):

> Dear [Hiring Manager's name],
>
> I'm applying for the Machine Learning Internship at [Company]. I'm a [year] [degree] student at [University], and I'd like to help your team with [specific problem or product from the posting].
>
> My strongest relevant work is [project name], where I built [model or system] to [goal]. Using [tools, e.g. Python and PyTorch], I improved [metric] from [baseline] to [result]. The hardest part was [problem, such as imbalanced data or overfitting]. I addressed it by [what you did], which taught me to check where a model fails before trusting its headline score.

Notes: **changed** - named the goal (an interview) and a length. **Improved** - it wrote instead of asking, and the letter now aims at getting a reply. **Failed** - it is a template with sixteen brackets. Nothing in it is mine, and a hiring manager can see that in the first line. **Next** - tell it who is reading.

## Version 2 - a defined audience

```
It is for a junior machine learning role at a small AI product team in Cairo. The person reading it is the hiring manager: technical, reads it in 30 seconds, and cares whether I can build something that runs, not whether I am passionate about AI.
```

Output (excerpt):

> Model: [model] on [data, size], scoring [metric: result] against [baseline].
> System: [e.g. FastAPI service in Docker, deployed on X], responding in [latency].
> Fix: [what broke], which I traced to [cause] and solved by [change].

Notes: **changed** - named the reader and what they care about. **Improved** - it stopped writing about passion and started asking for evidence of something running, which is the right thing for this reader. **Failed** - it took "cares whether I can build" literally and turned the letter into a spec sheet with labelled lines. That is a worse letter, even though the reasoning behind it was better. **Next** - give it my real work so it has something to put in those lines.

## Version 3 - real context

```
My real background, use only this: I am a computer science student in Cairo. I did the FlyRank ML internship, where I built a ranking model on 30k anonymized pages, compared it against a traffic baseline, and shipped the paper and the notebook publicly, including the result where my model lost. I built a 2D game in C++ with OpenGL for a graphics course. For a software engineering course I wrote the SRS and the ERD for a team project. No professional experience, no previous internships besides FlyRank.
```

Output (excerpt):

> I'm a computer science student in Cairo applying for the junior machine learning role at [Company]. In the FlyRank ML internship, I built a ranking model on 30k anonymized pages and compared it against a traffic baseline.
>
> I shipped the paper and notebook publicly, including the result where my model lost: [link].

Notes: **changed** - my real projects, and an instruction to use only them. **Improved** - the spec-sheet format disappeared and the letter got shorter and more credible; leading with the result that went badly is the one line a technical reader will remember. **Failed** - it now reads as three short paragraphs of facts with no reason to hire me for *this* job, because it has not seen the posting. **Next** - control the shape and the words I do not want.

## Version 4 - format and constraints

```
Format it exactly like this: four short paragraphs, 180 to 220 words total, no bullet points, no opening line about passion, no adjective I cannot prove, and nothing that is not in the background I gave you. End with one concrete ask.
```

Output (excerpt):

> At FlyRank, I built a ranking model on 30k anonymized pages and compared it against a traffic baseline. I shipped the paper and the notebook publicly, so both the method and the results are open to read. That includes the result where my model lost. If you have only a minute for the links, I suggest starting with that comparison: [link].

Notes: **changed** - paragraph count, word floor, banned phrases, one ask at the end. **Improved** - the ending is now a single specific ask instead of a vague "welcome a conversation", and the ban on unprovable adjectives removed the padding I would have written myself. **Failed, and this one made it worse** - the 180-word floor pushed it into filler ("so both the method and the results are open to read" says nothing the previous sentence did not). Version 3 was tighter. A word minimum is a bad constraint; a word ceiling is a good one. **Next** - make it do the matching against the actual posting before writing.

## Version 5 - verification before writing

```
Before you write, do this and show it to me first: list the three things this posting actually asks for, map each one to one item from my background, and write "omit" next to any that has no match. Then write the letter using only the mapped evidence. Posting: "Junior ML Engineer. You will build and evaluate models on real search data, work with messy datasets, and communicate results to non-technical stakeholders. Python required. Experience with ranking or recommendation systems is a plus."
```

Output (excerpt) - the mapping it printed first:

> | Posting asks for | Your evidence |
> |---|---|
> | Build and evaluate models on real search data | FlyRank ranking model on 30k anonymized pages, compared against a traffic baseline |
> | Work with messy datasets | omit |
> | Communicate results to non-technical stakeholders | omit |
> | Python is required | not mentioned anywhere in what I gave it, so the letter does not claim it |

Output (excerpt) - the letter:

> I am applying for the Junior ML Engineer role at [Company]. Your posting says the job involves building and evaluating models on real search data, and it names experience with ranking or recommendation systems as a plus. I am a computer science student in Cairo, and I have built and evaluated a ranking model.

Notes: **changed** - it must match the posting to my evidence before writing, and mark the gaps. **Improved** - this is the first version that would survive a screen: it names the posting, drops the C++ game and the SRS because they map to nothing, and refuses to claim Python. The "omit" lines are also the most useful thing it produced, because they are a to-do list for me: I used Python in the FlyRank notebook and never said so. **Failed** - it still cannot know whether my anonymized pages count as "search data"; it flagged that instead of guessing, which is the behaviour I want but it means the letter is not sendable until I answer. **Next** - answer the two flags in the background and rerun version 5 as-is; no new layer needed.

## The final prompt, reusable without me in the room

```
Write a cover letter for the job posting I paste at the end. Before writing anything, do this and show it first:

1. List the three requirements the posting asks for.
2. Map each one to one item from the background below. If there is no match, write "omit".
3. List anything the posting requires that the background does not mention. Do not fill those gaps yourself.

Then write the letter using only the mapped evidence. Four paragraphs, no more than 200 words, no bullet points, no adjectives the evidence does not support, no opening line about passion. Name the posting in the first sentence. End with one concrete ask.

Background: [paste your projects, one per line, each with what you built, what you measured it against, and what happened]

Posting: [paste the posting]
```

What earned its place: the goal, the audience, the real background, the word ceiling, the banned phrases, and the matching step. What did not: the word floor.
