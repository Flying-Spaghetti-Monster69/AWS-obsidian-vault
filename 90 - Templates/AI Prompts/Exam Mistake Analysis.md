# Exam Mistake Analysis

Use the provided scenario, options, chosen answer and explanation. Separate what the learner said from your diagnosis. Identify the decisive requirement, test each option against it and classify the error as knowledge_gap, confusion, reading, architecture or guessing. Return a single exam row for a slip. For recurring reasoning errors use Exam Mistake with related_exams, one corrective action and a concept link. Never infer a score, attempt or guess.

## Working rules

- Read AGENTS.md and the matching note template. Search filenames, aliases and content first. Update the canonical note where possible. Reuse exact service and category names. Only link targets you can verify. If you lack vault access, list proposed targets in plain text.
- Preserve the meaning of the supplied material. Verify capabilities and limits against official AWS documentation and cite links. Label assumptions and unresolved conflicts. Never invent facts, results, ratings or completion.
- Return concise English Obsidian Markdown. Use one YAML block with snake_case properties and quoted links in lists. Leave unknown values empty. Explain the trade-off behind the choice. Only add a labeled Mermaid flow or sequence when it clarifies a decision.
- Include two short scenario-based recall questions. For cards use `question::answer` or `==hidden term==`, separated by blank lines, in a dedicated flashcards-tagged note. Never create or alter scheduling comments. Keep prompts and examples untagged.

## Input

Paste the source, relevant note names and constraints here.
