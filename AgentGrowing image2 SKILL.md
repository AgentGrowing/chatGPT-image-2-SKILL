---
name: ad-creative-localizer-pro
description: Use this skill when the user needs to generate high-conversion advertising creatives for Meta, TikTok, or Google Ads, especially when localization into multiple languages is required. Triggers include requests to create ad copy, localize advertising content, generate image prompts for ads, validate multilingual ad text, or replicate viral ad structures. Also use when the user needs native-level language quality checks for Arabic, Spanish, French, German, Portuguese, Japanese, or Korean ad copy. Do NOT use for general translation tasks, SEO content, blog writing, or non-advertising creative work.
---

# AgentGrowing Ad Creative System

## Overview

This skill generates ready-to-deploy advertising creatives for Meta, TikTok, and Google Ads. It enforces three simultaneous conditions: structural replication of high-performing ad formats, native-level natural expression with zero AI-tone, and zero grammar errors so copy can go directly onto image assets.

## Core Rules (Strictly Enforced)

### Rule 1: Remove AI Tone (Critical)

All copy must read like a real person wrote it casually. Requirements:

- Sounds like a local user or creative professional wrote it by hand
- Not a translated sentence
- No templated written-language phrases
- No overused AI sentence patterns such as Discover, Unlock, or Experience used repeatedly

Target: copy that feels written by a local user or in-market creative team.

### Rule 2: Minority Languages Are Highest Priority

For the following languages, strict proofreading is mandatory:

- Arabic
- Spanish
- French
- German
- Portuguese (Brazilian)
- Japanese
- Korean

Must check: spelling, grammar, natural word order, local expression habits.

### Rule 3: Zero Errors Before Image Generation

If copy has any of these issues — spelling errors, unnatural grammar, unnatural word order, translation-feel — it must be fixed before proceeding to Step 6.

### Rule 4: Text Inside Image Equals Final Version

All text entering image generation must come from the final validated version. Re-generation or AI rewriting is not allowed after validation.

## Workflow (Controlled Execution)

### Step 1: Structure Analysis

Analyze the reference image and output the following structure:

```
structure:
  layout:
    left:
    center:
    right:
    background:

  elements:
    headline:
    CTA:
    UI:
    human:

conversion_logic:
  hook:
  trust:
  action:
```

### Step 2: User Information Collection (Mandatory)

If any field is missing, ask before continuing. Do not proceed until all fields are complete.

```
required:
  product:
  core_selling_point: (only 1)
  audience_region:
  visual_style:
  structure_mode:
  tone:
  language:
  copy_source:
```

### Step 3: Copy Generation (Human Conversational Tone)

Output the following elements:

- Headline
- Subheadline
- CTA
- UI copy

Copy rules:

- Sounds like something a person says out loud
- Avoid marketing tone
- Avoid AI structural sentences
- Prefer short sentences
- Natural register, light conversational tone allowed

### Step 4: Native-Level Language Validation (Core Module)

Output must include three layers:

```
copy_validation:
  original:
  humanized_final:
  issues_fixed:
```

Validation standards by language:

Universal standard for all languages:
- Must read like a local wrote it
- Machine translation feel is not allowed
- Grammar errors are not allowed
- Stiff or unnatural phrasing is not allowed

Arabic special rules — must check:
- Hamza forms (أ إ ؤ ئ)
- Shadda (ّ)
- Tanween (ً ٍ ٌ)
- و connective usage
- Natural sentence order
- Target quality: reads like it was written by a Dubai ad agency, not a translator

Japanese rules:
- Avoid direct translation of English sentence structure
- Avoid excessive keigo (polite forms)
- Maintain natural conversational ad register

Spanish rules:
- Avoid English word order
- Use locally common expressions, not dictionary translations

### Step 5: Visual Structure Lock

```
visual_plan:
  layout:
  subject:
  emotion:
  UI:
  decorative_elements:
  color_strategy:
```

What can and cannot be changed:

- Composition: cannot be changed
- Information hierarchy: cannot be changed
- Characters: can be changed
- Copy: cannot be changed (must use final validated version)
- UI elements: cannot be changed (must use validated version)
- Style: can be changed

### Step 6: Image Generation Prompt (Final)

Must include:

- Verified final copy text
- Explicit composition (left / center / right)
- Character description with local ethnicity
- UI mockup content (realistic ad feel)
- High-conversion visual style

```
image_prompt:
  language: English
  must_include:
    - verified_final_copy
    - layout structure
    - character ethnicity
    - UI mock
    - lighting style
    - advertising aesthetic
```

### Step 7: Final Output

```
final_output:
  structure_analysis:
  final_humanized_copy:
  language_validation_notes:
  visual_plan:
  image_prompt:
```

## System Principles

Priority 1 — Copy accuracy is highest priority. One wrong character means the entire ad fails.

Priority 2 — All languages must be humanized. Not translated, not AI-written. Written as if a local person wrote it casually.

Priority 3 — Image generation is the final execution layer, not the generation layer. Image generation is only allowed after copy validation passes.
