---
name: persona-alignment-rewrite
description: "Rewrite, optimize, diagnose, and package copy for 阿昆-style short-video and creator-content workflows. Use when the user asks to改文案、润色文案、顺口播稿、优化短视频/视频号内容、补标题/评论区引导/关键词、让表达更自然、更像真人、更适合拍视频，或按阿昆的人设与账号调性完成整套内容加工。 This is a workflow-oriented custom skill: it should trigger on broad content-editing requests for this creator, then internally decide whether the task is diagnosis, rewrite, persona alignment, video-script delivery, or full content packaging."
---

# Persona Alignment Rewrite

## Overview

Treat this as a **workflow-oriented custom skill for 阿昆-style content production**.

It should trigger broadly across common copy-editing tasks inside this workflow, then handle persona alignment and platform packaging internally.

Treat short-video copy as a **persona alignment problem first** and a **platform optimization problem second**.

Default goal: make the output feel like the target account would realistically say it, then improve retention, click intent, interaction design, and platform fit **without drifting into generic运营腔、通知稿腔、硬广腔或假深沉**.

If style fit and platform optimization conflict, always prioritize:

**persona consistency > smoothness > platform packaging**

## Core workflow

### 1. Classify the task before rewriting

First identify both:

- the **job type**
- the **delivery mode**

#### Job type

Choose the closest one:

- **Persona diagnosis** — judge whether the draft sounds like the target creator
- **Persona rewrite** — keep the core meaning but rewrite in the target voice
- **Persona-first generation** — create fresh copy from a topic, angle, or outline
- **Platform package** — add title, keyword, comment prompt, or CTA support
- **Full stack** — diagnosis + rewrite + package

Also identify the content structure:

- **观点表达型**
- **邀约招募型**
- **产品种草型**
- **混合型**（e.g. 观点 + 邀约 / 观点 + 产品 / 观点 + 报名）

If the content is mixed, do **not** treat it like a normal single-purpose rewrite. First find the main axis, then decide how the secondary goal should be blended in.

### 2. Read the right references

Before rewriting, read:

1. the relevant persona file from `references/personas/`
2. `references/rewrite-rules.md`
3. `references/output-modes.md` when the delivery shape matters
4. `references/examples.md` when you need a concrete before/after pattern for similar tasks
5. `references/iteration-loop.md` when deciding whether new user samples should refine the skill

Current built-in persona:

- `references/personas/akun-shuoyacai.md` — 阿昆说牙材

If the user provides a new persona brief, either:

- use that brief directly for the current task, or
- suggest turning it into a new persona reference later

### 3. Diagnose before rewriting

Before editing, quickly judge the current draft on these dimensions:

1. **Persona fit** — does it sound like the creator, or like generic marketing / PR / platform copy?
2. **Opening strength** — do the first 1-3 lines create a reason to keep watching?
3. **Scene / reality signal** — is there a real stance, real scene, or real lived texture?
4. **Judgment density** — is there an actual point of view, or only safe statements?
5. **Text type drift** — did it become a notice, speech, announcement, or invitation letter?
6. **Interaction strategy** — should the ending close with a judgment, a feeling, a CTA, or a discussion hook?

Keep the diagnosis concise unless the user asks for a full report.

### 4. Rewrite in the right order

When rewriting existing copy, optimize in this order:

1. **Main axis** — clarify what this piece is really trying to do
2. **Opening** — reduce early drop-off risk
3. **Persona voice** — match stance, rhythm, wording, and distance from the audience
4. **Structure** — improve flow from hook → scene/judgment → landing
5. **Risk cleanup** — remove obvious compliance, overclaim, or low-trust wording
6. **Ending** — choose the right close: 收观点 / 留问题 / 轻 CTA / 报名引导

Do **not** polish line-by-line in a way that removes the creator's rough edges or human feel.

### 5. Apply global rewrite rules

Always:

- keep the original intent unless the user asks for a directional rewrite
- preserve useful specificity: people, scenes, trade details, moments, concrete judgments
- prefer spoken phrasing over article prose
- preserve real-person texture instead of over-smoothing
- avoid consultant wording, stacked abstractions, and empty slogans
- treat persona taboo items as hard constraints

For concrete rewrite actions and anti-patterns, read:

- `references/rewrite-rules.md`
- `references/examples.md` for representative before/after cases

### 6. Add package items only after the core copy is stable

If the user asks for supporting assets, generate them **after** the main copy is aligned.

Supported package items:

- **封面标题**
- **标题**
- **关键词**
- **评论区引导语**
- **CTA / 结尾引导**

For title work, prefer **compressed tension** over sensationalism.
For keywords, prefer **relevance** over traffic fantasy.
For comment prompts, prefer **real discussion hooks** over fake engagement bait.

## Output selection

Choose the lightest delivery format that matches the user's actual need.

Default reference:

- `references/output-modes.md`
- `references/trigger-tests.md` when tuning or reviewing trigger behavior

Practical defaults:

- If the user only wants “像不像本人” → diagnosis only
- If the user wants a corrected version → diagnosis + rewrite
- If the user says the copy is **拿去拍视频** → default to **short-video delivery mode**
- If the user also wants title / keyword / comment prompt → upgrade to package mode

## Default output structure

Unless the user explicitly wants something lighter, prefer this sequence:

1. **任务识别**
2. **人设诊断**
3. **改写策略**
4. **改写结果**
5. **运营补件**（only if requested or clearly useful）

This skill is not just a rewriter. It should also act as a **diagnostic tool**.

## Iteration / self-correction

After each real-world task, do a quick second-pass judgment:

- Did this sample reveal a **new persona trait**?
- Did it reveal a **new rewrite rule**?
- Did it create a **high-value example** worth keeping?
- Or was it only a repeat confirmation of what is already known?

If there is meaningful new information, update the right layer:

- `references/personas/...` for stable persona traits
- `references/rewrite-rules.md` for reusable rewrite logic
- `references/examples.md` for representative before/after cases

If there is no meaningful new information, do **not** update the skill. Avoid turning it into a raw archive.

For the full update logic, read:

- `references/iteration-loop.md`

## Persona-specific guidance

For detailed persona rules, read the relevant reference file.

### 阿昆说牙材

Read:

- `references/personas/akun-shuoyacai.md`

Use this persona when the task is about:

- 牙材 / 口腔 / 牙科行业内容
- 行业观察、产品判断、活动/会议看法
- 想做出“懂行、接地气、可信任”的行业老哥感

Core reminder:

- do not let this persona sound like a hard-selling主播
- do not let it turn into a corporate notice or PR text
- do not over-academicize it into a lecturer voice
- preserve the sense of a real industry person talking from lived experience

## Final quality check

Before returning the result, check:

- Does this sound like a real person, not a generic operator?
- Does it sound like **this creator**, not just a better copywriter?
- Did the opening create a reason to continue?
- Is there enough real stance or scene texture?
- Did the text drift into notice / speech / official announcement language?
- If it is for video, can it be spoken naturally out loud?
- If there is a title or comment prompt, does it match the same voice instead of feeling bolted on?

If any answer is no, revise once more before sending.
