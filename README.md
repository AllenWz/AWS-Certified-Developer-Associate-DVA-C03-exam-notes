# AWS Certified Developer – Associate (DVA-C03) Exam Notes

A practical guide to using this Obsidian vault to learn AWS developer concepts, build connected reference notes, practise exam-style questions, and track hands-on labs.

> [!important] Exam-version notice
> **DVA-C03 is the current exam version from December 1, 2026.** DVA-C02 was retired after November 30, 2026. This repository currently contains several folder names that still use the DVA-C02 domain weights and terminology. Use the DVA-C03 exam guide as the source of truth when studying and when adding new notes. See [the official DVA-C02 vs DVA-C03 comparison](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/dva-03-comparison.html).

## 1. What this vault is for

Use this repository as a connected learning system, not simply as a collection of copied AWS definitions.

For each service or important concept, aim to:

1. Understand what problem the service solves and when to choose it.
2. Learn the small set of mechanics, limits, and behaviours that drive most design decisions.
3. Connect it to related AWS services and common application architectures.
4. Practise recalling the facts through exam-style flashcards.
5. Apply the concept in a small AWS CLI, SDK, or console lab.
6. Review weak areas and update the note when AWS documentation changes.

The notes are study aids. Always verify changing service limits, features, and exam scope against official AWS documentation.

## 2. Open the vault in Obsidian

### Option A — Download the repository

