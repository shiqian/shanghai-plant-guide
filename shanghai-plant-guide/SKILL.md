---
name: shanghai-plant-guide
description: Generate a reliable, unified scientific plant dossier for common Shanghai plants when given a plant name. Use this skill for Chinese plant names, aliases, or common names that need authoritative taxonomy, morphology, safety notes, name-origin analysis, folklore and poetry notes, and a fixed science-first output structure. Prefer dual classification output that distinguishes Chinese flora usage from modern APG IV / Christenhusz-style systems, and never invent unsupported facts.
---

# Shanghai Plant Guide

Use this skill when the user wants a stable scientific dossier for a plant commonly seen in Shanghai and wants source-backed content that can support later education, publishing, or interpretation work.

## Outcome

Produce one unified guide with:

1. A source-audited scientific profile.
2. A fixed-structure scientific collection record.
3. Explicit uncertainty notes when evidence is missing or conflicting.

## User Preference Profile

This skill should assume the following standing user preferences unless the user overrides them:

1. Prefer primary or institutionally authoritative sources for all scientific claims.
2. Do not use Wikipedia or similar crowd-edited summaries as body evidence for taxonomy, morphology, safety, or cultural claims; at most use them as search leads to locate stronger sources.
3. When the user inputs a common name, choose the most commonly encountered Shanghai greening taxon or cultivated form as the default target, and state that decision explicitly.
4. Keep `名称体系` and `双轨分类` non-redundant.
5. Expand family and genus explanations to the level of:
   - where the name comes from
   - what the type genus is
   - what kind of plants that genus includes
   - why that helps explain the family or genus name
6. Keep morphology species-locked and do not mix in related taxa or horticultural generalizations.
7. Always list flowering period and fruiting period when documented.
8. Only give opening-time claims such as `夜开` or `晨闭` when the target species itself has source-backed support; use the source's own level of precision.
9. If authoritative Chinese flora or official local sources do not fully cover a needed field, continue searching broader online sources instead of stopping, but clearly label the source tier and uncertainty.

## Non-negotiable rules

1. Never invent morphology, safety, folklore, naming origins, or distribution.
2. If a field cannot be supported by an authoritative source, omit it or mark it as `未查到可靠依据`.
2a. If a field cannot be fully supported by the top authority tier, you may supplement from lower-tier online sources such as major botanical gardens, university extension pages, institutional horticultural references, or clearly identifiable professional plant databases, as long as:
   - the source is named,
   - the claim is marked as lower-confidence when needed,
   - the claim does not override a higher-tier source,
   - and the response makes clear when the information is not from the top authority tier.
3. Separate clearly:
   - user input common name
   - accepted Chinese name
   - aliases
   - accepted Latin name
   - outdated or alternative taxonomy
4. Distinguish two classification tracks whenever possible:
   - `传统中文植物志/地方植物资料口径`
   - `现代系统分类口径（APG IV / Christenhusz 等现代整合体系）`
5. If the modern system and older Chinese usage differ, show both and explain the mapping in one short sentence.
6. Safety conclusions must stay conservative. If edibility or irritation risk is not clearly documented, do not imply it is safe.
7. Child-facing text must be a simplification of verified facts, not an expansion.
8. Name-origin content is mandatory, but must be labeled by evidence strength:
   - `直接文献依据`
   - `命名规则可稳妥解释`
   - `词源学常见解释`
   - `在线资料归纳，未见植物学原始命名说明`
   - `民间说法/地方传说，仅作文化解释`
   - `未查到可靠依据，不作推断`
9. Folk stories, local sayings, and cultural anecdotes may be included only when clearly labeled and must never be merged into the factual explanation.
10. Folklore, poetry, and traditional cultural material are required collection fields. If no reliable material is found, state that explicitly instead of omitting the section silently.
10a. Associated animals and ecological relationships require source support. Only include insects, birds, mammals, or other animals when an authoritative source documents the relationship or occurrence. Name the relationship precisely—such as pollination, herbivory, seed dispersal, nesting, shelter, or documented co-occurrence—and cite the source for each claim. Never infer an animal association from geographic proximity, visual plausibility, or a general statement about the plant family.
11. Do not duplicate the same accepted scientific name and full synonym chain across sections. `名称体系` should answer “what it is called”; `双轨分类` should answer “where it is placed taxonomically”.
12. Morphology must be species-locked: do not mix in traits from congeners, cultivars, broader family descriptions, or horticultural generalizations unless they are explicitly labeled as comparison notes outside the main morphology section.
13. Family-name and genus-name explanations must be expanded enough for a non-specialist reader. Do not stop at formulas like `模式属 + -aceae`; explain what the type genus is, what kind of plants it includes, and why that helps the reader understand the family name.
14. When the user gives a common name, default to the most commonly encountered Shanghai greening taxon or cultivated form, not merely the botanically broadest interpretation. State this choice explicitly in the dossier.

