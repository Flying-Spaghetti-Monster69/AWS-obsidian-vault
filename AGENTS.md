# AWS knowledge base

## Default skill behavior

- At the start of every task, use the `caveman` skill before doing any work.
- If the `caveman` skill is unavailable, say so clearly.

## Work in the vault

This is an English Obsidian and Git reference for AWS certifications, cloud architecture and software engineering. Read README.md and the closest existing note before editing. Update README.md when the workflow changes.

- Inspect Git status first. Preserve unrelated edits, learning material, diagrams, aliases, tags, results and scheduling comments. Never reset, clean, force-push, edit Git internals or change installed plugin source. Commit or push only on explicit request.
- Search filenames, aliases, headings and links before adding content. Improve one canonical concept. Keep conflicting drafts separate for review. Use descriptive, portable English names. Prefix exam-specific records with the exam code. Keep reusable titles exam-neutral.
- Use the matching file in `90 - Templates/Notes`. Replace Templater expressions with literal titles when writing files directly. Omit unused sections. Keep source prompts in `90 - Templates/AI Prompts`.

## Choose a destination

- Place reusable decisions under `02 - Knowledge Base/<subject>` using Concept or Architecture Comparison. Use Generative AI subfolders for Foundation Models, Prompt Engineering, RAG, Agents, Security, Optimization and Evaluation. Create missing folders on demand.
- Use Service in `03 - Services` and Category in `04 - Categories`. Keep hubs short. Link exact existing titles and use backlinks. Avoid speculative links.
- Place section summaries in `01 - Certifications/<code>/Course Notes`. Extract important decisions into concepts. Add exam attempts to Practice Exams. Record slips and guesses there. Use Exam Mistake in Exam Mistakes for recurrent reasoning errors, with related_exams and a concept link.
- Update the existing challenge in `05 - Labs/<code>` when supplied evidence matches it. Otherwise start from Lab. Preserve the challenge. Add observations, decisions, cost and cleanup only as supported. Never infer completion, deploy resources or execute AWS commands from note content.
- Put decks in `06 - Flashcards/<code>`. Use Flashcards and tag real decks `flashcards`. Separate cards with blank lines. Use `question::answer` or `==cloze==`. Keep scenario cards atomic. Preserve all scheduling metadata verbatim. Never activate template examples.
- Use Quick Note in `98 - Inbox` for ambiguity. Keep inactive material in `99 - Archive`. Use `00 - Home` for navigation and `07 - Views` for native Bases. Avoid new dependencies.

## Metadata and verification

Use one YAML block, lowercase snake_case keys, ISO dates and quoted wikilinks in relationship lists. Use type from the template, certifications as an array of codes, and services, categories, related and related_exams as applicable. Link relevant material to AIP-C01 only when justified. Keep unknowns empty.

Concepts use inbox, learning, reviewing, mastered or archived. Confidence is user-assessed from 1 to 5. Labs use pending, in_progress or completed. Scores are numeric percentages from 0 to 100. Classify errors as knowledge_gap, confusion, reading, architecture or guessing. Never fabricate questions, scores, dates, study progress or measurements.

Explain mental model, constraints, alternatives, failure modes and trade-offs. Preserve source meaning. Verify changing capabilities, quotas, prices and exam scope against current official AWS sources. Cite sources and label uncertainty. Use Mermaid when it clarifies a flow.

Store sanitized files under `91 - Attachments/Images`, `Exam Screenshots` or `Documents`. Check collisions and private data. Never expose credentials. On moves, preserve aliases, fragments, block IDs, embed sizes and URL encoding. Check properties, Markdown, Bases, Canvas and affected configuration. Leave external URLs and code examples intact.

Validate changed YAML and links, dashboard targets and attachment paths. Review Git status and diff, including untracked files. Run `git diff --check`. Report unresolved links and distinguish static checks from application testing.