1. Open the [GitHub repository](https://github.com/AllenWz/AWS-Certified-Developer-Associate-DVA-C03-exam-notes).
2. Select **Code → Download ZIP**.
3. Extract the ZIP file to a folder on your computer.
4. Open Obsidian.
5. Choose **Open folder as vault** and select the extracted repository folder.

### Option B — Clone with Git

Install Git, open a terminal, and run:

```bash
git clone https://github.com/AllenWz/AWS-Certified-Developer-Associate-DVA-C03-exam-notes.git
cd AWS-Certified-Developer-Associate-DVA-C03-exam-notes
```

Then open the cloned folder in Obsidian using **Open folder as vault**.

To update your local copy later:

```bash
git pull
```

If you make your own changes and want to keep them in your own GitHub copy, commit and push them from your fork. Do not push personal credentials, AWS account identifiers, access keys, or other secrets into the repository.

### First launch checklist

- [ ] Open the repository root as the vault (not an individual subfolder).
- [ ] Allow Obsidian to load the vault settings, if prompted.
- [ ] Check **Settings → Files and links** and enable automatic internal-link updates when renaming files, if that suits your workflow.
- [ ] Check **Settings → Core plugins** and enable Templates if you intend to insert note templates.
- [ ] Review **Settings → Community plugins** before enabling or installing any plugin. Do not assume a flashcard plugin is installed just because a note contains flashcard syntax.
- [ ] Open `00-MOCs` and use its Maps of Content (MOCs) as the starting point for navigation.

The repository contains a `.obsidian` folder for vault configuration. Obsidian settings and installed-plugin availability can differ across devices, so review the settings on first launch.

## 3. Repository map

The current repository landing page shows this top-level structure:

| Folder | Intended purpose | How to use it |
|---|---|---|
| `.obsidian/` | Obsidian vault configuration | Keep vault preferences and configuration here. Be careful when changing or sharing settings. |
| `00-MOCs/` | Maps of Content | Start here. Use MOCs as indexes linking to service notes, concepts, and revision material. |
| `01-Development-with-AWS-Services-32pct/` | Development service notes | Use for application development, AWS service APIs/SDKs, event-driven integration, data stores, and application code. |
| `02-Security-26pct/` | Security notes | Use for IAM, credentials, encryption, secrets, identity, and application/data security. |
| `03-Deployment-24pct/` | Deployment notes | Use for CI/CD, packaging, infrastructure as code, testing, and deployment strategies. |
| `04-Troubleshooting-and-Optimization-18pct/` | Troubleshooting and optimization notes | Use for logs, metrics, tracing, debugging, performance, and cost optimization. |
| `AWS-DVA-C02/` | Legacy DVA-C02 material | Treat as archived or historical material. Re-check every topic against the DVA-C03 guide before relying on it. |
| `Templates/` | Reusable note templates | Check here before creating a new note. Reuse the established structure where possible. |

> [!warning] The folder percentages are legacy labels
> The current names `32pct`, `24pct`, and `18pct`, and the label `Deployment`, correspond to the previous DVA-C02 blueprint. They are **not** the DVA-C03 weights. The current DVA-C03 domains are listed below. Keep the existing paths for now if renaming might break links; update MOC headings and study tracking to the current blueprint. A later folder rename can be done as a deliberate migration after checking internal links.

### Current DVA-C03 domain weights

| DVA-C03 domain | Weight | Suggested focus |
|---|---:|---|
| Domain 1: Development with AWS Services | 30% | AWS SDKs and APIs, application integration, Lambda, data stores, and application development. |
| Domain 2: Security | 26% | IAM, credentials, encryption, secrets, identity, and securing AI service integrations. |
| Domain 3: Testing and Deployment | 22% | Testing, packaging, CI/CD, infrastructure as code, and deployment strategies. |
| Domain 4: Troubleshooting and Optimization | 22% | Logs, metrics, tracing, debugging, performance, and optimization. |

The domain weights apply to scored exam content. Consult the [official DVA-C03 exam guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/) for the complete task statements, in-scope services, and current details.

## 4. Recommended navigation workflow

### Start from a Map of Content

1. Open `00-MOCs/`.
2. Open the MOC that matches the domain or subject you want to study.
3. Follow its links to a service note or concept note.
4. From that note, follow links to related services, architecture patterns, security features, and labs.
5. When you create a new note, add a link to the relevant MOC so the note is discoverable.

A MOC is an index and learning path; it should contain short descriptions and links rather than duplicate the full contents of every service note.

### Use Obsidian links

Link notes with wikilinks:

```markdown
See also: [[AWS Lambda]], [[Amazon DynamoDB]], and [[Amazon EventBridge]].
```

Link to a specific section when useful:

```markdown
Review the [[AWS Lambda#Event source mappings|Lambda event source mapping behaviour]].
```

Prefer linking to an existing note over copying the same explanation into multiple files. If a note does not exist yet, add it to a future-study list in the relevant MOC.

## 5. How to create or update a service note

Before creating a new note:

1. Search the vault for the service name and common abbreviations to avoid duplicates.
2. Check `Templates/` for an existing template.
3. Put the note in the appropriate domain folder. If a service is relevant to multiple domains, keep one primary note and link it from the other MOCs.
4. Use a clear, stable filename, such as `Amazon DynamoDB.md` or `DynamoDB Streams.md`.
5. Add the note to the relevant MOC.

### Recommended service-note structure

Use the service-note template already maintained in `Templates/` when available. The preferred learning structure is:

- **YAML frontmatter** — tags, domain, learning status, and review date.
- **Service Overview** — what it is, the problem it solves, and typical use cases.
- **Mermaid diagram** — a small `graph LR` or `graph TD` showing producers, the service, and consumers.
- **Feynman explanation** — a one-sentence definition and a plain-language analogy.
- **80/20 Core Mechanics** — the essential operating model and behaviours.
- **Hard Limits** — quotas, retention windows, payload limits, timeouts, concurrency, and other exam-eliminator numbers.
- **Integrations & Security** — upstream/downstream services, IAM permissions, resource policies, encryption, and network access.
- **Exam Tellers & Distractors** — keywords that indicate the service and common confusions with alternatives.
- **Spaced Repetition Flashcards** — usually 5–8 scenario-based questions with explanations.
- **Practical Lab Log** — a small CLI, SDK, or console task and its goal.
- **Summary** — when to choose the service and when another service is more appropriate.

### Frontmatter conventions

For new notes targeting the current exam, use the DVA-C03 tag rather than the retired DVA-C02 tag. Adapt the domain value to the note's primary domain.

```yaml
---
tags:
  - aws/dva-c03
  - aws/service
  - flashcard
domain: "Domain 1: Development with AWS Services"
status: "Learning"
last_reviewed: YYYY-MM-DD
---
```

Use a consistent status vocabulary, for example:

- `Learning` — first pass; important gaps remain.
- `Review` — understood, but needs more recall practice.
- `Confident` — can explain the concept and solve unfamiliar scenarios.

Update `last_reviewed` whenever you complete a meaningful review. Do not use a past exam tag for new notes just because the current directory name still contains an old percentage.

### Technical accuracy checklist

Before marking a service note as complete, check that:

- [ ] The service description and feature names match current AWS documentation.
- [ ] Quotas are identified as default quotas, adjustable quotas, or hard limits where applicable.
- [ ] Region-specific differences are called out when relevant.
- [ ] Delivery semantics, ordering guarantees, retries, and failure handling are accurate.
- [ ] IAM roles, resource policies, encryption, and network requirements are distinguished correctly.
- [ ] Similar services are compared only on the specific decision criteria that matter.
- [ ] Each exam-style question has one defensible answer (or explicitly says how many answers to select).
- [ ] The note contains links to official AWS documentation.

## 6. Flashcards and spaced repetition

The service-note format uses a `::` separator to distinguish the prompt from the answer. A typical card looks like this:

```markdown
Which DynamoDB Streams view type returns both the old and new item images? A. KEYS_ONLY B. NEW_IMAGE C. OLD_IMAGE D. NEW_AND_OLD_IMAGES :: **D — NEW_AND_OLD_IMAGES**. It returns the item state before and after the modification.
```

The `#flashcards/aws/<service-slug>` tag is a categorization convention. The `::` syntax is not, by itself, a guarantee that Obsidian's core app will schedule reviews. To study cards inside Obsidian, check whether a compatible spaced-repetition/flashcard community plugin is configured and whether it supports the syntax used in your notes. If no compatible plugin is enabled, the cards remain readable Markdown and can still be reviewed manually.

### Flashcard quality rules

- Test one important distinction per card.
- Prefer short scenarios over isolated definition questions.
- Include plausible distractors when practising multiple choice.
- Explain why the correct answer is right and why the tempting alternative is wrong.
- Include exact limits only when verified against current documentation.
- Do not turn an entire paragraph into one card.

### Review loop

1. Answer before revealing the explanation.
2. Mark the concept as strong or weak.
3. Revisit missed cards sooner than cards answered confidently.
4. Update the main note when a mistake reveals a missing explanation.
5. Re-test the concept using a different scenario, not by memorizing the original wording.

## 7. Practical labs

Use the **Practical Lab Log** section to convert reading into hands-on experience. Keep each lab small and tied to one learning objective.

A useful lab record includes:

- **Goal:** what behaviour or configuration you want to verify.
- **Prerequisites:** AWS region, services, permissions, and resources required.
- **Steps:** console actions or CLI/SDK commands.
- **Expected result:** what should happen if the configuration is correct.
- **Observed result:** what actually happened.
- **Cleanup:** how to remove resources and avoid ongoing charges.
- **Takeaway:** what the lab taught you that could appear in an exam scenario.

> [!danger] AWS cost and credential safety
> Use a dedicated learning environment, least-privilege permissions, and budget alerts. Never commit access keys, secret values, private certificates, or account-specific sensitive information. Delete billable resources after labs and verify that no resources remain running.

## 8. A repeatable 60-minute study session

| Time | Activity | Expected outcome |
|---:|---|---|
| 10 min | Recall yesterday's topic without looking at the note | Identify what you can explain from memory. |
| 20 min | Study one service or one clearly bounded concept | Understand the service's purpose and core mechanics. |
| 15 min | Complete a small lab or trace a realistic architecture scenario | Connect the theory to actual AWS behaviour. |
| 10 min | Answer flashcards or 3–5 exam-style questions | Practise retrieval and decision-making. |
| 5 min | Update the note, MOC, status, and review date | Keep the vault organized and identify the next topic. |

Do not try to finish a whole AWS service in one session. Split large services into focused topics, such as DynamoDB data modelling, DynamoDB Streams, conditional writes, and global tables.

## 9. DVA-C03-specific study guidance

DVA-C03 retains the four-domain structure but changes the weights and introduces additional AI-related developer and security competencies. In particular, do not rely solely on legacy DVA-C02 notes for the current exam.

When reviewing or migrating older notes:

- Re-check the domain and task mapping against the current exam guide.
- Re-check technologies and services against the current in-scope list.
- Add current AI-assisted development workflows where relevant, including code generation/review, testing, troubleshooting, and optimization with AWS AI tools.
- Study AI service integration security, including access management, privacy controls, input/output filtering, sensitive-data protection, and protections against prompt injection or manipulation.
- Recognize that some topics moved between domains. For example, unit testing with AWS SAM is now in Testing and Deployment, while Lambda performance tuning is now in Troubleshooting and Optimization.

Use the official [DVA-C02 vs DVA-C03 comparison](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/dva-03-comparison.html) to identify additions, removals, and recategorizations.

## 10. Suggested maintenance routine

### After each study session

- Add new notes to the relevant MOC.
- Add links to related services and concepts.
- Update the note's `status` and `last_reviewed` fields.
- Record lab results and cleanup resources.

### Once a week

- Review one MOC at a time and identify missing links.
- Revisit weak flashcards and incorrect mock-exam answers.
- Check whether any hard limits or service behaviours need re-verification.
- Move obsolete DVA-C02-only material to the legacy area or label it clearly.
- Back up or commit your changes if you use Git.

### When AWS changes a service

Do not silently overwrite old information. Update the affected section, record the date checked, and link to the relevant AWS documentation or What's New announcement. Where behaviour differs by region, API, or integration, state the condition explicitly.

## 11. Official references

- [AWS Certified Developer – Associate (DVA-C03) exam guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/)
- [Official DVA-C02 vs DVA-C03 comparison](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/dva-03-comparison.html)
- [AWS Documentation](https://docs.aws.amazon.com/)
- [AWS What's New](https://aws.amazon.com/new/)
- [Obsidian Help](https://help.obsidian.md/)

## 12. The core rule

**Learn → Explain → Link → Practise → Recall → Review.**

A note is useful when it helps you explain an AWS behaviour, choose the right service under realistic constraints, recognize an exam distractor, or implement and troubleshoot the feature. Keep the vault focused on those outcomes rather than collecting definitions without practising them.
