# Youzi Skills 🍊

A collection of AI Agent Skills refined through real product work — covering PRD writing, recommendation strategy formalization, cross-document strategy review, frontend quality audits, and agent prompt design.

[中文版本 (README.md)](README.md)

---

## Why This Exists

When using AI daily for product specs, recommendation strategy alignment with algorithm engineers, and Vibe Coding frontend prototypes, long one-off prompts are hard to reuse and easy to drift across conversations.

This repository packages recurring working habits, output formats, review criteria, and acceptance checklists into modular Skills:

- Instead of vague personas ("act as a senior PM"), each Skill defines concrete inputs, decision boundaries, handoff formats, and verification rules.
- Every Skill comes from real product iteration. All personal project details, internal links, and proprietary business data have been removed from this public collection.

## Skills Overview

| Skill | Workflow Stage | What It Does |
|---|---|---|
| [`build-agent-prompts`](skills/build-agent-prompts/SKILL.md) | Agent Setup | Turns abstract role traits into task-grounded judgment criteria, workflows, handoffs, and acceptance standards |
| [`write-youzi-prd`](skills/write-youzi-prd/SKILL.md) | PRD Authoring | Writes structured Chinese PRDs using page/module rule tables, switching cleanly between regular and dense-branch formats |
| [`formalize-recommendation-strategy`](skills/formalize-recommendation-strategy/SKILL.md) | Strategy Formalization | Translates natural-language recommendation rules into aligned definitions, data checks, formulas, features, SQL/Python pseudocode, and A/B test plans |
| [`review-recommendation-strategy`](skills/review-recommendation-strategy/SKILL.md) | Strategy Cross-Review | Audits a formalized algorithm spec against the original product strategy from a user/product lens, producing plain-language translations, findings, and a decision list |
| [`ux-writer`](skills/ux-writer/SKILL.md) | UI Copy & UX Writing | Four-stage UX Writer workflow (strategy → per-screen info hierarchy → write → review) to remove AI filler and narration from UI copy |
| [`review-frontend-production`](skills/review-frontend-production/SKILL.md) | Frontend QA & Audit | Runs quick health checks or full page-by-page, component-by-component audits on AI-generated/prototype frontends with Python stdlib ledger scripts |

## What Each Skill Solves

- **`build-agent-prompts`**: Replaces generic role prompts with observable behaviors, explicit dependencies, and copy-ready prompt blocks grounded in Altitude, Depth, and Range.
- **`write-youzi-prd`**: Keeps UI display logic and interaction logic clearly separated (`Prototype & UI Notes | Module | Display Logic | Interaction Logic`), and splits dense branches/copy into dedicated lookup tables without cluttering a single cell.
- **`formalize-recommendation-strategy`**: Bridges the gap between product intent and engineering implementation across six structured sections, routing undecided parameters to an explicit product decision checklist instead of silently inventing defaults.
- **`review-recommendation-strategy`**: Helps PMs catch silent drift in ranking formulas, missing-value defaults, and eligibility thresholds before engineering starts, with side-by-side citations to both documents.
- **`ux-writer`**: Fixes the structural root causes of AI-written UI copy (narration, button sentences, PPT-like empty states, generic errors) by defining a concise copy strategy card and per-screen information hierarchy before editing any text.
- **`review-frontend-production`**: Catches real UI, state, accessibility, and delivery issues in Vibe-Coded frontends. Supports both `quick` triage and `full` ledger-backed audits, bundled with zero-dependency Python 3 discovery and ledger validation scripts.

## Recommended Workflow 🍊

Here is the end-to-end workflow these Skills support, separating Skill-assisted stages from human or coding-tool stages:

```text
Product Idea (Human)
  ↓
PRD Authoring (Skill: write-youzi-prd)
  ↓
Recommendation Strategy Formalization (Skill: formalize-recommendation-strategy)
  ↓
Cross-Document Strategy Review (Skill: review-recommendation-strategy)
  ↓
AI-Assisted Implementation (Human + Coding Agent / IDE; UI copy via Skill: ux-writer)
  ↓
Frontend Quality Audit (Skill: review-frontend-production)
```

Use `build-agent-prompts` at any point when you need to design or refine a reusable working prompt for a new task.

See [docs/workflow.md](docs/workflow.md) and [examples/workflow-demo.md](examples/workflow-demo.md) for a fictional end-to-end walkthrough.

## Quick Installation

Clone the repository and copy the Skills you need into your local Agent skills directory:

```bash
git clone https://github.com/Uz912/youzi-skills.git
cd youzi-skills

# Install all 6 Skills into Codex local skills directory
cp -R skills/* ~/.codex/skills/

# Or install a single Skill
cp -R skills/write-youzi-prd ~/.codex/skills/
```

For other Agent tools that load local `SKILL.md` directories, copy the folders to that tool's skills directory.

### Optional Local Self-Check

`review-frontend-production` includes Python 3 standard-library tests (no external packages required):

```bash
cd skills/review-frontend-production
python3 -B -m unittest discover -s tests -v
python3 -B scripts/audit_ledger.py check examples/source-only/audit.json --require-plan
```

## Tool Compatibility

- **Verified**: Local Codex skills loading (`~/.codex/skills/<skill-name>/SKILL.md`), plus macOS + Python 3 execution for `review-frontend-production` unit tests and fixture ledger checks.
- **Format-compatible (not individually tested across all platforms)**: Each Skill follows the standard `SKILL.md` (with YAML frontmatter) directory layout and optional `references/` / `scripts/` / `assets/` folders. No guarantee is claimed for untested platforms.

## Roadmap

- Refine edge cases and add fictional before/after examples based on ongoing real-world use across the 6 Skills.

## Contributing

Issues and constructive feedback are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before submitting.

## License

Released under the [MIT License](LICENSE).

## Author

**Youzi (柚子)** 🍊 — Product Manager working across product design, algorithm strategy collaboration, and independent AI-assisted building.  
GitHub: [@Uz912](https://github.com/Uz912)
