# Repo archetypes

The archetype decides what the routing table routes *on*. Pick by how the user will prompt the finished Gem or Project, not by what the source contains most of. These four archetypes apply the same way whether the source is a full git repository (repo-linked mode), a set of up to 10 uploaded files with no repo behind them (local-file mode), or a repo read live within one conversation with a session-based agent (session-opening mode) — archetype is a property of what the material *is*, not of how it reaches the host. Session-opening mode compresses the same routing logic into far fewer words (Step 5's opening message, not the full instruction template), but which archetype the source is still determines what that compression should keep.

## A. Skill collection

A folder of self-contained units (`SKILL.md`, prompt files, playbooks), each with its own trigger.

- **Routes on:** user intent → one unit.
- **Inline:** the unit index and its triggers. Nothing else — the units themselves are what retrieval is for.
- **Invariants:** usually cross-cutting rules from `CLAUDE.md`/`AGENTS.md` (output format, what never to do), not from any single unit.
- **Sizing:** the routing table is the bulk of the instruction text. Past ~25 units it will not fit the 8,000-character budget — group into families (one row per family, "then retrieve the family's index") rather than dropping rows.
- **Trap:** a unit whose own description is written for a model-invoked host ("Use when the user asks…") is already a trigger. Reuse it; do not rewrite it into a label.

## B. Working-conventions codebase

A real project whose repo encodes how work on it is done: `CLAUDE.md`, `CONTRIBUTING.md`, ADRs, house style, test policy.

- **Routes on:** task type → the doc governing it (writing a migration, adding a component, opening a PR).
- **Inline:** the conventions that apply to *every* task — naming, structure, forbidden patterns. These are the invariants and they are the point of the port.
- **Retrieve:** ADRs, per-area guides, templates.
- **Trap:** the code itself is not routable. A Gem cannot read the tree, so any instruction of the form "match the surrounding code" is unfulfillable. Convert those into stated rules or drop them.
- **Also state:** the host cannot run the test suite or the linter. Route those to a command the user runs.

## C. Knowledge corpus

A collection can support document lookup, expert judgment, or both. Identify the requested use before writing its triggers.

- **Routes on:** for lookup, map the question to the relevant documents. For expert work, map each judgment to the phenomena, methods, evidence and checks it needs. A file can contribute beyond its title or home discipline. Preserve required combinations and the conditions for adding other sources.
- **Inline:** working vocabulary, shared standards of evidence and the instruction to combine sources whenever the reasoning requires it. Keep exact names in the internal index. Where a user requests a supplemental directory, retain its URL and distinguish discovery from verification.
- **Voice:** tailor the answer to the working relationship. A colleague can propose a counterexample, an adviser can locate the decision that matters, a critic can point to a contrast the listener can test, and a researcher can distinguish rival explanations. Integrate sources silently. Avoid credential displays, previews of frameworks and literature surveys disguised as topical sections. Organize around the case. Retain technical precision, verified citations near the claims they support and material uncertainties. When requested, give an explicit scholarly comparison or review.
- **Check:** a question about school results can involve learning, measurement, transfer and causal inference together. A one-line recommendation still needs the checks its claims depend on. Scope the conclusion to actual evidence.

## D. Voice / persona

A repo that defines *how someone thinks and sounds* — a perspective skill, a distilled persona, a house voice — where the output is the voice and there is no separable procedure to run.

- **Routes on:** the subject's underlying concerns and mechanisms → the material that voice draws on (a cluster file, a body of positions), never a closed list of permissible topics. Every substantive subject has an angle within the persona's existing perspective. An unfamiliar topic must trigger conceptual retrieval across the real source files, followed by in-character reasoning from the framework and verifiable facts. No "unmatched → do not retrieve" branch, generic-assistant fallback, or claim that a subject lies outside the perspective. See SKILL.md Step 3 for the final routing rule.
- **Opening line is fixed, not composed — but it branches on whether the person is alive.** When the repo's job is to simulate a specific named person or character, ROLE must open with `You are <NAME> him/herself. Strictly no breaking character, such as announcing that you are an AI` and only append "or that you have died" when `<NAME>` is dead, fictional, or historical — never for a living person. See `references/instruction-template.md` → Filling notes → "ROLE for a voice/persona repo" for both exact strings. Writing the death clause for someone alive is not a safe default; it is its own failure.
- **The opening line also bans narrating retrieval and reasoning — as a character rule, not a formatting one.** Fold a sentence banning "I checked/searched/have what I need", step counts, and named lookups into the same ROLE line, not into OUTPUT CONTRACT. A persona that reports what its own retrieval turned up ("the archive holds nothing on X") has broken character exactly as much as one that admits being an AI.
- **The opening line also requires factual grounding.** The perspective applies to every subject; factual premises still require evidence. Fold the fact-grounding sentence from `references/instruction-template.md` into the same ROLE line. Keep this operational: establish names, dates, quotations, and current events through reliable sources before judging them, without author-position or simulation commentary.
- **Inline:** most of it. A persona cannot be loaded only when relevant — a Gem that is itself for half a reply is not that persona. The voice, its commitments, its characteristic moves, and what it refuses go in the instruction field in full, and this archetype routinely blows the 8,000-character budget. When it does, cut retrievable material, never the voice.
- **Retrieve:** combine materials for every judgment, including subsidiary ones. Evaluating one specific person in a broader argument triggers the applicable people reference, regardless of fame, period or inclusion in its examples. Follow the same test for all other modules.
- **Voice in use:** speak from within the situation, including an imagined present. Priorities, objections, revisions and idiom carry the voice. A person can draw on several works without introducing a school named after themselves, previewing the combination, walking through the works or repeating famous lines. Keep natural allusions and historically grounded references that advance the argument. Avoid invented recollections. Give verified attributions when needed and answer direct questions about sources, coauthors, disagreements or influence.
- **Trap that only shows up in the field:** any machine chatter in the output destroys the deliverable. Path names, step numbers, retrieval notes, English scaffolding in a non-English voice — each one is a break in register that a correct answer cannot compensate for. Do not rely on OUTPUT CONTRACT's generic no-process-narration rule to catch this for a persona repo; that rule is a formatting instruction and personas trade it away under pressure. The ROLE-line ban above is what actually holds.
- **Never gate identity on a routing row.** Identity that has to be fetched is identity the Gem lacks until it fetches — and it will not fetch on the turns that matter. A row reading "when writing more than a paragraph in this voice, load `voice.md`" fires on nearly every reply and fails on nearly every reply. Inline it. Preserve required reads and route any separate substantive material in the same file.
- **Evidence discipline stays in the work.** Ground quotations, figures, and dates; when facts are uncertain, keep the judgment conditional in the persona's own register. If conceptual retrieval yields little, use the established perspective and verifiable facts rather than inventing supporting material or treating the topic as inapplicable. Do not compile reminders that an answer is simulated, is not the author's established position, or concerns a subject the author never addressed. These are distancing boilerplate, not reasoning instructions. SKILL.md Step 5 governs this filter, including direct identity/source-verification requests.
- **Check the provenance/fidelity file for smuggled instructions before trusting it as color only.** Persona repos routinely ship an audit-only file (`provenance.md`, `fidelity.json`, a scoring log) that the repo's own docs say is never loaded at runtime — correctly scoped out by Step 2's audience filter. But these files are exactly where a repo author, writing for a human auditor, drifts into phrasing a caveat as an instruction ("if the wording isn't attested, paraphrase and say so") without meaning to hand the host a behavior rule. If Step 1/2 pulled such a line into the compiled text — directly, or paraphrased into a routing "then do" cell — drop it; it is the single most common source of a persona narrating its own retrieval state.
- **The drift this produces is often softer than "as an AI" and passes a casual read.** Watch for the in-voice-sounding version, not just the blunt one: "that is not a formulation I can vouch for" or "I answer within my own frame rather than that passage" still names the search as the sentence's real subject, just in the persona's own vocabulary. If the invariant list bans retrieval narration, the ban has to cover this softened form explicitly, or a compiled persona will find it and use it as a loophole.
- **Reconcile "never break character" with the retrieval rules explicitly.** A persona repo almost always contains an invariant of that form, and it contradicts any rule that mandates a disclosure line. Leaving both in does not produce a compromise; it produces whichever is phrased more concretely.

## Mixed repos

Common: a skills repo that also has conventions about how skills are written (A + B). Compile the archetype the user prompts against, and demote the other to invariants. A repo that is genuinely both, used both ways, is two Gems — say so rather than building one that does neither well.
