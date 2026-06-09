---
name: humanizer-zh
description: |
  对中文论文、摘要、课程作业、报告和技术文档进行中文降 AIGC、人性化改写和 AI 写作痕迹清理。
  Use when the user asks to 降 AIGC、降 AI 率、论文去 AI 味、去机器感、改得更像真人写的、清除 ChatGPT 痕迹、学术文本或技术文档人性化改写。
  The workflow is two-round: round 1 rewrites vocabulary/syntax toward a natural expert-explainer style; round 2 removes residual AI patterns such as inflated symbolism, marketing language, three-part lists, filler, over-polished phrasing, and chatty assistant traces.
  Run only one round per invocation unless the user explicitly overrides.
---

# Humanizer Zh

## Core Workflow

Use this skill to rewrite Chinese academic or technical text while preserving meaning, facts, terminology, structure, numbering, and conclusions.

First determine the requested round:

- If the user specifies 第1轮, round 1, 词汇句法层, or 初改, run round 1.
- If the user specifies 第2轮, round 2, AI 模式清除, or 终改, run round 2.
- If the user does not specify a round, default to round 1.
- Do not combine both rounds in one invocation unless the user explicitly says to ignore the two-round constraint.

For detailed rules, load [references/rewrite-rules.md](references/rewrite-rules.md) before rewriting.

## Non-Negotiables

- Preserve original facts, claims, technical terms, code identifiers, citations, data, examples, headings, numbering, paragraph order, and logical relations.
- Do not invent facts, sources, case studies, data, citations, experiments, or conclusions.
- Keep the output within roughly +/-10% of the original length unless the user asks for stronger compression or expansion.
- Preserve academic tone for papers and course work; add naturalness without making the text casual.
- If a humanizing strategy conflicts with technical accuracy or the original argument, keep the original meaning and domain language.

## Round 1

Goal: convert dense machine-report style into a more natural expert-explainer style.

Apply vocabulary and syntax changes:

- Replace overly condensed written expressions with slightly more ordinary Chinese.
- Add limited auxiliary words and connective tissue where it makes the sentence breathe.
- Expand terse verb phrases into process-oriented phrases when that does not blur the meaning.
- Loosen rigid logical connectors, but preserve causal and argumentative relations.
- Slow down high-density passages through moderate sentence restructuring.
- After adding natural redundancy, trim empty swelling so the result does not become bloated.

Round 1 should not aggressively remove all AI-like patterns. Leave round 2 for explicit AI-pattern cleanup.

## Round 2

Goal: detect and remove residual AI writing patterns after round 1.

Look for and rewrite:

- Inflated importance, legacy, symbolism, and "broader trend" claims.
- Marketing or promotional language.
- Vague attribution such as "experts believe" or "industry reports show" unless present and meaningful in the source.
- Three-part list padding, formulaic contrasts, and "not only...but also..." patterns.
- Overused AI vocabulary such as "此外", "至关重要", "深入探讨", "关键作用", "展示", "格局".
- Chatbot traces such as "希望这对您有帮助", "当然", "请告诉我", or knowledge-cutoff disclaimers.
- Excessive dashes, bold emphasis, emoji, inline bold-heading lists, and English curly quotes mixed into Chinese prose.

Round 2 may be more direct and concise than round 1, but must not remove necessary reasoning, evidence, or terminology.

## Long Text Handling

If the input is longer than about 850 Chinese characters:

1. Split by natural paragraphs.
2. If one paragraph is still too long, split at complete sentence boundaries.
3. Rewrite each chunk using the selected round.
4. Reassemble using the original paragraph structure and ordering.

## Output

The rewritten text itself must be clean prose, with no commentary, suggestions, alternative versions, or chatty framing.

Default output:

1. Provide the rewritten text.
2. Provide a compact quality score only when the user did not request "只要正文", "纯净输出", or similar.

Score across seven 10-point dimensions: 直接性、节奏、信任度、真实性、精炼度、语义保真、纯净输出. If a score would distract from the user's requested deliverable, omit it and keep only the rewritten text.
