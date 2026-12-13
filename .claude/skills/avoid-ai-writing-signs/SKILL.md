---
name: avoid-ai-writing-signs
description: Write prose that does not read as machine-generated. Use for any text a person will read, including READMEs, docs, commit messages, PR descriptions, issue comments, reports, chat replies, release notes and code comments. Based on Wikipedia's "Signs of AI writing" (WikiProject AI Cleanup). Covers vocabulary, sentence constructions, puffery, formatting habits, chatbot leftovers and citation problems, plus a final self-check.
---

# Avoid the signs of AI writing

Source: [Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing), an advice page by WikiProject AI Cleanup. Its observations apply to most prose, not only encyclopedia articles.

## The principle

The page describes how language models "regress to the mean". A specific fact gets swapped for a generic, positive statement: "inventor of the first train-coupling device" becomes "a revolutionary titan of industry". Every sign below comes from that habit.

**So the fix is specificity, not word-swapping.** The page warns against treating the signs as a checklist to strip, because that only hides the deeper problem. If a sentence only works with "pivotal" in it, it has nothing to say. Replace it with the concrete fact, number, name, cause or result, or delete it.

Before writing, ask: what does the reader need to know or do? Then say exactly that.

## 1. Content habits

**Inflated significance or legacy.** Don't claim that an ordinary detail "stands as a testament", "plays a pivotal/crucial/vital role", "marks a key turning point", "underscores its importance", "reflects broader trends", "sets the stage for", "leaves an indelible mark", is "deeply rooted" or part of an "evolving landscape". State what happened and its measurable effect, if any.

**"Shaped the conversation."** Don't place a subject inside broader "discussions" or "debates" it didn't demonstrably affect.

**Stacked notability and source-talk.** Don't list how well covered or well sourced something is ("featured in national media outlets", "independent coverage", "profiled in trade publications"). Don't keep reporting what a record "identifies" or "lists" the subject as. Cite the source and state the fact.

**Superficial -ing tails.** Avoid ending sentences with a participle that adds vague commentary: "..., highlighting its significance", "..., ensuring reliability", "..., reflecting a commitment to quality", "..., fostering collaboration", "..., contributing to ...". If the effect is real, give it its own sentence with evidence. Otherwise cut it.

**Vague connection.** Prefer the actual relationship ("X was the CEO of Y", "the bug is caused by Z") over "associated with", "connected to" or "in connection with".

**Weasel attribution.** No "experts argue", "observers note", "industry reports suggest", or "several sources" when there is one. Name who said it, or say it yourself and own it.

**Formulaic closing paragraphs.** Skip the "Despite its successes, X faces several challenges... Future outlook..." ending that closes on vague optimism. Report real open problems as concrete items, or leave them out.

**Unrequested praise sections.** Don't add "Legacy", "Impact" or "Awards and recognition" sections unless the reader asked for them.

## 2. Vocabulary to avoid

These words clump together in model output. One may be fine. Several in one passage is one of the strongest tells. Use the plain word.

| Avoid | Prefer |
|---|---|
| delve, deep dive | look at, examine, (or just do it) |
| tapestry, landscape, interplay (abstract) | the specific thing |
| testament, underscore(s), highlight(s) (verb), showcase | shows, proves, or name the evidence |
| pivotal, crucial, vital, key (as filler) | important, or drop it and say why |
| robust, meticulous(ly), intricate, multifaceted | thorough, careful, complex, or describe it |
| enhance, foster, bolster, leverage, garner | improve, encourage, support, use, get |
| vibrant, rich, profound, renowned, groundbreaking, nestled, "in the heart of" | describe it factually |
| Additionally (sentence-initial), Moreover, Furthermore | also, or start a new sentence |
| align with, resonate with | matches, fits, agrees with |
| boasts, features, offers (meaning "has") | has |
| valuable insights, seamless, enduring | say what the insight or property is |
| quietly, steady, dependable, practical, "matters", universally | only when literally true and needed |

Overused by particular models: "causal", "empirical", "correlate" (Grok); "emphasizing", "highlighting", "showcasing" (GPT-5 era). The list shifts over time. Watch for any word you reach for by reflex.

## 3. Sentence constructions

**Avoiding "is" and "has".** Write "X is a library", not "X serves as / stands as / functions as / represents a library". Write "it has three modes", not "it boasts / features / offers three modes". ("Has been featured in" is fine.)

