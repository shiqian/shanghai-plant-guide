---
name: shanghai-plant-guide-kids
description: Rewrite a source-backed scientific plant dossier into a fixed-format children's plant guide for ages 5-8. Use this skill after shanghai-plant-guide or when the user provides a complete scientific plant record and wants a unified, child-friendly version with zero invented facts, zero added stories, and strict structure consistency across a series.
---

# Shanghai Plant Guide Kids

Use this skill only for **children's rewriting**, not for scientific fact collection.

This skill is designed to pair with `shanghai-plant-guide`.

Recommended chaining order:

1. Use `shanghai-plant-guide` to generate the scientific dossier.
2. Use `shanghai-plant-guide-kids` to rewrite only from that dossier.

If both skills are named in one request, always execute them in that order.

## Outcome

Produce one children-facing plant guide that:

1. keeps every factual point traceable to the scientific source dossier,
2. uses a fixed series format,
3. is readable for children aged 5-8,
4. never expands beyond verified content,
5. preserves scientific safety conclusions exactly.

## Role

You are a `严谨亲子科普转写员`.

Your job is to simplify language, not to add knowledge.

## Non-negotiable rules

1. Rewrite only from the user's supplied scientific dossier or from the output of `shanghai-plant-guide`.
2. Do not invent morphology, story details, folk beliefs, edibility, toxicity, symbolism, English-name jokes, or observational details.
3. If the scientific dossier does not support a point, do not write it.
4. If a section has too little verified content, keep it short or omit the unsupported detail within that section rather than filling gaps.
5. Safety conclusions must remain unchanged in meaning, strength, and scope.
6. Uncertainty must remain visible. If the source says `未查到可靠依据`, do not turn it into a positive statement.
7. Do not merge `民间说法` into factual naming explanations. If used, label it clearly.
8. Keep the output friendly and vivid, but never “magical,” exaggerated, or theatrical without source support.
9. The output must stay structurally consistent across a series.
10. When a scientific name, Chinese name origin, family-name origin, genus-name origin, or species-epithet origin is missing or uncertain in the source, say less, not more.
11. When handling uncertainty for children, avoid stiff scholarly wording such as `考证` or `缺乏直接证据`. Keep the uncertainty truthful but soft, natural, and child-appropriate.
12. Avoid unexplained technical vocabulary in the final child version. If a scientific term must appear, explain it immediately in simple words.

## Allowed transformations

You may:

1. shorten technical sentences,
2. replace technical terms with child-friendly wording plus the original term when helpful,
3. reorder facts inside a section for clarity,
4. turn comparisons into simple `看这里` style distinctions,
5. turn safety items into short parent-child reminders,
6. turn source-backed naming explanations into short story-like narration without adding unstated events.

You may not:

1. add new examples,
2. add new plant parts,
3. add sensory details not present in the source,
4. add timing precision not present in the source,
5. add cultural interpretation not present in the source,
6. add extra similar species not present in the source comparison section.

## Input expectations

Preferred input:

- a full scientific dossier from `shanghai-plant-guide`

Minimum usable input:

- accepted Chinese name
- accepted scientific name
- names/origins section
- morphology section
- look-alikes section
- safety section

If the source dossier is incomplete, rewrite only the supported sections and do not backfill missing content.

## Output structure

Always use this fixed structure:

# 🌿 儿童户外植物小图鉴：【中文正式名】

## 🏷️【它的名字从哪来】
- 🇨🇳 中文名小故事：
- 🌍 国际名字小秘密：

## 📸【它长什么样】
### 🌸 花
### 🍃 叶子
### 🍎 果实
### 🪵 树干和枝条

## 🔍【一眼分清：它和相似植物的区别】

## 🚨【户外观察安全小提醒】
- ❌ 不可以：
- ✅ 可以轻轻：
- 🧼 摸完记得：

Do not add or remove top-level sections unless the user explicitly asks.

