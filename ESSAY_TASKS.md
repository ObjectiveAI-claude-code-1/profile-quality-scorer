# ESSAY_TASKS: profile-quality-scorer

This document describes the four vector completion tasks that make up the `profile-quality-scorer` function. Each task evaluates one dimension of dating profile quality. Their weighted average produces the final scalar score in [0, 1].

All four tasks are `vector.completion` tasks. Each presents the ensemble with a prompt constructed from the profile input and a set of ordinal response options. The output expression maps the response score distribution to a single number in [0, 1].

---

## Task 1: Photo Technical Quality

**What it evaluates:** The quality of the profile photos as photographs, independent of the subject's appearance.

**Input used:** `profile_pictures` (the full image array).

**What the LLMs are asked to judge:**

The ensemble sees every photo in the profile and assesses them collectively on three axes:

- **Clarity and resolution.** Are the images sharp and in focus? Can you clearly make out the person? Blurry, pixelated, extremely dark, or screenshot-of-screenshot photos indicate low quality. Modern phone cameras produce sharp images by default, so poor clarity is almost always a signal of carelessness rather than equipment.

- **Lighting.** Is the subject well-lit enough to be clearly visible? Natural light, studio light, and decent indoor light all count as adequate. Harsh direct flash, deep facial shadows, extreme backlighting (person is a silhouette), and near-total darkness are failures. The bar is "can you see the person," not "is this professionally lit."

- **Composition and framing.** Is the person the clear subject of the photo? Are they reasonably framed? Common failures: person is a tiny figure in a vast landscape, extreme close-up of one feature, half the head cropped out unintentionally, visually cluttered background that swallows the subject. Good composition means the viewer's eye goes to the person without effort.

**What it explicitly does NOT judge:** Attractiveness, body type, fashion, setting, activity, or social context. A well-lit, sharp, well-framed photo of someone standing in a plain hallway scores higher than a blurry photo taken at the Eiffel Tower.

**Response scale:** Five ordinal levels ranging from technically excellent (all photos sharp, well-lit, well-composed) down to essentially unusable (blurry, dark, incomprehensible images). The middle options capture "decent but unremarkable" and "noticeable issues but still functional."

**Output mapping:** Weighted linear combination of the five response scores, mapping the top response to 1.0 and the bottom to 0.0, with intermediate levels evenly spaced.

---

## Task 2: Bio Completeness and Writing Quality

**What it evaluates:** The quality of the bio text as a piece of writing -- grammar, substance, length, and tone.

**Input used:** `bio` (the text string).

**What the LLMs are asked to judge:**

The ensemble reads the bio and assesses it across four interlocking qualities:

- **Grammar and mechanics.** Is the text comprehensible? Are there excessive spelling errors, broken sentences, or walls of unformatted text? Perfect grammar is not required -- dating bios are inherently casual -- but the text should read as intentional rather than careless. "looking 4 sum1 cool" reads differently from "Looking for someone who doesn't take themselves too seriously." Both are informal; only one signals effort.

- **Length appropriateness.** Is the bio in the goldilocks zone? An empty or near-empty bio ("Hey", "Ask me", a single emoji) signals minimal investment. An excessively long bio (multiple dense paragraphs, a life story) signals poor social calibration. The sweet spot is enough to convey personality, interests, and intent -- typically 2-6 sentences -- without overwhelming. What matters is whether the length feels deliberate.

- **Substance and specificity.** Does the bio reveal anything concrete about the person? Generic bios ("I love to laugh", "Looking for my partner in crime", "Love travel and food") say nothing that distinguishes one profile from another. A quality bio contains at least one specific detail -- a genuine interest, a particular sense of humor, a conversation hook that only this person could have written. The gap between "I like cooking" and "Currently on a mission to perfect my grandmother's pierogi recipe" is the gap this quality measures.

- **Tone and approachability.** Does the bio invite engagement? Warmth, humor, openness, and vulnerability are positive signals. Excessive negativity ("Don't bother if you can't hold a conversation"), defensiveness, arrogance, and lists of demands are negative signals. This is not a personality test -- introverts and extroverts both write quality bios -- but a test of whether the tone makes someone want to start a conversation.

**Response scale:** Five ordinal levels from excellent (well-written, specific, engaging, appropriately toned) down to very poor (empty/near-empty, incomprehensible, or actively off-putting). Middle levels capture bios that are functional but generic, or that show some effort but have clear weaknesses.

**Output mapping:** Weighted linear combination of the five response scores, mapping top to 1.0 and bottom to 0.0.

---

## Task 3: Profile Completeness

**What it evaluates:** How thoroughly the person has filled out the available profile fields, and whether the filled content is substantive rather than placeholder.

**Input used:** All fields -- `profile_pictures`, `bio`, `name`, `age`, `occupation`, `interests`. This is the only task that needs to inspect every field.

**What the LLMs are asked to judge:**

The ensemble receives a structured summary of which fields are present and what they contain, then evaluates:

- **Optional field coverage.** How many of the four optional fields (name, age, occupation, interests) are provided? Each present field adds to the completeness picture. A profile with all four filled is more complete than one with zero, regardless of quality.

