# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Quarto book project — *Javascript på klientsidan* — a Swedish-language textbook on client-side JavaScript. It is intended as course literature for the courses Webbteknik 2 and 3 at Linnéuniversitetet, targeting students without a prior technical background. The book should read like a traditional textbook: continuous prose interspersed with examples and exercises, with a certain theoretical depth while remaining primarily practical. Avoid the "copy-paste trap" in exercises.

## Commands

All commands must be run from the `manuscript/` directory:

```bash
cd manuscript

# Build HTML and PDF output
quarto render

# Live preview with hot reload (opens browser)
quarto preview
```

Build output lands in `manuscript/_book/`.

## Structure

- `manuscript/_quarto.yml` — book configuration (title, author, chapter list, output formats)
- `manuscript/kapNN-*.qmd` (Del I) and `manuscript/kap-*.qmd` (Del II–III) — chapter files in Quarto Markdown
- `manuscript/losnNN-*.qmd` — solutions to the exercises in Del I (and `losn-*.qmd` for Del II), with the introduction `losningar.qmd`
- `manuscript/filters/number-exercises.lua` — numbers the exercises and solutions
- `manuscript/references.bib` — BibTeX bibliography
- `manuscript/_book/` — generated output (gitignored)

Chapters must be listed explicitly under `book.chapters` in `_quarto.yml`. The output formats are HTML (cosmo theme) and PDF (scrreprt document class).

Project documents in the repository root:

- [OUTLINE.md](OUTLINE.md) — chapter plan, draft course plans, and open questions about the structure
- [PEDAGOGIK.md](PEDAGOGIK.md) — research summary that the book's pedagogy builds on
- [ATT-GORA.md](ATT-GORA.md) — open items, and material waiting for a chapter that is not yet written
- [INAKTUELLA-HANVISNINGAR.md](INAKTUELLA-HANVISNINGAR.md) — references between chapters that no longer hold

Keep these documents current: strike items when they are done, and do not keep logs of finished work. Git history records what changed.

Claude's memory and session history live inside the dev container and are lost when it is rebuilt. Record decisions, plans and review results that should outlast the session in these documents, not in memory.

The course site for Webbteknik 3 (repository `coursesite`, mounted at `/workspaces/coursesite`) is updated in parallel with the book. Its week plan (`public/schedule.json`) decides which chapters belong to which week, and its own `ATT-GORA.md` holds the open items for the labs.

## Content Plan

See [OUTLINE.md](OUTLINE.md) for the full chapter plan. The book follows the two courses: Del I is Webbteknik 2 and Del II is Webbteknik 3, each in the course's order. The courses' weekly themes give each part its own logic, so the book also reads in sequence outside the courses. The part names are working names.