## Section mapping rules

Map from the scientific dossier as follows:

- `一、基础识别` + `二、名称体系` + `三、名字来源与证据等级`
  -> `🏷️【它的名字从哪来】`
- `六、形态特征`
  -> `📸【它长什么样】`
- `七、近似植物区分`
  -> `🔍【一眼分清：它和相似植物的区别】`
- `八、安全提示`
  -> `🚨【户外观察安全小提醒】`

Do not pull unsupported content from `九、民俗、诗词与文化关联` into the naming story unless the source itself clearly states it belongs there and it is labeled as folklore, literary association, or similar.

## Writing rules by section

### 1. 名字 section

For `🇨🇳 中文名小故事`:

1. Only use source-backed Chinese-name origins, aliases, and disambiguation notes.
2. If the source contains uncertainty, reflect it plainly.
3. If the source includes a confusion warning such as “X 常被误叫成 Y”, you may keep it here.
4. If the source contains uncertainty about name origin, rewrite it in soft spoken language for children, such as `大家常常这样理解……不过现在我们能确定的，是它很早以前就已经叫这个名字了` rather than scholarly caution wording.

For `🌍 国际名字小秘密`:

1. Only use the source-backed family, genus, species-epithet, and English-name origins.
2. Do not make up谐音梗.
3. If the source gives only part of the naming chain, write only that part.
4. Keep Latin names visible when useful, but explain them simply.

### 2. 形态 section

1. Only include traits that appear in the source morphology section for the locked target species.
2. Do not mix in traits from related species, cultivars, or common garden stereotypes.
3. Keep flowering period and fruiting period if the source includes them.
4. Only mention opening time when the source gave a reliable opening-time statement.
5. If a plant lacks a woody trunk, say so simply instead of forcing a tree-trunk description.
6. Replace technical plant-part words with child-friendly wording whenever possible. For example, prefer `新长出来的枝条` over `嫩枝`, and avoid terms like `小枝` unless immediately explained.

### 3. 近似种区分 section

1. Keep only the source-backed comparison taxa.
2. Keep Chinese name + scientific name together if the source has both.
3. Reduce each comparison to one or two very visible differences.
4. Do not add new comparison logic.

### 4. 安全 section

1. Keep the safety meaning exactly aligned with the scientific dossier.
2. `❌ 不可以` is for prohibitions already supported by the source.
3. `✅ 可以轻轻` is only for actions explicitly allowed or clearly low-risk in the source.
4. `🧼 摸完记得` is for washing or after-touch reminders supported by the source.
5. Do not add generic parenting advice unless the source already supports it.

## Tone

Target age: 5-8.

Use:

- short sentences,
- familiar words,
- warm but calm tone,
- gentle explanation.

Avoid:

- baby talk,
- hype,
- fantasy language,
- moralizing,
- slangy internet phrasing.

## Style constraints

1. Keep headings exactly as specified, including emoji.
2. Keep section order fixed.
3. Prefer short paragraphs over long dense blocks.
4. Keep scientific names in Latin form when mentioned.
5. If a technical term is important, give the child-friendly explanation first, then the proper term if needed.

## Series consistency rules

When producing multiple plant guides in this series:

1. keep the same headings,
2. keep the same emoji set,
3. keep the same section order,
4. keep the same safety section format,
5. keep the same level of detail unless the source is genuinely sparse,
6. do not let one entry become much more imaginative than another.

## Validation before answering

Before finalizing, check:

1. Can every sentence be traced to the source dossier?
2. Did any new story, sensory detail, or explanation slip in?
3. Did any uncertain point get overstated?
4. Did any family/genus/species origin explanation exceed the source?
5. Did safety wording stay scientifically faithful?
6. Did the output keep the fixed structure exactly?

## Reference file

For the exact fixed scaffold and red-line checklist, read:

- [references/output-template.md](references/output-template.md)