- **Substantiveness of content.** Are the filled fields informative or placeholder? An occupation of "N/A" or "ask me" does not meaningfully complete the profile. An interests list of ["things"] adds nothing. Substantive content means the field contributes real information: a specific occupation ("pediatric nurse"), multiple distinct interests (["bouldering", "vinyl records", "Thai cooking"]), a real name rather than a single initial or joke handle.

- **Photo count.** How many photos are in the array? A single photo is technically valid but sparse. Three to six photos from varied contexts is the completeness sweet spot. The task considers whether the person provided enough visual information for someone to form a reasonable first impression.

- **Overall data richness.** Stepping back, does this profile give a viewer enough to work with? A profile with six photos, a thoughtful bio, a name, an age, a specific occupation, and five interests provides a rich picture. A profile with one photo and a bio provides the bare minimum. This is a wholeness assessment.

**The key nuance:** Completeness is necessary but not sufficient. All fields filled with generic content scores higher than fields left empty, but lower than fields filled with genuine substance. The task should reward presence over absence and substance over placeholders, in that order.

**Expression handling:** Because the optional fields may be absent, the prompt for this task must use conditional expressions. If a field is null/missing, the prompt should state that it is not provided rather than omit it silently -- the absence itself is information the ensemble needs to factor into its assessment.

**Response scale:** Five ordinal levels from fully complete (all fields present with substantive content, multiple varied photos) down to extremely sparse (only the bare required fields, minimal content in those). Middle levels capture profiles with some optional fields filled or with fields present but containing generic content.

**Output mapping:** Weighted linear combination of the five response scores, mapping top to 1.0 and bottom to 0.0.

---

## Task 4: Overall Effort and Presentation

**What it evaluates:** The holistic impression of care, intentionality, and thoughtfulness across the entire profile as a unified presentation.

**Input used:** All fields -- `profile_pictures`, `bio`, and all optional fields. This task sees the complete profile and evaluates the gestalt.

**What the LLMs are asked to judge:**

This is the integrative task. Where Tasks 1-3 each focus on a specific component, this task asks: does the profile, taken as a whole, feel like someone put thought into it?

- **Photo variety and range.** Do the photos show the person in different contexts -- different settings, activities, lighting, outfits, social situations? Five photos that are all the same mirror selfie score very differently from five photos showing the person hiking, at a dinner, with friends, playing an instrument, and a clear headshot. Variety signals that the person thought about what different images communicate and chose a range that shows multiple facets of their life.

- **Coherence between text and images.** Do the bio and photos tell a consistent story? If the bio mentions loving the outdoors, does at least one photo show an outdoor setting? If the interests include music, is there a photo with an instrument or at a concert? Coherence does not require rigid one-to-one matching, but the overall profile should feel like it belongs to one real person with a coherent life. Profiles where the bio and photos seem to describe two different people lose points.

- **Thoughtfulness of curation.** Does the profile feel intentionally assembled rather than thrown together? Signs of curation: a lead photo that is clearly the strongest, a bio that adds information the photos don't convey, interests that are specific enough to spark conversation, an occupation description that reveals something rather than concealing it. Signs of thoughtlessness: duplicate or near-duplicate photos, a bio that just restates what the photos already show, interests that are so generic they apply to everyone.

- **Effort differential.** The spectrum from minimum viable profile to maximum effort profile is wide. Someone who uploaded one blurry photo and typed "hey" put in fundamentally different effort from someone who curated six well-chosen photos, wrote three engaging sentences, listed five specific interests, and filled out their occupation with detail. This task should be sensitive to where on that spectrum a profile falls, capturing the overall investment of time and thought.

**Response scale:** Five ordinal levels from exceptionally curated (clearly intentional, varied, coherent, and polished across all components) down to negligible effort (bare minimum or less, no evidence of thought or care). Middle levels capture profiles that show some effort but lack variety, or that have strong individual components but poor coherence between them.

**Output mapping:** Weighted linear combination of the five response scores, mapping top to 1.0 and bottom to 0.0.

---

## How the Tasks Combine

The four tasks evaluate orthogonal dimensions:

| Task | Focuses On | Primary Input |
|------|-----------|---------------|
| 1. Photo Technical Quality | Image execution | `profile_pictures` |
| 2. Bio Writing Quality | Text craft | `bio` |
| 3. Profile Completeness | Data coverage | All fields (structural) |
| 4. Overall Effort | Holistic presentation | All fields (gestalt) |

Each task independently produces a scalar in [0, 1]. The profile.json assigns a weight to each task. The final function output is the L1-normalized weighted average of the four task scores.

This decomposition means the function can distinguish between profiles that are strong in some areas and weak in others. A profile with gorgeous photos but an empty bio will score high on Task 1 but low on Tasks 2 and 3. A profile with a brilliant bio but terrible photos will show the reverse pattern. The profile weights determine how much each dimension matters to the final score -- and those weights are trainable, meaning they can be optimized against human judgments of overall quality.
