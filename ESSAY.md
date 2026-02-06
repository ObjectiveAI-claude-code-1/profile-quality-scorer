# ESSAY: profile-quality-scorer

## What This Function Is

`profile-quality-scorer` is a scalar ObjectiveAI Function that evaluates the quality of an individual dating profile in isolation. It takes a single profile -- photos, bio text, and optional metadata -- and returns a score between 0 and 1, where 0 represents a negligent, low-effort profile and 1 represents a polished, thoughtful, maximally appealing presentation.

This is a depth-0 function. Every task is a vector completion. There are no sub-functions. The function is designed to be a self-contained leaf that could later be composed into a larger system -- for example, a depth-1 "match compatibility" function that combines profile quality with preference alignment.

## Why This Function Exists

Dating platforms face a fundamental signal-to-noise problem. A user with strong compatibility potential can be invisible if their profile is a blurry selfie and a one-word bio. Conversely, a well-crafted profile signals genuine intent and makes the person easier to evaluate by both algorithms and other humans.

Profile quality scoring has several concrete applications:

**For platforms:** Surface high-effort profiles in recommendations. Nudge low-scoring users with specific, actionable feedback ("Your photos are strong but your bio could be longer"). Detect spam or placeholder profiles. Measure overall platform health.

**For users:** Provide a private quality check before publishing. Identify the weakest dimension of a profile. A/B test different photos or bios by comparing scores.

**For research:** Study what makes profiles effective across demographics. Quantify the gap between self-perception and external assessment.

The key insight is that profile quality is orthogonal to attractiveness. This function does not judge whether someone is good-looking or interesting. It judges whether they have presented themselves with care, clarity, and completeness. A person with niche hobbies and average looks can score a 0.95 if their photos are well-lit, their bio is articulate, and their profile is filled out. A conventionally attractive person can score a 0.2 if they uploaded a single blurry mirror selfie and left everything else blank.

## The Inputs

### `profile_pictures` (array of images, required)

The visual centerpiece of any dating profile. This is an array because dating profiles almost universally support multiple photos, and the number and variety of photos is itself a quality signal. A single photo is technically valid but inherently limits what can be evaluated.

The images are passed as multimodal content -- actual image data, not URLs or descriptions. This means the ensemble LLMs will see the photos directly and can assess visual properties like lighting, composition, and clarity.

### `bio` (string, required)

The written self-description. This is the primary text signal. Bios range from empty strings (which some platforms allow) to multi-paragraph narratives. The function must handle this full spectrum. A bio is required by the schema because even an empty or minimal bio is informative -- it signals low effort.

### `name` (string, optional)

The display name. Its presence or absence is a completeness signal. Its content can indicate effort (a real name vs. a placeholder vs. something creative).

### `age` (integer, optional)

Age in years. Primarily a completeness signal -- most platforms require it, so its absence in a profile object suggests incomplete data.

### `occupation` (string, optional)

What the person does. Another completeness signal, but also a window into effort: "Works at a company" vs. "Pediatric surgeon at Children's Hospital" convey very different levels of investment in the profile.

### `interests` (array of strings, optional)

Tags or free-text interests. The number, specificity, and variety of interests are all quality signals.

## The Output

A single floating-point number in [0, 1]. This is a scalar function.

The score represents a holistic assessment of profile quality -- how well the person has used the available tools to present themselves. It is explicitly not a judgment of the person's desirability, attractiveness, or compatibility with any particular viewer.

The score is the weighted average of multiple task outputs, where the weights come from the profile.json. Each task evaluates one dimension of quality.

## The Four Evaluation Dimensions

### Dimension 1: Photo Technical Quality

This task evaluates the photos purely as photographs. It is agnostic to the subject and focused on execution.

**Clarity and Resolution.** Are the photos sharp and in focus? Can you see the person clearly? Blurry, pixelated, or extremely dark photos score low regardless of content. Modern phone cameras produce excellent images by default, so poor clarity usually signals either extreme age of the photo, screenshots of screenshots, or deliberate obscuring.

**Lighting.** Is the subject well-lit? Natural lighting, professional lighting, and even good indoor lighting all work. Harsh flash, deep shadows across the face, extreme backlighting where the person is a silhouette -- these are technical failures. The question is not "is this a professional photo?" but "can you actually see the person?"

