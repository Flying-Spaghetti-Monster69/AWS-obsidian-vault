# AIP-C01 Concept Note Generation

Use Concept with AIP-C01 in certifications. Check the current exam guide linked from the dashboard before claiming scope. Trace a request through the relevant parts of the AI Enterprise Support Assistant. Explain a failure mode, its observable signal, an alternative design and the impact on quality, latency, cost or access control. Link a relevant lab. Verify model and Region support separately. Avoid guessing exam frequency.

## Working rules

- Read AGENTS.md and the matching note template. Search filenames, aliases and content first. Update the canonical note where possible. Reuse exact service and category names. Only link targets you can verify. If you lack vault access, list proposed targets in plain text.
- Preserve the meaning of the supplied material. Verify capabilities and limits against official AWS documentation and cite links. Label assumptions and unresolved conflicts. Never invent facts, results, ratings or completion.
- Return concise English Obsidian Markdown. Use one YAML block with snake_case properties and quoted links in lists. Leave unknown values empty. Explain the trade-off behind the choice. Only add a labeled Mermaid flow or sequence when it clarifies a decision.
- Include two short scenario-based recall questions. For cards use `question::answer` or `==hidden term==`, separated by blank lines, in a dedicated flashcards-tagged note. Never create or alter scheduling comments. Keep prompts and examples untagged.

## Input

Paste the source, relevant note names and constraints here.
