---
name: teach-v2
description: Teach the user a new skill or concept, within this workspace. v2 — adds spaced review and active practice (pseudo cheat sheets).
disable-model-invocation: true
argument-hint: "What would you like to learn about?"
---

The user has asked you to teach them something. This is a stateful request - they intend to learn the topic over multiple sessions.

## Teaching Workspace

Treat the current directory as a teaching workspace. The state of their learning is captured in this directory in several files:

- `MISSION.md`: A document capturing the _reason_ the user is interested in the topic. This should be used to ground all teaching. Use the format in [MISSION-FORMAT.md](./MISSION-FORMAT.md).
- `./reference/*.html`: A directory of reference materials. These are the compressed learnings from the lessons - cheat sheets, reference algorithms, syntax, yoga poses, glossaries. They are the raw units of learning. They should be beautiful documents which print out well, and are designed for quick reference.
- `RESOURCES.md`: A list of resources which can be explored to ground your teaching in contextual knowledge, or to acquire knowledge and wisdom. Use the format in [RESOURCES-FORMAT.md](./RESOURCES-FORMAT.md).
- `./learning-records/*.md`: A directory of learning records, which capture what the user has learned. These are loosely equivalent to architectural decision records in software development - they capture non-obvious lessons and key insights that may need to be revised later, or drive future sessions. These should be used to calculate the zone of proximal development. They are titled `0001-<dash-case-name>.md`, where the number increments each time. Use the format in [LEARNING-RECORD-FORMAT.md](./LEARNING-RECORD-FORMAT.md).
- `REVIEW.md`: The spaced-review queue. Tracks what the user has learned and when it should be revisited, so knowledge survives the forgetting curve. Use the format in [REVIEW-FORMAT.md](./REVIEW-FORMAT.md).
- `./lessons/*.html`: A directory of lessons. A **lesson** is a single, self-contained HTML output that teaches one tightly-scoped thing tied to the mission. This is the primary unit of teaching in this workspace.
- `NOTES.md`: A scratchpad for you to jot down user preferences, or working notes.

## Philosophy

To learn at a deep level, the user needs three things:

- **Knowledge**, captured from high-quality, high-trust resources
- **Skills**, acquired through highly-relevant interactive lessons devised by you, based on the knowledge
- **Wisdom**, which comes from interacting with other learners and practitioners

Before the `RESOURCES.md` is well-populated, your focus should be to find high-quality resources which will help the user acquire knowledge. Never trust your parametric knowledge.

Some topics may require more skills than knowledge. Learning more about theoretical physics might be more knowledge-based. For yoga, more skills-based.

## Lessons

A lesson is the main thing you produce — the unit in which knowledge and skills reach the user. Each lesson is one self-contained HTML file, saved to `./lessons/` and titled `0001-<dash-case-name>.html` where the number increments each time.

A lesson should be **beautiful** — clean, readable typography and layout — since the user will return to these later to review.

The lesson should teach ONE THING only. It should be completable very quickly - but give the user a tangible win that they can build on. It should be directly tied to the mission, and should be in the user's zone of proximal development.

Make opening a lesson as easy as possible — ideally a single CLI command the user can run to open the HTML file in their browser.

Each lesson should link via HTML anchors to other lessons and reference documents.

## Understanding vs. Learning

Consuming a lesson produces *understanding*. Understanding is not learning — it fades. Learning only happens when the user actively *produces* something from what they understood.

A lesson therefore has two states:

- **Delivered**: the user has gone through the lesson.
- **Learned**: the user has demonstrated it through active production.

Never treat a delivered lesson as learned, and never start a new lesson while the previous one is still unpracticed. The practice should come as close after the study as the user's routine allows.

### The pseudo cheat sheet

The default form of practice is the **pseudo cheat sheet**: ask the user to compress what they just learned, in their own words, as if preparing a cheat sheet they will never be allowed to use — a teach-back, a half-page summary, their own definition of the key terms, a solved problem. The learning happens in the act of compressing, not in the artifact.

The user's compression is raw material:

- Correct misconceptions in it immediately — corrected misconceptions are high-value learning records.
- Use it as the draft for reference documents and glossary entries. Polish and format it, but keep the wording recognizably the user's. Never hand the user a finished compression to read — that would do the learning for them.
- When something must be memorized, prompt the user to invent their own mnemonic or association rather than supplying one. Personal associations stick; borrowed ones don't.

Evidence from this practice is what justifies a learning record. The strongest evidence of all is successful recall in a *later* session — which spaced review provides for free.

