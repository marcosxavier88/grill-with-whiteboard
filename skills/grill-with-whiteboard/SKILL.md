---
name: "grill-with-whiteboard"
description: "Interview in rounds to sharpen a plan, process or design, drawing a whiteboard and keeping a glossary and decisions doc as you go. Use when asked to grill, stress-test or whiteboard something."
---

# Grill with whiteboard

Reach a shared understanding with the person about a plan, a process or a design before anything gets built, and leave behind two things they can keep: a whiteboard that shows it, and a context doc that defines its words and records its decisions.

Build the picture and the words during the interview, not after it. A drawing made at the end only records what was said. A drawing made as you go exposes the gaps while there is still someone in the room to ask.

## The interview

1. **Read before you ask.** Go through everything the person gave you or pointed at: documents, transcripts, an existing application, connected sources. A question whose answer sits in the material wastes their attention. Look facts up; bring decisions to the person.
2. **Map the open decisions as a tree.** Decisions depend on each other: which integrations are needed depends on which systems stay. A question is ready when everything it depends on is settled.
3. **Ask in rounds.** In each round, ask every question that is ready: not one at a time, and not the whole tree. Give each question a short title, what the answer changes, and your recommended answer with the reason. The recommendation gives the person something to react to and shows your reasoning so they can correct it. Use the session's question tool when it has one, recommended option first (it takes a few questions per call, so a large round takes several calls); otherwise send a numbered list. Then wait.
4. **After each round,** record the answers, update the whiteboard and the context doc straight away, work out which questions are now ready, and ask the next round.
5. **When the person does not know,** do not stall and do not guess in silence. Record an assumption (what you will proceed with) and an open question (who could answer it, and what changes if the answer is different). Both go on the board and in the doc.
6. **Push on words.** When one word is used in two senses, two words are used for one thing, or the person's wording conflicts with the glossary, stop and settle it: propose one term and one meaning. Test a fuzzy boundary with a concrete case, such as: a package comes back with a page missing, so is that an exception or a return?
7. **Finish with a confirmation.** When no question is ready and none is waiting, summarize what was decided, what was assumed and what is still open, and ask the person to confirm that this is the shared understanding. Until they confirm, do not start the work the interview is for. The whole point is to catch a wrong assumption before it gets multiplied.

Skip questions that have an obvious default. State the default in the summary as an assumption the person can veto, so their attention goes to the decisions that are really theirs.

## The whiteboard

Create it after reading and before the first round, so the person watches it fill. Use the Whiteboard artifact type when the session lists one, and follow the instructions it returns. Title it `[Subject]: today and proposed`. If the session has no whiteboard, say so and keep the same sections as diagrams in the context doc.

Sections:

- **Today:** how it works now. Who does what, in what order, where work is handed over, where it hurts. Leave it out when nothing exists today.
- **Proposed:** the same flow as it should work, with what changes marked.
- **Open questions:** one sticky per open question or assumption. Mark it resolved when it is settled.
- A calling skill may ask for more sections, such as Architecture.

Keep it readable:

- One idea per block, and a label on every arrow saying what moves along it.
- Use the glossary's terms exactly. A board that says request where the doc says order restarts the confusion the interview just settled.
- Make assumptions look different from facts (one color, with a legend).
- Split a flow into sub-flows once it passes about a dozen steps.
- Update after every round, and tell the person in one line what changed.

## The context doc

One living doc, created together with the board and titled `[Subject]: context`. Use the session's document tool when it has one. Three sections:

- **Glossary:** a table of Term, Meaning (one sentence), Not to be confused with, Source. Meanings only: no specifications and no implementation detail.
- **Decisions:** only decisions that are hard to reverse, would surprise someone who lacks the context, or settled a real trade-off. For each: the date, the decision, why, and what it rules out. Most answers in the interview are not decisions of this kind; the board already shows them.
- **Assumptions and open questions:** a table of Item, Assumed for now, Who can answer, What changes if the answer is different.

Write a term or a decision into the doc when it is settled, not at the end.

## Data rules

The board and the doc are artifacts that get shared, so keep regulated and secret data out of them:

- Use dummy names and identifiers, never real people's.
- If the material appears to contain real personal or health data, stop, say so, and ask for a redacted copy before continuing.
- Never copy passwords, keys, tokens or connection strings into either artifact.
- When unsure whether something is sensitive, treat it as sensitive and ask.

## When another skill calls this one

Take the subject and any extra board sections it asks for. When the person has confirmed, hand back the links to the board and the doc, and the lists of decisions, assumptions and open questions.

---

Adapted, in our own words, from the grilling and domain-modeling skills in the mattpocock/skills repository.