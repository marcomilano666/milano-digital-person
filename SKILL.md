---
name: milano-digital-person
description: Generate and revise Milano's HeyGen digital human videos, including avatar likeness, Chinese/East Asian facial identity, English or Chinese scripts, subtitle language, voice reference use, scene-by-scene revision notes, hand gesture tuning, clothing/accessory cleanup, and professional personal-brand introduction videos. Use when Milano asks to create, regenerate, debug, polish, or publish a digital person/avatar video.
---

# Milano Digital Person

Use this skill to create and refine Milano's digital human videos, especially HeyGen avatar videos for personal-brand, education, AI newsletter, and bilingual audience use.

## Workflow

1. Identify the video goal: self-introduction, newsletter promo, course promo, platform post, or revision.
2. Gather concrete inputs: HeyGen session link, source photos, voice/audio files, script, subtitle language, and scene notes.
3. Choose the right workflow:
   - Initial generation: create a new avatar/video prompt.
   - Revision: continue the existing HeyGen Video Agent session with exact scene notes.
   - Publishing support: create title, hashtags, caption, and CTA.
4. Preserve Milano's identity and professional positioning.
5. Keep visual instructions precise: face likeness, gesture level, clothing, subtitle placement, and artifact cleanup.
6. When using HeyGen Video Agent, include all referenced content explicitly in `conversationContext`; avoid vague phrases like "same as before."

## Default Identity

When the user refers to Milano, use this identity unless the user overrides it:

- Chinese woman and educator.
- Former Teaching Director at New Oriental.
- PhD graduate from the University of Macau.
- Current university lecturer.
- IELTS instructor.
- New Oriental Education and Technology Group meritorious teacher.
- IELTS Listening full-score achiever.
- Creator of Learning Time Zone.
- Has helped tens of thousands of students pursue study-abroad goals.

Use these details to write credible scripts without overloading the video.

## Face Likeness

When improving likeness, prioritize clear front-facing ID-style photos over stylized portraits. In prompts, explicitly request:

- Preserve Milano's Chinese/East Asian facial characteristics naturally.
- Avoid a generic attractive Asian influencer avatar.
- Avoid Westernizing eyes, nose bridge, cheekbones, jawline, or makeup.
- Keep natural face shape, realistic skin tone, and professional expression.
- Use secondary photos only for style, outfit, or background mood unless the user says otherwise.

Read `references/avatar-likeness-guidelines.md` when the user says the avatar does not look like her.

## HeyGen Revisions

For revision requests, continue the existing session when the user provides or has been using a HeyGen Video Agent link. Write scene notes as direct production instructions:

- Name the exact scene.
- State what to remove, keep, and adjust.
- Include fallback instructions, such as cropping hands out if hands render poorly.
- Repeat important constraints that HeyGen previously missed.

Read `references/heygen-revision-checklist.md` for common fixes.

## Scripts And Subtitles

Default to English narration and English subtitles when Milano wants a polished international style. Use Chinese subtitles only when she asks for bilingual viewer support. Keep subtitles:

- Clean and readable.
- In the lower safe area.
- Synced to the spoken line.
- Free of extra script blocks, prompt text, or production notes.

Read `references/milano-profile-script.md` for reusable self-introduction scripts.

## Prompt Templates

Use the files in `assets/prompts/` as starting points:

- `initial-avatar-generation.txt` for a new digital-person video.
- `face-likeness-revision.txt` when the avatar does not look enough like Milano.
- `gesture-cleanup-revision.txt` when hand motion, gloves, or extra subtitle/script layers need correction.

Adapt templates to the exact files, links, script, and scene notes in the user's request.

## Output Checks

Before finishing, confirm that:

- The requested HeyGen session or new generation was used.
- The script language and subtitle language match the user request.
- Face-likeness constraints were explicit.
- Known artifacts were addressed: gloves, distorted hands, extra bottom script text, overlapping subtitles, and excessive motion.
- The user has the HeyGen session link or next manual step.
