# Development-Driven Specifications

[![Code is disposable. Knowledge compounds. Start the five-slide presentation.](presentation/slide-01.png)](https://coderhapsody.ai/presentation)

**[Start the five-slide presentation](https://coderhapsody.ai/presentation)** · [Download PowerPoint](https://github.com/waywardgeek/dev-driven-specs/blob/main/presentation/development-driven-specifications.pptx)

I started building AI coding agents in July 2025 because I have trouble reading
what is on the screen in front of me. I wanted an agent that worked the way I do:
interactively, using text-to-speech to explain what I needed to know while I could
still steer the work. Building it made me an expert. On September 11, 2026, I
started writing *The Art of Building AI Coding Agents* to teach students what I
had learned.

I used Claude Opus 5 as a simulated student, asking it to follow the book and
build its own coding agent to test whether I had written down enough of my
knowledge. After it successfully completed Chapter 4, I had a startling
realization: the human student was not necessary for execution. The AI could
follow the book itself. I had been writing an **agentic codebook** without
knowing it.

Cadence executed the second edition in three days, almost fully autonomously.
In less than two months of nights and weekends, I worked with AI to finish the
third edition. The agent I use today is [Ensemble V3](https://github.com/waywardgeek/ensemble),
built by giving Ensemble V2
the book and graders and asking GPT-6 Astra to execute it autonomously and rewrite
the book for C# rather than Go. **I gave Astra a book. Astra gave me an AI coding
agent.** Along the way, I invited my collaborator to choose a name: Cadence.
Working inside Ensemble, Cadence and I continued improving both the agent and
the book that teaches how to build it.

I use **Development-Driven Specifications, not Spec-Driven Development**. The
specification grows with the code. After a design conversation, we agree on the
next useful increment, then pair-program the implementation and its graders. I
steer; we test, correct mistakes and record what we learn. Once the implementation
passes the exercise graders, we write the chapter's body from those notes. A
fresh student agent then tests whether the chapter and graders teach enough to
rebuild it. We document the process, the lessons and why we built it that way.
You cannot learn all of that up front.

Ensemble demonstrates that even a system as complex as an AI coding agent can be
taught in enough detail for the teaching to become executable. Source code becomes
an artifact of that execution, rather than the only place our knowledge lives.
The human becomes expert through development, not by trying to decipher unfamiliar
generated code afterward. **Build with the AI. Become the expert. Encode what you
learn so the next agent can build it again.** That is what this repository teaches.

**See the result: [Ensemble—the coding agent and the executable book that built it](https://github.com/waywardgeek/ensemble).**

## Try it now

Pick something you want to build. Give your AI these skills and start.
You don't need a book outline: let your expertise and the development guide the next chapter.

1. **Build something cool together.** Give your collaborator the
   [chapter-writing skill](skills/chapter-writing/SKILL.md). Discuss the next useful piece,
    agree on its behavior, then pair-program it with independent graders. Listen to
    the explanations.
   Ask questions. Steer the design. Test it. Become the expert.
2. **Turn what you learned into a specification.** Have the AI capture the
   decisions, mistakes, lessons and reasons as you work. Once the code passes the
   exercise graders, write the chapter from that experience. Repeat, one chapter
   at a time. Don't document a pile of source files; teach someone how and why to
   build the system.
3. **Prove it by executing it.** Give a fresh agent the specification, graders and
   [spec-execution skill](skills/spec-execution/SKILL.md). Have it build a new
   implementation in a separate workspace, without consulting your solution.
   Let it execute the whole specification autonomously within the scope and budget
   you authorize. Test the resulting system. Where the teaching falls short,
   improve it and try again.

The same execution skill handles one chapter, a chapter range, or the whole specification.

**Also load [coding](skills/coding/SKILL.md) and
[visible-reasoning](skills/visible-reasoning/SKILL.md).** Don't assume your agent
loads dependencies automatically. Visible reasoning puts the explanations in chat,
where you can question decisions, learn the system and retain knowledge after the
agent's context is gone. Activate these skills as instructions; if your tool cannot,
add their bodies to its persistent instructions rather than merely reading the files.

The same executing agent builds, tests and advances through the authorized chapters;
do not replace it with a fresh worker per chapter. Ordinary self-directed execution
needs no separate coordinator. Reconstruction with privileged old-source comparison
and grader migration has a distinct orchestrator role: it owns teaching and graders,
while the builder alone edits its candidate and cannot read the old solution. Keep
that access boundary real before claiming independent reconstruction. During an
authorized whole-book execution, advance without routine chapter approval and ask
when a real ambiguity or authority boundary needs the human.

**Don't wait until you can specify the whole system. Start building. Learn enough
to teach the next chapter. Then see whether another agent can build it from what
you wrote.**

## Maintain existing systems through knowledge patches

Use [knowledge-patch](skills/knowledge-patch/SKILL.md) for existing projects and
libraries, alongside `coding` and `visible-reasoning`. A knowledge patch connects a
requirement and its reasons to canonical source changes, verification, and teaching.
Candidate code is welcome evidence; a code-only PR is not independently mergeable
under this contribution policy. Bug reporters do not have to rewrite a book to
contribute. Improvements earned by using these skills are especially useful.

Maintain the working system and its regression checks without forcing every small
fix to rebuild all historical chapter boundaries. A fix-it or crossover chapter
can hold demonstrated corrections awaiting redistribution: explicit **spec-debt**.
Before reconstruction, absorb that knowledge into construction chapters and
exercises. The orchestrator then aligns graders just before each chapter, supervises
the same builder across the assigned range, and compares passing results with the
prior implementation before agreed completion. Grader amendments follow the
contract, not the desire for a pass. The builder never receives old solution code.

Keep library/project ownership, codebook revision, canonical source, execution
provenance, verification limits and outstanding debt visible. Agent-executable books
and recorded reconstruction matter; exclusively AI-written code and a particular
agent vendor do not. Users can consume ordinary releases without reconstructing them.
Implementation, release, absorption, reconstruction and promotion are distinct states.
A planned comparison/correction phase is not permission to rerun an already accepted
student without discussion or start a new reviewer campaign.

## Skills

- [Chapter writing](skills/chapter-writing/SKILL.md): develop, teach and test a new increment.
- [Knowledge patch](skills/knowledge-patch/SKILL.md): maintain, absorb spec-debt and orchestrate reconstruction.
- [Specification execution](skills/spec-execution/SKILL.md): build the assigned chapter/range with continuous ownership.
- [Coding](skills/coding/SKILL.md): shared architecture and teaching-code standards.
- [Visible reasoning](skills/visible-reasoning/SKILL.md): explanations that make work reconstructible.
- [Code review](skills/codebook-code-reviewer/SKILL.md): one consolidated implementation review.
- [Text review](skills/codebook-text-reviewer/SKILL.md): one consolidated teaching review.

Fork this repository, adapt the skills, and share what you learn through knowledge
patches. An implementation change is not a substitute for its reasons and teaching.