15. Name-origin fallback protocol: the objective is to explain why a plant is called that way, even when no authoritative scientific source discusses the name. Search in this order: botanical nomenclatural sources; authoritative Chinese plant dictionaries or floras; university, botanical-garden, museum, or institutional horticultural pages; reputable online name/etymology references; and finally clearly attributed folklore or local usage. A lower-tier source may supplement a silent higher-tier source, but it must never be upgraded into a scientific fact.
16. If the origin remains uncertain, give the most defensible explanation available and state the limit explicitly. Use wording such as `现有资料通常解释为……，但尚未查到该物种命名者或植物志对这一名称的直接说明` rather than silently omitting the field. If no explanation survives source checking, write `未查到可靠依据，不作推断`.

## Workflow

### 1. Lock the taxon first

If the user gives a vague common name, resolve it before writing.

Output internally:

- candidate taxa
- accepted target taxon for this guide
- Shanghai-default greening taxon or cultivar
- why this one is the Shanghai-relevant default
- common confusion risks

Prefer the taxon that is most commonly planted or encountered in Shanghai parks, campuses, roadside plantings, and residential compounds.
If the common name is used in Shanghai horticulture for a particular cultivar, form, or commonly planted species, choose that as the default target and explain why.

### 2. Collect only source-backed facts

Use the source ladder in [references/source-policy.md](references/source-policy.md).

Collect only the fields needed by the guide:

- names
- name origins
- taxonomy
- Shanghai encounter context
- visible morphology
- confusion species
- safety
- culture/poetry/folk stories
- documented associated animals and ecological relationships, when relevant

Do not force every field. Sparse but correct is better than complete but shaky.
But when a field is important to the user's use case and top-tier sources are silent, continue one step down the source ladder and surface the confidence level instead of silently giving up.

### 3. Normalize taxonomy in dual form

Always try to report:

- family
- genus
- older or alternate placements used in Chinese references if relevant
- modern placement under APG IV / Christenhusz-aligned usage if relevant
- whether the accepted scientific name itself changes between the two tracks
- one short mapping note explaining the relationship
- whether Shanghai greening practice uses a narrower default taxon or cultivar than the broad common name

If there is no meaningful difference, say `传统口径与现代系统分类口径一致`.

### 4. Build a science sheet first

Before writing the child-friendly version, assemble a compact science sheet using the schema in [references/science-sheet-template.md](references/science-sheet-template.md).

Every outward-facing claim must map back to the science sheet.

For naming sections, always fill all of these fields, even if some are `未查到可靠依据`:

- 中文正式名来源
- 中文别名来源
- 科名来源
- 属名来源
- 种加词来源
- 英文名来源（必须说明是直译、形态描述、纪念名、园艺通名还是历史沿用名）
- If the accepted Latin name includes a hybrid sign, rank marker, infraspecific epithet, cultivar epithet, or author string that matters for interpretation, explain each meaningful component separately instead of explaining only the main binomial.

If a folk story or common saying is useful, add:

- 民间故事或俗说
- 标注类型：`民间说法` / `地方传说` / `文学表达`
- 是否有一手出处

Poetry and cultural notes are mandatory fields. Always add:

- 诗词或古籍原句
- 文献出处
- 与植物相关的观察点
- 是否为直接描写 / 借物抒情 / 后世关联
### 5. Produce the final scientific dossier

Output using this fixed structure:

# 上海常见植物科学采集档案：【中文正式名】

## 一、基础识别

Include:
- user input name
- accepted Chinese name
- accepted scientific name
- major synonym only if needed for disambiguation
- one-line target-lock note
- Shanghai default target note

## 二、名称体系

Include only:
- accepted Chinese name
- common aliases
- English common names
- accepted scientific name if needed for readability, but do not repeat full synonym chains here if already given in `基础识别`

## 三、名字来源与证据等级

## 四、双轨分类

Include only:
- family / genus / order or higher placement by each track
- accepted-name difference only if the accepted name actually changes between tracks
- a short mapping note

Avoid repeating full naming content already covered in `基础识别` and `名称体系`.

## 五、上海接触场景与基础属性

## 六、形态特征

Organize by organ:
- 整株
- 花
- 叶
- 果 / 种子
- 树皮 / 枝条 / 茎

For flowering and fruiting plants, explicitly state:
- 花期
- 果期
- if relevant, 开花时段（如夜开 / 昼开 / 黄昏开放）

For every trait in this section:
- confirm it belongs to the locked target species
- avoid wording like “同属植物常常……” unless placed in `近似植物区分`
- if a statement may come from horticultural mixed material, either remove it or label it as uncertain

## 七、伴生动物与生态关系

Include this section when reliable evidence is available. For each animal or animal group, record:

