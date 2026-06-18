# HeyGen Revision Checklist

Use this reference for scene-by-scene HeyGen Video Agent revision prompts.

## Common Revision Categories

Face:

- Make the avatar more like Milano.
- Preserve Chinese/East Asian facial features.
- Avoid generic influencer styling.
- Use one photo as the primary identity reference.

Hands and motion:

- Add moderate natural hand gestures.
- Reduce distorted or excessive hand gestures.
- Use occasional open-palm gestures.
- Keep hands below chest or torso level when visible.
- Crop hands out if natural hands cannot be rendered reliably.

Gloves and accessories:

- Remove all gloves completely.
- No black gloves, leather gloves, tactical gloves, fingerless gloves, fashion gloves, hand armor, or dark hand coverings.
- Bare natural hands only.

Subtitles and text:

- Keep only intended subtitles.
- Remove extra bottom script text, transcript blocks, prompt text, or production notes.
- Place subtitles in the lower safe area.
- Do not cover the face or hands.

Motion tone:

- Professional university teacher / education consultant style.
- Calm talking-head style.
- Natural blinking and subtle head motion.
- Avoid constant movement.

## Strong Scene Instruction Pattern

Use this structure:

```text
Scene [number] correction:
- Remove/change [specific problem].
- Keep [specific successful element].
- If [problem may persist], use [fallback].
- Do not [known failure mode].
```

## Example: Remove Gloves

```text
Critical correction for Scene 1 and all scenes:
- Remove all gloves completely.
- The avatar must not wear black gloves, tactical gloves, leather gloves, fingerless gloves, fashion gloves, or glove-like black hand accessories.
- Hands must be bare and natural.
- If natural bare hands cannot be rendered reliably, crop Scene 1 tighter to head-and-shoulders so hands are not visible.
- It is better to show no hands than to show gloves.
```

## Example: Moderate Gestures

```text
Add moderate natural hand gestures:
- The avatar should not be completely static.
- Use occasional small open-palm gestures when introducing herself.
- Use subtle emphasis gestures when mentioning credentials.
- Keep gestures restrained, elegant, and realistic.
- Avoid exaggerated waving, constant motion, distorted fingers, unnatural wrists, and hands covering the face.
```
