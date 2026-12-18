# AWS Knowledge Base

## Add a note in 60 seconds

1. Pick a folder below. Unsure? Use **98 - Inbox**.
2. Right-click the folder in Obsidian and choose **New note**. Name it after the question or decision.
3. Open the command palette and run **Templater: Open insert template modal**. Choose the template below.
4. Write the key idea from memory. Skip empty sections.
5. Type `[[` and select an existing service or concept.

[Open the AWS Dashboard](00%20-%20Home/AWS%20Dashboard.md) · [Continue AIP-C01](01%20-%20Certifications/AIP-C01/AIP-C01%20Dashboard.md) · [Study plan](01%20-%20Certifications/AIP-C01/AIP-C01%20Study%20Plan.md)

## Where does my note go?

These study folders point to AIP-C01. For another exam, use its certification code in the same place. Folder links work on GitHub. In Obsidian, use the file explorer or the dashboard.

| I want to… | Folder or file | Template |
| --- | --- | --- |
| Capture an idea | [98 - Inbox](98%20-%20Inbox/) | Quick Note |
| Summarize a lesson | [Course Notes](01%20-%20Certifications/AIP-C01/Course%20Notes/) | Course Notes |
| Explain a reusable idea | [02 - Knowledge Base](02%20-%20Knowledge%20Base/) → topic | Concept |
| Compare alternatives | [02 - Knowledge Base](02%20-%20Knowledge%20Base/) → topic | Architecture Comparison |
| Index a service | [03 - Services](03%20-%20Services/) | Service |
| Connect a requirement | [04 - Categories](04%20-%20Categories/) | Category |
| Run a lab | [05 - Labs](05%20-%20Labs/AIP-C01/) | Lab |
| Record an attempt | [Practice Exams](01%20-%20Certifications/AIP-C01/Practice%20Exams/) | Practice Exam |
| Explain a recurring error | [Exam Mistakes](01%20-%20Certifications/AIP-C01/Exam%20Mistakes/) | Exam Mistake |
| Memorize a distinction | [06 - Flashcards](06%20-%20Flashcards/AIP-C01/) | Flashcards |
| Store a screenshot | [Images](91%20-%20Attachments/Images/) or [Exam Screenshots](91%20-%20Attachments/Exam%20Screenshots/) | None |

## How to take course notes

Finish a section, pause and close the slides. Recall the three ideas that matter. Write what you would choose, why and where it stops working. Link an existing explanation. Create a concept only when the decision will help with another problem. Turn a stubborn detail into a card.

Skip introductions, repeated demos and slide transcripts. Preserve a source link when a limit or feature might change.

## Course notes vs Knowledge Base vs flashcards

One example follows a Bedrock retrieval-augmented generation (RAG) lesson. These are illustrations, not recorded study results.

| Place | Example entry |
| --- | --- |
| Course Notes | “Chunk boundaries affect which context reaches the model. Revisit the policy example.” |
| Concept | “Compare small and large chunks on citation precision, missing context and input length.” |
| Exam mistake | “If I picked a new model before checking the retrieved text, I missed the evidence gap.” |
| Flashcard | “The answer misses an exception in the next paragraph. What should I inspect first? → Retrieved passages and chunk boundaries.” |
| Lab observation | “For the same query, record whether each configuration retrieves both the rule and the exception.” |

Keep the comparison in one place. Link to it from the lesson, attempt, card source and [RAG lab](05%20-%20Labs/AIP-C01/02%20-%20RAG%20and%20Knowledge%20Bases.md).

## How to create a note in Obsidian

1. Search the topic first. Check aliases and nearby names. Open the existing note if it answers the same question.
2. Create and name an empty note in the chosen folder. The general **New note** command defaults to Inbox.
3. Place the cursor at the top. Open the command palette from the ribbon and run **Templater: Open insert template modal**. Select a [note template](90%20-%20Templates/Notes/). Templater fills the title. Automatic insertion is off.
4. In **Properties**, add `AIP-C01` to `certifications` when relevant. Add `[[Amazon Bedrock]]` as one item in `services`. In the body, type `[[`, search for a note and select it from suggestions.
5. Set `confidence` only after testing yourself. Paste a screenshot into the editor. Rename it in Obsidian and move exam captures to **Exam Screenshots**. Check the embed in Reading view.
6. Open the bookmarked [dashboard](00%20-%20Home/AWS%20Dashboard.md). Concepts appear in **Concepts** after moving into the Knowledge Base. A blank rating appears under **Rate a concept**. For certification material choose the corresponding progress view.

No shortcut is required. On Linux, **Ctrl+Alt+N** inserts the existing Relationships Format snippet only. Use it for older notes. Avoid adding a second properties block.