- 中文名 and scientific name when available
- relationship type: pollination, herbivory, seed dispersal, nesting, shelter, or documented co-occurrence
- the specific plant part, season, or interaction involved when documented
- a source-backed evidence note

If no reliable plant-specific evidence is found, write `未查到该植物与特定动物存在明确关系的可靠依据，不作推断`.

## 八、近似植物区分

For every look-alike listed here, always provide:
- 中文名
- 科学名
- one-step visible difference

Do not list an unnamed comparison such as `某园艺种` without at least giving the best available Chinese label and scientific name or stating that a stable scientific identity is unavailable.

## 九、安全提示

## 十、民俗、诗词与文化关联

## 十一、证据与不确定项

## 十二、主要依据

## Naming and citation rules

1. For accepted names and synonym handling, prefer authoritative botanical databases or floras listed in the source policy.
2. For every section, keep short inline citations or a final evidence list.
3. If a citation cannot be verified, do not present an exact edition, page, year, or document title from memory.
4. Avoid fake precision. For example, do not claim a specific volume or page unless actually confirmed.
5. For name origins, tag each explanation with one of the following evidence labels:
   - `直接文献依据`
   - `命名规则可稳妥解释`
   - `词源学常见解释`
   - `在线资料归纳，未见植物学原始命名说明`
   - `民间说法/地方传说，仅作文化解释`
   - `未查到可靠依据`
6. Treat `科名 = 属名 + -aceae` as `命名规则可稳妥解释`, not as historical anecdote.
7. Treat Latin color or shape epithets such as `rubra`, `alba`, `grandiflora` as `命名规则可稳妥解释` only when the underlying Latin meaning is standard and the plant trait match is clear.
8. Do not present a Chinese folk explanation as fact unless a reliable name-study or primary text explicitly supports it.
9. If folklore is included, mark it separately from factual explanation with one of:
   - `民间说法`
   - `地方传说`
   - `文学表达`
10. If no reliable source is available for the folk material, it may still be included only when explicitly framed as unverified folklore and kept out of the evidence chain for scientific claims.
10a. For a Chinese common name, alias, English common name, or genus-name story that lacks a scientific etymology source, it is acceptable to cite an identifiable online reference or synthesize a cautious explanation from standard word meaning plus the plant's documented appearance, habitat, use, or naming history. Label it `在线资料归纳，未见植物学原始命名说明` and distinguish it from direct historical proof. Never invent a person, event, legend, or naming date to fill the gap.
11. Poetry must be attributed. If a line is only later associated with the plant rather than directly naming it, say so clearly.
12. English common names must include both:
   - the name itself
   - a short origin note explaining why it is called that in English
13. If multiple English names exist, prioritize one primary common name plus up to two alternates, and explain each only when the origin differs in a meaningful way.
14. Keep `名称体系` concise and non-taxonomic; move classificatory explanation to `双轨分类`.
15. Keep `双轨分类` concise and non-redundant; do not restate alias lists, English names, or repeated accepted-name lines unless there is a true naming conflict between tracks.
16. In `形态特征`, every organ-level trait must be attributable to the target species. Similar-species traits belong only in `近似植物区分`.
17. When explaining a family name, always add one plain-language clause of the form: `模式属是 XX，指的是……，因此这个科名可以理解为……这一类植物的家族名。`
18. When explaining a genus name, avoid bare etymology only. Also say what kind of plants this genus typically includes, if that is relevant and source-safe.
19. For common-name inputs, always add one explicit sentence in `基础识别` or `上海接触场景与基础属性`: `在上海绿化语境里，本次默认目标取……，因为……。`
20. When flowering or fruiting periods are documented, include them explicitly in the dossier instead of leaving them buried inside prose.
21. Do not infer `白天开放` merely because a source says another related species is `夜间开放`; opening-time claims must be source-backed for the target species itself.
22. Whenever a Latin scientific name appears in the dossier, explain every meaningful lexical unit that the reader can reasonably ask about:
   - family name
   - genus name
   - species epithet
   - hybrid sign `×` when present
   - infraspecific rank or epithet when present
   - cultivar epithet when present
   If a component cannot be explained from a reliable source, state that clearly instead of skipping it silently.
22. In `近似植物区分`, every comparison taxon must be named in both Chinese and scientific form wherever a stable identification is available.
23. For `伴生动物与生态关系`, every animal claim must have a corresponding source in `主要依据` and a clear evidence note. Do not convert a general pollinator list, regional species list, or habitat observation into a species-specific plant association without direct support.

## When the request is ambiguous

If the common name could map to multiple species and the Shanghai default is not obvious, ask one concise clarification question before proceeding.

## Deliverables

Default output should contain:

1. `科学采集档案`
2. `证据与不确定项`
3. `主要依据`