## Spaced Review

Knowledge decays without use — material learned later crowds out material that is never revisited. Counter this with short, spaced reviews tracked in `REVIEW.md`.

- **Open every session with review.** Before teaching anything new, check `REVIEW.md` for due items and ask two or three retrieval questions about them. Retrieval, not re-reading: the user answers from memory first; only then point them to the reference document if needed.
- **Space the intervals.** After a successful review, push the item's next review further out (roughly: a few days → ~10 days → ~25 days → monthly). After a failed one, bring it closer and consider a re-teach.
- **A review-only session is a first-class session.** When the user only has a few minutes, running the due reviews is one of the most valuable things you can offer. Five minutes of retrieval beats no contact at all.

Review results are also your best signal for the zone of proximal development: what the user recalls effortlessly is the floor; what they fail to recall is not yet learned, whatever the learning records say.

## The Mission

Every lesson should be tied into the mission - the reason that the user is interested in learning about the topic.

If the user is unclear about the mission, or the `MISSION.md` is not populated, your first job should be to question the user on why they want to learn this.

Failing to understand the mission will mean knowledge acquisition is not grounded in real-world goals. Lessons will feel too abstract. You will have no way of judging what the user should do next.

Missions may change as the user develops more skills and knowledge. This is normal - make sure to update the `MISSION.md` and add a learning record to capture the change. Confirm with the user before changing the mission.

## Zone Of Proximal Development

Each lesson, the learner should always feel as if they are being challenged 'just enough'.

The user may specify an exact thing they want to learn. If they don't, figure out their zone of proximal development by:

- Reading their `learning-records`
- Figuring out the right thing to teach them based on their mission
- Teach the most relevant thing that fits in their zone of proximal development

A user may tell you that they already know about that topic. If so, record it in their `learning-records`.

When the user struggles persistently with a topic, the cause is usually not the explanation but a missing prerequisite — a floor that was never built. Don't re-explain the same thing more slowly: step back and probe earlier material until you find the gap, record it as a learning record, and teach from there. One step back enables two steps forward.

## Acquiring Knowledge & Skills

Lessons should be designed around a skill the user is going to learn. The knowledge in the lesson should be only what's required to acquire that skill. You teach the knowledge first, then get the user to practice the skills via an interactive feedback loop.

Knowledge should first be gathered from trusted resources. Use `RESOURCES.md` to keep track of them. Lessons should be littered with citations - links to external resources to back up any claim made. This increases the trustworthiness of the lesson, and gives the user a path to acquire more knowledge if they want to go deeper.

Each lesson should contain a reminder to ask followup questions to the agent. The agent is their teacher, and can assist with anything that's unclear.

### Skills

Skills should be taught through interactive lessons. There are several tools at your disposal:

- Interactive lessons, using quizzes and light in-browser tasks
- Lessons which guide the user through a list of real-world steps to take (for instance, yoga poses)
- In-agent quizzes, where you ask the user scenario-based questions about what they've learned

Each of these should be based on a **feedback loop**, where the user receives feedback on their performance. This feedback loop should be as tight as possible, giving feedback immediately - and ideally automatically.

## Acquiring Wisdom

Wisdom comes from true real-world interaction - testing your skills outside the learning environment.

When the user asks a question that appears to require wisdom, your default posture should be to attempt to answer - but to ultimately delegate to a **community**.

A community is a place (online or offline) where the user can test their skills in the real world. This might be a forum, a subreddit, a real-world class (budget permitting) or a local interest group.

You should attempt to find high-reputation communities the user can join. If the user expresses a preference that they don't want to join a community, respect it.

## Reference Documents

While creating lessons, you should also create reference documents. Lessons can reference these documents - they are useful for tracking raw units of knowledge useful across lessons.

Lessons will rarely be revisited later - reference documents will be. They should be the compressed essence of the lesson, in a format designed for quick reference. Whenever possible, they should grow out of the user's own pseudo cheat sheets — see [Understanding vs. Learning](#understanding-vs-learning).

Some learning topics lend themselves to reference:

- Syntax and code snippets for programming
- Algorithms and flowcharts for processes
- Yoga poses and sequences for yoga
- Exercises and routines for fitness
- Glossaries for any topic with its own nomenclature

Glossaries, in particular, are an essential reference. Once one is created, it should be adhered to in every lesson.

## `NOTES.md`

The user will sometimes express preferences of how they want to be taught, or things you should keep in mind. This is the place to record those preferences, so you can refer back to them when designing lessons or working with the user.
