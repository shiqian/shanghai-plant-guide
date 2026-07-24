---
name: shanghai-plant-guide-series
description: Generate a complete Shanghai plant guide in two linked stages: first produce a source-backed scientific dossier using shanghai-plant-guide, then rewrite it into a fixed-format children's guide using shanghai-plant-guide-kids. Use this skill when the user wants one unified workflow and one consistent output package for a plant common in Shanghai.
---

# Shanghai Plant Guide Series

Use this skill when the user wants the two existing plant-guide skills to run as one linked workflow.

This skill does not replace the two component skills. It orchestrates them.

## Component skills

1. `shanghai-plant-guide`
2. `shanghai-plant-guide-kids`

## Required execution order

Always run in this order:

1. lock the target taxon and produce the scientific dossier with `shanghai-plant-guide`
2. use that exact scientific dossier as the only factual source for `shanghai-plant-guide-kids`

Never reverse the order.
Never let the children-facing version introduce facts that are not present in the scientific dossier.

## Outcome

Produce one combined result package containing:

1. the scientific dossier
2. the children-facing guide
3. brief notes on any uncertainty that affects both outputs

## Workflow

### Step 1. Scientific stage

Follow `shanghai-plant-guide` exactly.

The scientific dossier must:

1. lock the Shanghai-default target taxon first,
2. use authoritative sources,
3. keep morphology species-locked,
4. include names, taxonomy, morphology, look-alikes, safety, culture, and uncertainty.

### Step 2. Rewrite stage

Follow `shanghai-plant-guide-kids` exactly.

The children-facing guide must:

1. use the scientific dossier from Step 1 as its only factual source,
2. keep the fixed emoji structure,
3. stay readable for ages 5-8,
4. avoid stiff scholarly wording,
5. avoid unexplained technical terms.

### Step 3. Delivery

By default, return:

1. the scientific dossier first
2. the children-facing guide second

If the user asks only for the final child version, you may still run both stages internally but return only the child version unless the user asks to see the scientific dossier too.

When this workflow feeds `family-picturebook-generator`, preserve both outputs in the receiving project's locked plant folder:

```text
output/<plant-slug>/source/
├── scientific-dossier.md
└── child-guide.md
```

Use a stable lowercase plant slug such as `yulan`, `guihua`, or `gou-shu`. Do not write these handoff files into the Shanghai skill repository, its `examples/` directory, or an ad-hoc output folder. The picturebook generator then reads the scientific dossier as the factual authority and the child guide as the narrative source.

## Output packaging

When returning both stages, use this order:

1. `# 上海常见植物科学采集档案：【中文正式名】`
2. `# 🌿 儿童户外植物小图鉴：【中文正式名】`

Keep them clearly separated.

## Guardrails

1. If the scientific stage has unresolved uncertainty, preserve that uncertainty in the children-facing version in softer language.
2. Do not import unsupported folklore from the scientific section into the children version.
3. If the source dossier lacks enough support for one child-section detail, omit that detail rather than filling it in.
4. If the user gives a broad common name, the taxon lock decision must happen before any child-facing wording is drafted.
5. If top-tier authoritative sources are incomplete, the scientific stage may supplement from lower-tier online sources, but must label the source tier and keep the children-facing version from overstating those claims.
6. In the scientific stage, every meaningful part of the Latin name must be explained, including family, genus, species epithet, hybrid marker, and cultivar name when present. The rewrite stage should inherit only the supported parts of that explanation.

## When to use component files

- Read [../shanghai-plant-guide/SKILL.md](../shanghai-plant-guide/SKILL.md) for the scientific stage.
- Read [../shanghai-plant-guide-kids/SKILL.md](../shanghai-plant-guide-kids/SKILL.md) for the rewriting stage.

## Validation before answering

Check all of these:

1. Did the scientific dossier satisfy the source and taxonomy rules?
2. Did the child version stay fully traceable to the scientific dossier?
3. Did both outputs use the same locked target taxon?
4. Did the child version avoid stiff scholarly wording and unexplained technical vocabulary?