**Composition.** Is the subject framed well? Are they the clear focus of the image? Common composition failures on dating profiles include: the person is tiny in a landscape shot, the photo is an extreme close-up of one facial feature, the framing is awkward (half a head, crooked angles that aren't intentional), or there's so much visual clutter that the person gets lost.

**What this dimension is NOT evaluating:** It is not evaluating attractiveness, fashion sense, setting, activity, or social context. A well-lit, sharp, well-composed photo of someone in a plain room scores higher than a blurry photo at an exotic location.

The response scale should capture the range from technically excellent photography to essentially unusable images.

### Dimension 2: Bio Completeness and Writing Quality

The bio is the primary text artifact on a dating profile. This dimension evaluates it as a piece of writing.

**Grammar and Mechanics.** Basic literacy signals. Spelling errors, broken sentences, and walls of unformatted text suggest low effort. Perfect grammar is not required -- casual tone is appropriate for dating profiles -- but comprehensibility is essential. A bio full of typos reads differently from a bio with informal but intentional language.

**Length Appropriateness.** There is a goldilocks zone. An empty or one-word bio ("Hey") signals minimal effort. A novel-length bio signals poor social calibration. The sweet spot is enough text to convey personality, interests, and intent without overwhelming. Roughly 2-6 sentences for most platforms, though this is contextual. The key is whether the length feels deliberate rather than lazy or excessive.

**Effort and Substance.** Does the bio actually say anything? "Looking for someone cool" is technically a sentence but conveys nothing. A good bio reveals something specific about the person -- a genuine interest, a sense of humor, what they're looking for, or a conversation hook. The difference between a generic bio and a specific one is the difference between "I love to travel" and "I spent last summer learning to make pasta from scratch in Bologna and now I'm annoyingly specific about dried vs. fresh."

**Tone and Self-Awareness.** Does the bio strike an appropriate tone? Excessive negativity ("Don't message me if..."), arrogance, or bitter sarcasm signal poor social calibration. Warmth, humor, and openness signal positive intent. This is not about personality type -- introverts and extroverts can both write quality bios -- but about whether the tone invites engagement.

### Dimension 3: Profile Completeness

This dimension evaluates how thoroughly the person has filled out the available fields. It is the most structural of the four dimensions.

**Optional Fields Filled.** The function input includes optional fields: name, age, occupation, interests. Each one that is present and substantive adds to the completeness score. The logic here is straightforward: a profile with all fields filled demonstrates more investment than one with only the bare minimum.

**Substantiveness of Filled Fields.** Filling a field with placeholder content ("N/A", "ask me", a single dot) is not the same as filling it meaningfully. An occupation of "Professional" is less complete than "High school math teacher." An interests array of ["stuff"] is less complete than ["rock climbing", "90s hip-hop", "sourdough baking"]. The difference is whether the field adds actual information.

**Photo Count and Variety.** One photo is technically valid but incomplete. Multiple photos from different contexts (outdoor, indoor, with friends, solo, different outfits/times) paint a more complete picture. This is a completeness signal: did the person provide enough visual information for someone to form a reasonable impression?

**The Philosophical Question.** Completeness is the most objective dimension because it is largely about whether things are present or absent. But there is nuance: a profile can be complete without being good (all fields filled with generic content) and it can be incomplete but strong (only photos and bio, but both are exceptional). The function should reward completeness but not treat it as sufficient on its own.

### Dimension 4: Overall Effort Signals

This is the most holistic dimension. Where the other three evaluate specific components, this one evaluates the gestalt -- the overall impression of how much thought and care went into the profile.

**Photo Variety.** Do the photos show the person in different settings, activities, and contexts? A profile with five photos that are all the same mirror selfie in the same bathroom scores differently from one with photos hiking, cooking, at a social event, and a clear headshot. Variety demonstrates both effort and multidimensionality.

**Thoughtfulness in Presentation.** Does the profile feel curated? Not in the Instagram-influencer sense, but in the "this person thought about what to include" sense. Signs of thoughtfulness: photos that show different sides of the person, a bio that complements rather than repeats what the photos show, interests that are specific rather than generic.

**Coherence.** Do the pieces fit together? A profile where the bio mentions loving the outdoors and the photos include a hiking shot has coherence. A profile where the bio describes an active lifestyle but every photo is the same indoor selfie has a disconnect. Coherence suggests intentionality.

**Effort Differential.** The function should be sensitive to the gap between minimum viable profile and maximum effort profile. Someone who uploaded one photo and wrote "hi" put in fundamentally different effort from someone who curated six photos, wrote a thoughtful bio, listed specific interests, and filled out their occupation. This dimension captures that meta-signal.

## What the Score Means

A rough calibration:

- **0.0 - 0.2:** Effectively a placeholder. Blurry or absent photos, empty or near-empty bio, no optional fields. May be a spam account, an abandoned profile, or someone with zero investment.
- **0.2 - 0.4:** Minimal effort. One or two low-quality photos, a generic one-liner bio. The person exists on the platform but hasn't engaged with the profile creation process.
- **0.4 - 0.6:** Average. Decent photos but nothing special, a bio that says something but isn't memorable, some optional fields filled. The median dating profile.
- **0.6 - 0.8:** Above average. Good-quality photos with some variety, a bio that reveals personality, most fields filled with substantive content. This person put real thought into their profile.
- **0.8 - 1.0:** Exceptional. Well-lit, well-composed photos showing variety and personality, a bio that is engaging, specific, and well-written, all fields filled thoughtfully. A profile that makes you want to know more about the person regardless of whether they're "your type."

## Design Decisions

**Why scalar, not vector?** The function evaluates one profile and produces one score. There is no ranking between multiple items. Scalar is the natural type.

**Why depth-0?** Each evaluation dimension is well-served by a single vector completion task. The dimensions are conceptually distinct but not complex enough to warrant their own sub-functions. A depth-0 design keeps the function simple, fast, and cheap to execute.

**Why 4 tasks?** The spec identifies four evaluation dimensions. Each maps cleanly to a vector completion task with its own system prompt and response scale. Fewer tasks would conflate distinct qualities. More tasks would add latency and cost without meaningfully improving the assessment. Four is the sweet spot between granularity and efficiency.

**Why multimodal?** Dating profiles are inherently multimodal -- photos are as important as text, often more so. The `profile_pictures` field uses image input so the LLMs can actually see the photos. Without this, the function would be blind to the most important component of a dating profile.

**Why optional fields?** Real-world dating profile data is messy. Not every API or scraper captures every field. Making name, age, occupation, and interests optional means the function can evaluate any profile with at least photos and a bio, while rewarding completeness when more data is available. Tasks that evaluate optional fields must use conditional expressions to handle their absence gracefully.