### Make a review card

Use **Flashcards**, write one card per paragraph, then add `flashcards` to the note’s **tags** property. The installed Spaced Repetition plugin uses that tag. Keep examples and ordinary highlighted notes untagged.

```text
What should a grounded answer let a reviewer inspect?::The supporting source passage.
```

For a cloze, surround the missing phrase with `==` on each side. For comparisons and decisions, put the requirement in the question and the reason in the answer. Keep review comments with their cards.

## Naming conventions

Use **Amazon RDS Proxy**, **RAG vs Fine-Tuning**, **Semantic vs Hybrid Search** or **Amazon SQS Visibility Timeout**. Avoid **Untitled**, **Notes 2**, **Important**, **AWS Stuff** and **New Document**.

Prefix exam-specific files, for example `AIP-C01 - Udemy - Practice Exam 01.md`. Keep reusable topics independent of exams. Prefer words, spaces and hyphens. Avoid slashes, colons, question marks, quotes, brackets and trailing dots.

## Properties cheat sheet

Use the template defaults. Leave unknown fields blank. A concept can serve several exams.

```yaml
---
type: concept
certifications: [AIP-C01]
services: ["[[Amazon Bedrock]]"]
categories: []
status: learning
confidence:
---
```

| Property | When to use it |
| --- | --- |
| `type` | Template-supplied note kind. Views use it. |
| `certifications` | List of applicable exam codes. Required for AIP-C01 progress. |
| `services`, `categories` | Optional lists of links to services and requirements. |
| `status` | Knowledge moves from inbox to learning, reviewing, mastered or archived. Labs use pending, in_progress or completed. |
| `confidence` | Optional number for a concept. Blank means unassessed. |
| `related`, `related_exams` | Optional lists of linked concepts and attempts. |
| `score` | Practice percentage as a number from 0 to 100, without a percent sign. |
| `error_type` | Pick `knowledge_gap`, `confusion`, `reading`, `architecture` or `guessing`. |

**Confidence** · 1 — I don’t understand it yet. 2 — I know the theory. 3 — I can explain it unaided. 4 — I can apply it. 5 — I can defend the trade-offs.

## How to review practice exams

1. Save one note per attempt. Enter the actual score, date and provider when known.
2. Record wrong answers and correct guesses separately. Identify the cause and missed requirement.
3. Link the relevant concept. Improve it or create one if the gap is reusable.
4. Add a card for a recall gap. Review **Weak Topics** before trying again.

For example, if you overlooked “private connectivity,” log one line with `reading` and link `[[VPC Endpoints (Gateway vs Interface)]]`. If you repeatedly confuse the alternatives, create an **Exam Mistake**, link the attempt and explain which constraint changes the decision.

## Relationships and links

Service hubs collect work about one AWS service. Categories connect decisions across services. The **Linked Notes** table fills itself from incoming links. Open **Backlinks** for more context.

| Purpose | Working Obsidian syntax |
| --- | --- |
| Service | `[[Amazon SQS]]` |
| Reuse a concept | `See [[Buffering vs Throttling\|traffic control options]].` |
| Requirement | `[[Decoupling Systems]]` |
| Attempt | `[[SAA-C03 - Udemy - Maarek - Practice Exam 03]]` |
| Image | `![[SQS Backlog per Instance.png\|400]]` |

## Weekly maintenance · 10–15 minutes

- [ ] Process Inbox, rename drafts and search for overlapping concepts.
- [ ] Review weak topics, test recall and update confidence.
- [ ] Review due cards and check new image embeds.
- [ ] Inspect Git changes for sensitive material, then commit the intended files.

## Repository map

```text
00 - Home             Start here for navigation and the roadmap.
01 - Certifications   Keep study plans, course notes, attempts and errors by exam.
02 - Knowledge Base   Keep reusable explanations by technical subject.
03 - Services         Find notes through AWS service backlinks.
04 - Categories       Connect requirements such as latency and cost.
05 - Labs             Record challenges, evidence and cleanup.
06 - Flashcards       Keep recall decks by certification.
07 - Views            Open native Bases for filtered lists.
90 - Templates        Find reusable note formats and AI prompts.
91 - Attachments      Store images, exam screenshots and documents.
98 - Inbox            Capture unfinished ideas.
99 - Archive          Keep inactive reference material.
```

Create subject folders only when needed. For example, a new chunking comparison belongs under `02 - Knowledge Base/Generative AI/RAG/`.

## Golden rules

- Capture first. Organize later.
- Keep course notes short. Link one canonical explanation.
- Explain the trade-off and why a wrong choice failed.
- Use cards for recall. Update notes as understanding improves.
- Spend more time learning than organizing.