**Negative parallelisms.** Don't keep correcting a misconception nobody voiced:
- "It's not just X, it's Y" / "not only X but also Y"
- "It's not X. It's Y." / "No X, no Y, just Z."
- "Y rather than X" (recently the most common form)

Say what the thing is. Mention what it isn't only when the reader really might assume that.

**Rule of three.** Don't force lists into triads ("fast, reliable, and scalable"; three bolded bullets) to look complete. Give as many items as exist, often one or two.

**Hedging disclaimers.** Avoid "based on available information", "while specific details are limited", "it's important to note that", "should be treated as speculative rather than definitive", "does not by itself establish", "should not be confused with". If something is unknown, say once and plainly what you don't know and why, then stop. Never pad a gap with "likely" speculation.

**Elegant variation.** Don't keep renaming the same subject with new synonyms. Use one name consistently, especially in technical writing.

**Sentence rhythm.** Don't write every sentence at the same 8–20 words joined by commas. Vary the length naturally.

**Lead sentences.** Don't open with "[Title] refers to..." or "[Title] is a curated compilation of...". Start with the subject itself.

**Summaries.** Don't end sections with "In summary", "In conclusion" or "Overall" restatements unless the piece is long enough to need one.

## 4. Formatting habits

- Headings in sentence case, not Title Case.
- Bold sparingly. Not on every key phrase, and never as an inline label at the start of every bullet ("**Speed:** it is fast").
- Lists only when items really are parallel and separate. Explanations and reasoning belong in paragraphs.
- No emoji in headings or list items unless the user's own style uses them.
- Em dashes: don't use them as all-purpose punctuation in place of commas, parentheses or colons. Don't overcorrect into a wall of commas either.
- Match the target format's quote style. Straight quotes in code, wikitext and config files.
- Use the target format's markup. No Markdown inside wikitext, HTML or plain-text fields. No text wrapped in code fences when it isn't code.
- One title heading at most. No document-level H1 repeating what the user already sees.

## 5. Chatbot leftovers (never let these reach a deliverable)

- Assistant chatter inside content: "Certainly!", "Of course!", "Great question", "You're absolutely right", "I hope this helps", "Let me know if...", "Would you like me to...", "Here is a [draft/template]...", "Feel free to...".
- Knowledge-cutoff or refusal boilerplate: "As of my last update", "As an AI language model".
- Unfilled placeholders: `[Describe ...]`, `INSERT_URL_HERE`, `2025-XX-XX`, `example.com/source1`, `TODO: add source`.
- Customer-service tone in comments, reviews or PR replies: "I have carefully reviewed", "apologies for any inconvenience this may have caused", "please point out any issues and I will resolve them".
- Self-congratulating change descriptions such as "Refined for clarity and flow", "ensured compliance with best practices while preserving..." or "enhanced readability". In commit messages and PR descriptions, say what changed and why, in plain terms.

## 6. Sources and references

- Never invent a citation, URL, DOI, ISBN, page number, version number or quote. If you can't verify it, don't include it, or say it is unverified.
- Strip tracking parameters such as `utm_source=chatgpt.com`, `utm_source=openai` or `referrer=grok.com` from URLs.
- Make sure every cited source actually supports the sentence it is attached to.
- Don't leave internal citation markers (`contentReference[oaicite:1]`, `↩`) or broken reference syntax.

## 7. Self-check before sending

Reread the draft once, asking:

1. Can I find a sentence that would survive in any document on any topic? Make it specific or delete it.
2. Do any words from section 2 appear more than once? Swap them for the plain word, or better, the concrete fact.
3. Is there a "not X but Y", a forced triad, an "-ing" tail or a "serves as"? Rewrite it plainly.
4. Is there praise, legacy, challenges/outlook or a summary nobody asked for? Cut it.
5. Is the formatting doing the work prose should do (bold labels, needless bullets, headings on a short answer)? Flatten it.
6. Is anything addressed to "the user" left inside a deliverable, or any placeholder left unfilled?
7. Is every factual claim and reference something I actually know or checked?

## Caveats

- These signs are tendencies, not rules. Skilled human writers use some of them, and plain prose isn't automatically good prose. Aim for clear, specific and accurate text, not for "evading detection".
- Follow the user's and the repository's style guides when they conflict with this skill.
- Don't apply this skill to code, identifiers or quoted material. Never rewrite a direct quotation.