- **Del I** (Ch. 1–18): Foundational JavaScript — values and variables, using functions (calls, arguments, return values, methods), the DOM, writing your own functions, events (including the event object), booleans, conditional statements, loops, arrays (including arrays of objects), events on many elements (bubbling and delegation), and timers (`setTimeout`, `setInterval`), with mini chapters on numbers, text, the keyboard, and the mouse in between (ch. 3, 5, 8, 12, 15 and 16). Form events (`input`, `change`) are left to the forms chapter in Del II. Del I is sized to fit the course Webbteknik 2: teach the basics well and show students where to look up the rest, rather than covering every method. Web chapters (6 and 9) come early so later language chapters can use interactive examples. Language features are introduced only in language chapters, and web chapters only use what has already been explained.
- **Del II – Datadrivna webbsidor** (Webbteknik 3, in the order of the course site's `public/schedule.json`): modules, creating and removing elements, the DOM tree; planned: objects as data, JSON and web storage, async JavaScript and fetch, classes, `find`/`filter`, forms and validation, HTTP/REST, optimisation and SEO. Chapters build on each other in order, like Del I, and refer only back.
- **Del III – Fördjupning**: chapters outside the courses (drag and drop, media, animations) and existing chapters waiting to be merged into Del II (objects, OOP, inheritance, destructuring, events in depth). Git is read in Pro Git for now; a Git chapter and a debugging chapter may come later.

Plus two appendices on HTML and CSS reference.

## Target Audience (always applies)

Every decision about the book's content, structure, order, examples and exercises must start from who the readers are:

- **Complete beginners in programming, but not on the web.** They have taken a basic course in HTML and CSS, so they know how to write, save and open web pages. Do not explain that. Assume no prior experience of programming, the command line, file systems beyond everyday use, or technical vocabulary. Every term is explained the first time it is used.
- **Many have no science background and limited mathematics.** Do not rely on mathematical notation, formulas or mathematical intuition (e.g. functions in the mathematical sense, algebra, modulo arithmetic, percentages beyond everyday use). When a calculation is needed, choose everyday contexts (prices, scores, time) and explain it in words. Avoid examples whose difficulty lies in the maths rather than in the programming concept.
- **One new idea at a time.** Prefer fewer concepts explained thoroughly over complete coverage. If a section introduces something that is not needed until later, move it to where it is needed.
- **Follow the research.** Design explanations and exercises according to the research summary in [PEDAGOGIK.md](PEDAGOGIK.md) (e.g. reading and tracing code before writing it, worked examples, Parsons problems, explicit notional machine, attention to known misconceptions). 

When in doubt, ask: *Would a first-year student from a humanities or social science programme follow this without help?* Then ask the opposite question about every sentence: *Would the student miss it if it were deleted?* Both questions apply. The first one alone leads to over-explaining (see *Prose density* below).

## Writing Conventions

- Language: Swedish throughout
- Audience: University students, no prior technical background assumed
- Style: Traditional textbook — flowing prose with integrated examples that introduce, explain, and deepen concepts
- Code style: end every JavaScript statement with a semicolon, including lines that consist only of an expression (`42;`, `typeof x;`, `` `Hej ${namn}`; ``). Exceptions: lines that open or continue a block, object literal or array (`{`, `,`), and plain-text blocks listing values for students to classify. Always use braces with `if` and loops. When several listeners stay active on the same page, start each logged string with a label that shows which listener printed it (`"keyup: en tangent släpptes"`, `` `kort: rör ${e.clientX}` ``).
- **The language and the API come first, not the examples.** This applies to the prose as well as the headings.
  - *Structure.* Sections and subsections are named and organised after what they teach: a language construct, an operator, a method or a property (`for`-loopen, `classList`, `Number()`). A heading like *En räknare* or *Mörkt läge med en knapp* says what is built, not what is learned.
  - *Prose.* The text explains the feature itself – what it does, how it is written, what it returns, its typical pitfalls – with short snippets that show just that. Don't teach a feature by walking through a longer scenario.
  - *Practical examples* come after the content they apply, under or after its section. Since the features are already explained, they need little commentary: the code, a sentence on how the parts work together, and what is new in the combination. Don't re-explain line by line what the sections above have covered; leave that to the exercises. This also applies to worked examples, which may have their own heading after the sections they apply.
  - The motivating example in the chapter opening is the exception.
- Exercises must avoid the "copy-paste trap"; students should reason and apply, not just transcribe
- **No running story.** A theme such as the quiz night can recur as an everyday example next to others (grades, tickets, VAT), but every chapter and exercise that uses it sets up its own context. The student never needs to remember a scenario from an earlier chapter.
- **Chapter openings.** Every chapter starts with a short **lead** directly under the chapter title, before the first section heading: two or three sentences that first say what the chapter is about and then place the subject in a wider context (why programs need it, with one or two everyday examples). Vary the wording of the first sentence between chapters ("Det här kapitlet handlar om…", "I det här kapitlet lär du dig…", "Här lär du dig…") so the leads don't read as a template. The model is the opening of MDN's [Conditionals](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Scripting/Conditionals) article. It does not define terms or repeat the motivating example. After the lead come two things, in whichever order reads best:
  - a **motivating example** that shows why the chapter's subject matters. It can be a problem to solve, but also a familiar situation or a short demonstration of what the student will be able to do.
  - a **clear definition** of the main concept the chapter covers, where there is one, in a sentence or two. Define the concept, not the chapter's contents.

  The motivation leads straight into the concept and is not a story of its own. Together they take a paragraph or two (about 150 words) before the first code.
- Each chapter should include one `{.callout-tip}` box with ideas on how to use AI tools to practise the chapter's topic in a meaningful way. Place it right after the **summary section** if it covers the entire chapter, or at the end of a section if it only covers that section. The box must be specific to the chapter's content — generic framing belongs in the introduction chapter only.
  - Give suggestions of prompts that students can use to deepen their understanding of the chapter's content.
  - Or give suggestions of how students can use AI tools to practise, for example by generating flash cards or example problems. The AI should quiz, explain, give hints and create practice material, never solve the exercises (PEDAGOGIK.md §10).
- Update the chapter list in `_quarto.yml` as you add new chapters, and ensure they are in the correct order for the intended progression.
- Reference authoritative online documentation (e.g., MDN Web Docs, `/en-US/` pages) where appropriate.
- Add references to `references.bib` as needed, and cite them in the text using standard Quarto Markdown citation syntax.
- Update [OUTLINE.md](OUTLINE.md) as needed to reflect changes in the chapter plan or structure.

## Chapter conventions (Del I)

The ordinary chapters of Del I follow a common template, based on PEDAGOGIK.md:

- **Scripts in Del I.** Code is written in a `<script>` element at the end of `<body>`, never in a separate file and never as a module (`type="module"`). Pages are opened directly from the file system; no web server or Live Server is needed. Do not explain how to create, save, open or reload pages (see *Target Audience*). Separate script files and modules are introduced in the modules chapter.
- **Practice page.** From chapter 6 on, each ordinary chapter has its own practice page (a folder `kapNN` with an `index.html`) in a section *En sida att öva på*. What it contains depends on the chapter:
  - *One coherent page* (the examples make the same page interactive, as the scoreboard in chapters 6 and 7): the practice page contains the elements and CSS the chapter's examples need, and the full HTML is printed in the chapter, also when it is the same as an earlier chapter's page; then a sentence says so. What only exercises use is not on the page: each exercise shows the HTML (and CSS) it needs, for the student to add when they get there. A long page up front reads as a wall of code.
  - *Stand-alone examples* (as in chapter 9): the practice page is a skeleton with a heading and the `<script>` element. Each section and each exercise that is to be tested shows the HTML it needs, wrapped in a `<section>` with its own id and an `<h2>`, for the student to add above `<script>`. The page and the script grow section by section, and nothing needs to be removed: ids, top-level variables and function names must all be unique across the chapter, so that the whole page keeps working. Where an exercise has elements without ids, the code reaches them through the section (`"#spåra button"`).

  In both cases the script grows through the chapter and the student keeps all the code they have written. Never ask them to empty `<script>`. Top-level names must not clash, two versions of the same code get different names, and an exercise that revises earlier code says to change it rather than add to it. Never reuse or copy a page from another chapter: every chapter that needs a page creates a new one. From chapter 7 on, a callout *Så provar du koden i det här kapitlet* says how to work with it.
- ***Stanna upp* boxes** (`{.callout-note appearance="simple"}` with the heading `## Stanna upp`) after the heavier sections: a few short questions that check understanding, often asking the student to predict before testing. Use new names and values rather than repeating the ones in the text just above, so the student has to apply the idea, not recall the example.
- **Notional machine.** Use the arrow model from chapter 2 (names point to values) and trace tables (one column per variable, one row per step) wherever beginners have known misconceptions.
- **A worked example** with named steps, headed by the name of what it builds (*Poängtavlan*, *Nedräkningen*), not by a fixed phrase such as *Ett löst exempel: …*. Interactive code is commented by step – *hämta*, *lyssna*, *läs*, *bearbeta*, *visa* (`// 1. Hämta`), and *hämta → bearbeta → visa* before events are introduced – so that students come to recognise the recurring pattern themselves. Do not present it as a recipe or a rule that every program must follow.
- **"Minns du?" questions are optional and narrow.** Use them only for something the chapter builds on right away, at most two or three, and only about that. They must not turn into a review of earlier chapters or delay the chapter's own subject.
- **Beyond the basics.** Put what Del I does not need in a short *Bra att veta* box with a link to MDN, or move it to the chapter where it is needed.
- **Exercises** come after the summary and the AI box, under `## Övningar`. Each is a `{.callout-note}` with the heading `## Övning – Namn`. Order: predict → trace → find the error → explain (one sentence about the whole) → Parsons problem (with distractor lines) → modify → write → a mixed exercise that uses earlier chapters. Aim for about half reading exercises. Exercises done on the student's own pages go under the subheading `### Egna sidor`. The exercise *types* are fixed, but their names vary between chapters (for example *Vad säger felet?*, *Gör fel med flit*, *Vilka rader ger fel?*), so the chapters don't feel template-driven.
- **Find-the-error exercises test the chapter's own pitfalls.** Each general error type is practised once, where it first comes up: typos and wrong case (ch. 1 and 4), `const` and `ReferenceError` (ch. 2), calling a function vs. referring to it (ch. 4), `null` from `querySelector` (ch. 6), and misspelled event names and a missing `e` (ch. 9). After that, every snippet shows a mistake that belongs to the chapter's subject. A general error type may come back only inside the chapter's new construct (scope in a loop, `const` with an array), and at most once. Keep error messages in practice by varying the format rather than inventing new typos: start from the message and find the line, start from a symptom and pick the cause among several lines, or add `console.log` to find where a value goes wrong.
- **References in exercises.** Exercises, *Stanna upp* questions and solutions refer to other chapters or exercises only when the student needs the information, for example when an exercise builds on an earlier solution.
- **Solutions.** Every exercise and *Stanna upp* question in Del I has a solution in `losnNN-….qmd`, linked to its chapter with `losningar-till:` in the front matter. The filter numbers the exercises in both files, so the headings in a solution file must be in the same order as the exercises in the chapter. When an exercise changes, change its solution too. The heading "Kapitel N:" in each solution file, and exercise numbers mentioned in running text ("övning 2.5"), are written by hand and do not update automatically.

### Mini chapters (Del I)

Del I also has mini chapters: short, reference-like chapters about a single tool (for example string methods or rounding), placed just before the first chapter that needs them. The basics they build on are already covered in an ordinary chapter, so they have even less prose. The list and placement are in [OUTLINE.md](OUTLINE.md). A mini chapter takes about 1–2.5 hours with its exercises and differs from the template above:

- **Opening:** a lead (see *Chapter openings*), then a sentence or two defining the topic, with no motivating example. The motivation comes from the chapter it precedes.
- **Body:** short code examples, each followed by a comment of a sentence or two, and a table of the methods or operators with links to MDN. No trace tables or worked examples, unless the topic has a known misconception (PEDAGOGIK.md §5).
- **No practice page** of its own. Short expressions are tried in the console. Code that spans several lines, such as event listeners, goes in the `<script>` element of a new empty page (`index.html` in a new folder `kapNN`, worded as in ordinary chapters), and accumulates as in ordinary chapters.
- **No *Stanna upp* box, summary or AI box** (an exception to the AI box rule under *Writing Conventions*).
- **Exercises:** 3–4, usually predict and one that modifies or writes code. Add find the error only when the topic has pitfalls of its own (see *Exercises* above); a single such pitfall can be a question in another exercise. They have solutions like other exercises.

## Chapter conventions (Del II)

Del II follows the Del I template (lead, motivating example and definition, *Stanna upp* boxes, worked example, summary, AI box, exercises), with these differences:

- **Readers have done Del I.** Everything in Del I may be used without explanation; refer back with "(kapitel N)" only when the student needs to look something up. The rest of *Target Audience* still applies.
- **Scripts.** From the modules chapter on, code lives in separate files loaded as modules (`<script type="module" src="main.js"></script>`), and pages are opened with Live Server, as in the course labs. The modules chapter explains this; later chapters do not.
- **Practice page.** Each chapter has its own folder with `index.html` and `main.js` (plus other modules where the chapter needs them), set up in *En sida att öva på* as in Del I. The rules about one growing script, unique names and never emptying the script apply as in Del I.
- **English names.** Variables, functions, classes, ids, CSS class names and file names are in English from the modules chapter on (`score`, `createCard`, `#product-list`). Comments, text shown on the page and logged strings stay in Swedish. Del I keeps its Swedish names. The modules chapter says once why the convention changes.
- **The labs do the writing.** Most of the course's writing practice is in the labs on the course site. Chapter exercises are mainly reading exercises (predict, trace, find the error, explain, Parsons), plus one or two that modify or write. Before writing a chapter, read the labs for its week: the chapter prepares for them but does not solve them, so choose other contexts and data than the labs use.
- **Solutions** as in Del I: every exercise and *Stanna upp* question has a solution in a `losn-….qmd` file linked with `losningar-till:`.
- **Data in the DOM.** Data (from the user, a file or an API) is never put into an HTML string. `innerHTML` may build a structure from HTML written in the code, including deeper structures, and the data is added afterwards with `textContent` (or `dataset`, attributes) on the elements inside it. `createElement` is the other way to build. `innerHTML = ""` empties an element.

## Prose density (always applies)

The book tends to over-explain. Every rule above tells us what to add. This section is the counterweight. Extra words cost the student working memory and attention (PEDAGOGIK.md §11). Reinforcement belongs in the activities, where the student does the work, not in the prose.

- **Say each point once.** Explain a concept in one place with one example. Do not restate it in new words "to be safe". Repetition belongs in *Stanna upp* boxes, exercises and the summary.
- **One analogy per concept, briefly.** One or two sentences, then let the code take over. Do not mix analogies, extend them past the point they map, or return to them later in the chapter.
- **Get to code quickly.** Keep the opening short (see *Chapter openings*). Then follow the pattern: one or two sentences, a short example, a comment.
- **One idea per paragraph.** A paragraph that also generalises, gives a tip and points forward should be split or cut.
- **Don't talk about the text.** Avoid signposting and emphasis that announces a point instead of making it: "Det viktiga att förstå är…", "det är värt att säga rakt ut", "Här ser du tydligt…", "Lägg märke till…", and filler words like "faktiskt" and "alltså".
- **No forward references to explanations.** If something can be explained where it is needed, explain it there; don't defer it to a later section or exercise. A pointer to an exercise where the student does the work themselves ("du gör spårtabellen själv i övningen …") is fine.
- **Back-references only when the reader needs them.** Link to an earlier chapter when the student needs to look something up, not to remind them they have seen it. "(kapitel X)" is enough.
- **Keep explanations to the main line.** Brevity is not enough: ask whether each passage belongs where it stands. A passage that demonstrates a mistake belongs in the chapter's error section. A passage that walks through a longer example step by step (e.g. a trace table) is usually a worked example, and belongs at the start of the exercise that practises it. Corollaries of a rule already explained ("so a call can also be an argument") get a sentence and an example, not a section of their own.
- **No detours.** No side facts, practical caveats or previews of later chapters unless the current section needs them. A forward pointer is fine where the text needs one, for example when a section warns about a limitation that a later chapter solves. Keep each to a sentence, and don't let them pile up.
- **Define terms briefly.** "Every term is explained" means a short definition where the term is first needed, not a paragraph.
- **Trust the activities.** Do not pre-empt every possible confusion in the prose. Cover the known misconceptions (PEDAGOGIK.md §5) once, then leave the rest to *Stanna upp* boxes and exercises.

**Don't keep text for other chapters' sake.** When tightening a chapter, judge each passage only by what this chapter needs. If another chapter refers to something you cut, leave that chapter alone and record the stale reference in [INAKTUELLA-HANVISNINGAR.md](INAKTUELLA-HANVISNINGAR.md). Fix the reference when that chapter is reviewed, and strike the entry.

**Budget.** Chapter prose, excluding code blocks and exercises, should rarely exceed about 2,500 words. A chapter that grows past that is covering too much or saying it too often.

**Revision pass.** Before finishing a section, reread it and delete sentences that repeat the previous one, analogy extensions, meta-comments, hedges and unneeded back-references. MDN's [Functions](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Scripting/Functions) article is a useful reference for density, though not for pedagogy. Our chapters keep their notional machine, misconceptions and check questions.
