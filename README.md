# profile-quality-scorer

An [ObjectiveAI](https://objectiveai.co) Function that evaluates individual dating profile quality in isolation.

## Overview

This is a **scalar function** that takes a dating profile as input and returns a single quality score in **[0, 1]**, where higher scores indicate better quality profiles.

The function does **not** judge attractiveness — only presentation quality and effort.

## Input

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `profile_pictures` | array of images | Yes | Profile photos to evaluate (at least 1) |
| `bio` | string | Yes | The profile bio text |
| `name` | string | No | Display name |
| `age` | integer | No | Age in years |
| `occupation` | string | No | Occupation or job title |
| `interests` | array of strings | No | List of interests or hobbies |

## Evaluation Dimensions

The function uses 4 vector completion tasks to assess profile quality:

1. **Photo Technical Quality** — Clarity, lighting, composition, resolution, and variety of the profile photos.
2. **Bio Writing Quality** — Grammar, spelling, length appropriateness, substance, personality, and tone.
3. **Profile Completeness** — Whether optional fields are filled with substantive content.
4. **Overall Effort & Presentation** — Holistic assessment of photo variety, text-image coherence, and curation quality.

Each task uses a 5-level ordinal scale mapped to scores:
- Excellent/Exceptional: 1.0
- Good/Above Average: 0.75
- Adequate/Average: 0.5
- Poor/Below Average: 0.25
- Very Poor/Minimal: 0.0

## Output

A single floating-point score in [0, 1] representing the weighted average across all 4 evaluation dimensions.

## Usage

```bash
# Build and test
ts-node build.ts

# Commit and push
ts-node commitAndPush.ts "commit message"
```

## License

Proprietary — ObjectiveAI
