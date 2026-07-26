# Shanghai Plant Guide

Source-backed Codex skills for creating reliable scientific and child-friendly guides to plants commonly encountered in Shanghai.

Given a plant name, the skills resolve the intended taxon, collect evidence, describe only the locked species, and keep uncertainty visible. The workflow is designed for family education, publishing, and picture-book production where factual traceability matters.

## What is included

| Skill | Use it when you need |
| --- | --- |
| [`shanghai-plant-guide`](shanghai-plant-guide/) | A source-audited scientific dossier |
| [`shanghai-plant-guide-kids`](shanghai-plant-guide-kids/) | A fixed-format rewrite for children aged 5–8 |
| [`shanghai-plant-guide-series`](shanghai-plant-guide-series/) | Both outputs in the required order |

The series skill runs the scientific stage first and then rewrites only from that completed dossier. It does not replace the two component skills.

## Install for Codex

Clone the repository, then make the skill directories available to Codex either as project-level skills or in your personal skills directory:

```text
shanghai-plant-guide/
├── shanghai-plant-guide/
├── shanghai-plant-guide-kids/
└── shanghai-plant-guide-series/
```

For a project-level setup, keep this repository in the project and expose the three directories under `.codex/skills/`. For a personal setup, copy the three directories into `~/.codex/skills/`.

No Python, Node.js, database, or API key is required by this repository. Source research happens at run time through the browsing tools available to Codex.

## Use it

For a scientific dossier:

> Use `shanghai-plant-guide` to create a source-backed dossier for 桂花. Lock the Shanghai-default taxon first and include dual classification, morphology, safety, look-alikes, cultural notes, and uncertainty.

For both scientific and child-facing outputs:

> Use `shanghai-plant-guide-series` for 玉兰. Return the scientific dossier first, then rewrite only those verified facts for a child aged 5–8.

For a child-facing rewrite from an existing dossier:

> Use `shanghai-plant-guide-kids` to rewrite this scientific dossier for ages 5–8. Do not add facts, stories, or safety claims.

## Output contract

The scientific skill returns a fixed eleven-section dossier covering:

- taxon locking and Shanghai encounter context;
- Chinese, English, and Latin names with evidence levels;
- traditional Chinese-flora and modern-system classification;
- species-locked morphology, including flowering and fruiting periods when documented;
- named look-alikes with one-step visible differences;
- conservative safety guidance;
- folklore, poetry, and cultural associations with attribution;
- evidence, uncertainty, and major sources.

The kids skill returns this fixed structure:

1. name origins;
2. what the plant looks like;
3. how to distinguish similar plants;
4. outdoor observation safety.

Every child-facing statement must be traceable to the scientific dossier. Unsupported details are omitted rather than filled in.

## Evidence and safety principles

- Lock the intended Shanghai-relevant taxon before describing the plant.
- Prefer authoritative floras, botanical databases, institutional sources, and local official sources.
- Keep species traits separate from genus-level, cultivar-level, and horticultural generalizations.
- Show traditional and modern classification tracks when they differ.
- Label name origins, folklore, poetry, and lower-tier evidence by strength and type.
- Never infer edibility or safety from appearance, common use, or missing evidence.
- Preserve uncertainty when rewriting for children.

See the detailed [source policy](shanghai-plant-guide/references/source-policy.md), [scientific template](shanghai-plant-guide/references/science-sheet-template.md), and [children's output template](shanghai-plant-guide-kids/references/output-template.md) for the full rules.

## Examples

The [`examples/`](examples/) directory contains complete paired outputs for:

- [玉兰](examples/yulan.md)
- [桂花](examples/guihua.md)
- [构树](examples/gou-shu.md)

Use these examples to review the expected level of evidence, the fixed section structure, and the relationship between the scientific dossier and child-facing rewrite.

## Picture-book handoff

When this workflow feeds `family-plant-picturebook-generator`, preserve both outputs in the receiving project:

```text
output/<plant-slug>/source/
├── scientific-dossier.md
└── child-guide.md
```

Use a stable lowercase slug such as `yulan`, `guihua`, or `gou-shu`. Keep these source files with the downstream picture-book specifications, final pages, and QA report; do not write them into this repository's `examples/` directory.

## Repository layout

```text
.
├── README.md
├── LICENSE
├── examples/
├── shanghai-plant-guide/
│   ├── SKILL.md
│   ├── agents/openai.yaml
│   └── references/
├── shanghai-plant-guide-kids/
│   └── references/
└── shanghai-plant-guide-series/
    └── SKILL.md
```

## Contributing

When changing a skill, update its `SKILL.md` and any linked reference template together. Check that the output headings, source policy, evidence labels, and two-stage ordering still agree. Review the final diff for unsupported claims, duplicated taxonomy, and accidental safety overstatement.

## License

This project is licensed under the [MIT License](LICENSE).
