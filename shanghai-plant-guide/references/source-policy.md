# Source Policy

This skill is designed to reduce hallucination and overclaiming. Use the highest-quality source available and downgrade gracefully when needed.

## 1. Source ladder

### A. Core taxonomy and accepted names

Prefer, in order:

1. Flora of China
2. Chinese national or major botanical institute databases and floras
3. POWO, World Flora Online, or other major accepted-name databases
4. Peer-reviewed monographs or revision papers

Never rely on Wikipedia or similar crowd-edited encyclopedia pages as final authority for accepted names, synonymy, or classification placement.

Use these to confirm:

- accepted scientific name
- authorship when needed
- family and genus placement
- synonymy
- native/introduced status when explicitly stated

### B. Modern classification framework

Prefer:

1. APG IV for angiosperm family/order placement
2. Christenhusz-led modern higher-level syntheses when relevant for non-angiosperm or broad-system alignment
3. Recent major botanical databases that operationalize these systems

Use these to report modern placement. If a Chinese flora uses an older circumscription, present both.

### C. Chinese names and local usage

Prefer:

1. Flora of China Chinese name field if present
2. FRPS / Chinese botanical references
3. Shanghai botanical garden, major herbarium, or municipal greening references
4. Reputable local field guides

Use these to confirm:

- formal Chinese name
- common aliases
- Shanghai encounter context

### D. Morphology

Prefer formal floras and botanical monographs first. Use horticultural institution pages only to supplement observable traits for cultivated plants.

### E. Safety and edibility

Prefer:

1. poison center or medical toxicology references
2. official forestry, horticulture, or public health guidance
3. authoritative edible-plant references

If safety is unclear, say so and keep the guidance conservative.

### F. Culture and poetry

Only include if directly sourced from:

1. primary literary texts
2. critical editions
3. reputable cultural reference works

Do not convert folklore into fact.
Do not use anonymous or unsourced internet summaries as evidence for poems or folklore. For naming origins, follow the dedicated fallback policy below and label web-based explanations accordingly.

### G. Associated animals and ecological relationships

For claims about insects, birds, mammals, or other animals associated with the target plant, prefer, in order:

1. peer-reviewed species-level ecology or pollination/seed-dispersal studies
2. authoritative floras, monographs, herbarium or botanical-institute records that document the interaction
3. government, museum, university, botanical-garden, or biodiversity-database records with a clear plant-specific observation or relationship
4. reputable regional biodiversity surveys, clearly labeled as lower-tier evidence

Use these sources to support only documented relationships, such as pollination, herbivory, seed dispersal, nesting, shelter, or repeated co-occurrence. Distinguish a confirmed interaction from a shared habitat observation. Do not infer an association from a general family-level statement, a nearby animal list, or a plausible-looking image. If no plant-specific evidence is found, say so explicitly and do not name a companion animal.

### H. Name origin when scientific sources are silent

Name-origin explanation is still required even when a flora or nomenclatural source does not discuss it. Search in this order:

1. Original nomenclatural or taxonomic publication, when available.
2. Authoritative plant dictionaries, floras, herbarium records, or institutional name studies.
3. University, botanical-garden, museum, or professional horticultural references.
4. Identifiable online etymology or plant-name references.
5. Clearly labeled local usage, folklore, or oral tradition.

Sources in levels 3–5 may explain the likely reason for a name, but they do not establish an official botanical etymology. Label the result precisely:

- `直接文献依据` when the naming source itself explains the origin.
- `命名规则可稳妥解释` for standard Latin/Greek/Chinese naming rules supported by the documented plant trait.
- `词源学常见解释` for a widely accepted lexical explanation without direct species-level proof.
- `在线资料归纳，未见植物学原始命名说明` when the explanation is supported by identifiable web references but not by a primary botanical naming source.
- `民间说法/地方传说，仅作文化解释` for folklore or local tradition.
- `未查到可靠依据，不作推断` when no defensible explanation can be found.

Never turn an online summary or folk story into a precise historical claim. Do not invent an eponym, date, event, or legend. When presenting a likely explanation, use wording such as: `现有资料通常解释为……；但尚未查到该物种命名者或植物志对这一名称的直接说明。`

## 2. Dual classification rule

When useful, format taxonomy like this:

- 传统中文植物资料口径：木兰科 Magnolia
- 现代系统分类口径：木兰科 Magnoliaceae，属 Magnolia；与传统口径一致

Or, when different:

- 传统中文植物资料口径：广义百合科
- 现代系统分类口径：天门冬科 Asparagaceae

Then add one sentence:

`说明：旧资料常将其放在广义百合科，现代 APG IV 体系通常将其处理为天门冬科。`

## 3. Reliability thresholds

### Safe to state directly

- accepted name confirmed by top-tier source
- plainly visible morphology confirmed by flora or institutional source
- common Shanghai planting context confirmed by local institutional source

### Must qualify

- etymology inferred from Latin roots but not directly discussed by the source
- edible use that varies by cultivar, maturity, or processing
- local abundance based on limited municipal references

### Do not state

- precise toxicity level without a source
- exact page or edition not actually verified
- myths, symbolic meaning, or "traditional uses" without a specific source
- claims copied from Wikipedia-like summaries when a stronger source has not been checked

## 4. Output discipline

If evidence is mixed:

- choose the better source
- mention the disagreement briefly
- avoid pretending certainty
