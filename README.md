# Shanghai Plant Guide

Source-backed Codex skills for creating scientific and child-friendly guides to plants commonly encountered in Shanghai.

## What this project does

This repository turns a plant name into a reliable, reusable guide. It locks the intended taxon first, separates traditional Chinese flora usage from modern classification, records morphology and safety conservatively, and keeps uncertainty visible.

It includes a linked workflow for producing both a scientific dossier and a child-friendly version without adding facts that are not supported by the dossier.

## Included skills

| Skill | Purpose |
| --- | --- |
| [`shanghai-plant-guide`](shanghai-plant-guide/) | Scientific, source-audited plant dossier |
| [`shanghai-plant-guide-kids`](shanghai-plant-guide-kids/) | Ages 5–8 rewrite from a completed dossier |
| [`shanghai-plant-guide-series`](shanghai-plant-guide-series/) | Runs both stages in the required order |

## Repository layout

```text
.
├── README.md
├── examples/
├── shanghai-plant-guide/
│   ├── SKILL.md
│   ├── agents/openai.yaml
│   └── references/
├── shanghai-plant-guide-kids/
│   ├── SKILL.md
│   └── references/
└── shanghai-plant-guide-series/
    └── SKILL.md
```

The skills are deliberately documentation-first: the visible structure is the workflow, templates, source policy, and validation rules rather than an opaque application layer.

## Picturebook handoff

When using `shanghai-plant-guide-series` before `family-picturebook-generator`, preserve the two outputs in the receiving picturebook project's locked output folder:

```text
output/<plant-slug>/source/
├── scientific-dossier.md
└── child-guide.md
```

This keeps the factual source, child-facing rewrite, picturebook specifications, final pages, and QA report together for one plant.

## Setup

1. Clone this repository.
2. Copy the three skill directories into your Codex skills directory, or expose this repository as a project-level skills folder.
3. Start with the scientific skill for a single plant, or invoke the series skill when you want both outputs.

No Python, Node.js, database, or API key is required by the repository itself. Source research happens at run time using the available browsing tools.

## Examples

The [`examples/`](examples/) directory contains complete, source-backed outputs for [玉兰](examples/yulan.md), [桂花](examples/guihua.md), and [构树](examples/gou-shu.md). Each file shows the scientific dossier first and the child-facing rewrite second.

## Example prompts

Scientific dossier:

> Use `shanghai-plant-guide` to create a source-backed dossier for 桂花. Lock the Shanghai-default taxon first and include dual classification, morphology, safety, look-alikes, cultural notes, and uncertainty.

Two-stage family guide:

> Use `shanghai-plant-guide-series` for 玉兰. Return the scientific dossier first, then rewrite only those verified facts for a child aged 5–8.

Expected outputs follow the fixed structures in the skill files, including `证据与不确定项` and clearly labeled source tiers.

## Design principles

- Lock the taxon before describing it.
- Prefer authoritative flora, institutional, and local official sources.
- Keep species morphology separate from genus-level generalizations.
- Treat safety conservatively; never infer edibility.
- Preserve uncertainty when rewriting for children.
- Keep the scientific and child-facing stages traceable to one another.

## Development checklist

When changing a skill, update its `SKILL.md` and the linked reference template together. Check that the output headings, source policy, and two-stage ordering still agree, then review the diff for unsupported claims or duplicated taxonomy.
