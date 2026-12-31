---
name: cinematic-3d-lighting
description: Plan, build, critique or fix lighting for 3D renders (characters, products, environments, posters), with Cinema 4D and Redshift settings and a compositing finish. Use for any 3D lighting task.
---

# Cinematic 3D lighting

The core idea: decide what the image must say and where the eye should land, then place lights to serve that. Never start from a preset such as three-point lighting, or from "how strong should this light be?". Position and intensity follow once the values are planned.

Parts 1-4 and 9 work in any renderer. Parts 5-8 use Cinema 4D + Redshift names (based on C4D 2023.2); translate for other engines, and check menu names if the user is on a newer version.

## How to use this skill

- **New lighting:** get the story, focal point, camera and materials, then write a plan (template below) before giving settings.
- **Critique of a render:** run the review checklist on the image. Lead with the one or two problems that matter most, and give a specific fix for each.
- **Troubleshooting:** use the problem table.
- If the user hasn't said what the viewer should notice first, ask that one question. It drives everything else.
- Numbers here are starting points. Scene scale changes them, so say so and suggest what to look for while adjusting.
- Look at the image if one is supplied. Do not claim to have seen a render that was only described.

### Lighting plan template

1. **Story:** one sentence on what the shot is about.
2. **First read:** what the eye hits first, and what it may find second.
3. **Value plan:** where highlights, midtones and shadows sit; which shapes they make.
4. **Direction:** where the main light comes from, and the mood that gives.
5. **Scale:** soft/large or hard/small, and why.
6. **Color:** one main color, one supporting color.
7. **Light list:** name, role, type, position, size, spread, intensity/exposure, color, links.
8. **Known risks:** gaps, overlaps, dark metals, unwanted spill, and the fix ready for each.

## 1. Story and focus

- Even a product shot has a story: "this detail is beautiful", "this belongs to that event". Light the parts that say it and quiet the rest.
- Match the light to the subject's nature. Translucent or fuzzy surfaces want light that shows scattering; a self-glowing object wants weak surrounding lights; an intricate surface wants light that reveals detail; a strong silhouette wants an edge.
- The shorter the shot, the fewer focal points. Aim for one. A still image can hold a second and third read.
- Put the strongest contrast at the focal point. Lower contrast everywhere else with shadow, fog or softer light.
- Keep a little secondary interest (a glint on water, volume behind the subject) so the frame isn't dull, but weaker than the subject.
- **Fresh-eye test:** start a render, take a real break, shrink the image to a thumbnail, come back and note where your eye goes first. If it isn't the intended spot, fix that before anything else.

## 2. Value: the most important element

- Judge in grayscale. Color hides whether something is actually light or dark. Desaturate the render and the references.
- Reduce the frame to large light and dark shapes. They should be few, readable and support the composition, such as rings leading inward to the subject.
- **Counterchange:** set the subject's light side against dark background and its dark side against light background. This separates the figure better than a brighter rim.
- If contrast fails, moving or rotating an object behind the subject is often better than changing a light. Layout is part of lighting.
- Beginners lean on a very strong rim light to force a silhouette. It overexposes and looks cheap. Blend the edge into the overall values.
- Study Caravaggio and Rembrandt for value, Edward Hopper and Fan Ho for light that tells a story.

## 3. Direction, scale, color

**Direction (decide it first)**
- Start with one plain light and rotate it around the subject until the mood is right. Judge by eye rather than formula.
- From below: eerie. From above: natural to brighter, or solemn with deep shadows. Side: form and drama.
- Usually avoid light from the camera's own position, because it flattens values. Usually avoid equal lights from both sides, which squeeze a face between two highlights.
- Both are fine when the story wants them: a flashlight reveal in the dark, or symmetry for something monumental such as a grand hall or an iconic poster.
- Keep one believable overall direction across foreground, subject and background.

**Scale**
- Bigger light relative to the subject and distance: softer shadows and larger, easier shapes. Smaller: sharp shadows and many small shapes.
- The common error is making lights too small. Compare with real film lights, and drop in a human-size figure (about 180 cm) to check.
- Work like a painter: large lights and shapes first, small accents last.
- Light size and shape also show up in glass and metal reflections.

**Color**
- Pick one main color and one supporting color. Rainbow lighting looks false, and stacking the same hue only adds up toward white.
- Never use pure primaries. A channel at exactly 0 has no data, so grading cannot recover it. Lower the saturation and push the color later in post. Inspect R, G and B separately.
- Change an object's color in its shader, not by tinting the light.
- Within a scene, copy the same light colors from shot to shot. Fixing drift later costs extra work.
- Free color mode suits stylized work; temperature mode (6500 K neutral, lower is warmer) is quick for believable sun, sunset or moonlight.

## 4. Light types and roles

Three families, usually combined:

1. **Natural:** sun, sky, surroundings. Gives ambient fill and believable reflections.
2. **Practical:** a source visible in frame, such as a lamp or glowing object. Check how much it really adds and that it doesn't break the composition.
3. **Shot lights:** unseen, motivated by story, not strict realism.

| Role | Job | Watch for |
|---|---|---|
| Key | Defines the values and mood. Any position can be key, including top or back | Decide which light is key and name it |
| Fill | Lifts lost shadow detail. Large, low exposure | Should not create its own direction. A flat HDRI can replace several fills |
| Rim | Traces the outline from behind | Too strong looks cheap |
| Kick | Small accent, often slightly warm | Stealing attention from the subject |
| Top | Faint sky tint that blends subject and environment | Becomes a second key if too bright |
| Bounce | Fakes light returning from the floor when GI is weak | Optional |
| Blocker (flag) | A dark plane that removes light | Often the cleanest fix for spill |
| Reflection light | Affects reflections only, for dark metals | Link it to the material that needs it |
| Volume light | Shapes background silhouettes through fog | Give it its own light group |

Build order: key, fill or ambient, background, rim, accents, reflection fixes, volume.

## 5. Working process

1. **Prepare for speed.** Hide heavy scatter, displacement, volume and emission. Use a low preview resolution (about 800 px on the long side is enough) and progressive rendering.
2. **Override materials with 50% gray** for value and direction. In Redshift check that the override color is truly mid-gray, because color management can shift it.
3. **Plan from references.** Note what a reference does, not just its look. Combining strengths from two to four is good practice.
4. **Spot trouble early.** Openings that reveal a background object, overlapping silhouettes, tight gaps. Leave physical space for blockers.
5. **Set the key alone** and get the values working.
6. **Add one light at a time.** Solo each one and toggle it. If you can't say what it contributes, delete it. A loud temporary color helps show where a light lands.
7. **Avoid textures on lights in the first draft.** They pull attention away from direction and value.
8. **Return to real materials.** Shiny surfaces catch far more light than gray, so rims usually need reducing.
9. **Turn heavy elements back on** and rebalance.
10. **Save versions, rest, repeat.** A first draft may take 20-40 minutes; good lighting takes many passes, often over days. If a happy accident beats the plan, change the plan.

For busy environments, divide the light list into sections: subject, foreground, midground, background, accents. Give each section one purpose. A complex setup is a stack of simple ones.

**Naming:** name every light, always. Pattern: `lgt_key_01`, `lgt_rim_L_01`, `lgt_blocker_01`, and `link_` as the prefix when it is light-linked, for example `link_center_01`. Put unusual settings in the name or an annotation.

## 6. Redshift light settings

**Area light (the default choice)**
- **Decay:** keep Quadratic. None and Linear look unreal. Leave Units on Image.
- **Intensity and exposure:** set intensity to a clean number once (often 10; also 1 or 100 depending on scale), then adjust only exposure. Brightness = intensity x 2^exposure, so +1 doubles it. This stays readable and matches exposure changes in post.
- **Spread:** the most useful control after exposure. Default is 1; start near 0.8-0.9 and tighten. About 0.5 gives a focused rim, about 0.1 a hard, stylized beam. 0 gives nothing. Lowering it raises apparent brightness, so rebalance exposure. For a top key keep it high (around 0.9), since that angle already makes many shadows. Tight spread also stops spill onto neighbors without linking.
- **Shape:** disk or rectangle, not always square. Edit size X/Y, not the scale tool. A tall thin rectangle suits a rim.
- **Visible, Bi-Directional, Normalize Intensity:** normally off. Bidirectional leaves a dark band, so duplicate and flip the light instead.
- Aim lights with a Target tag on named nulls (`focus_left`, `focus_center`, `focus_right`) and move the null to refine.

**Mesh light:** use it to make geometry light a scene. It samples directly, so it is cleaner and faster than relying on emissive material through GI. For a bulb inside glass, hide a slightly smaller mesh light inside the glass and check which way its normals face.

**Details tab (use sparingly)**
- Contribution (diffuse, reflection, volume and so on) and shadow transparency break realism and are easy to forget among 20 lights. If a light is simply too strong, lower exposure instead.
- Good uses: reflection-only lights for metal, product shots with precise client notes, volume-only accents. Label them.
- Leave GI trace depth and Affected by Refraction at their defaults.
- Caustics must be enabled on the light, the object and in render settings. They are slow and hard to art-direct; a textured spotlight is often a good fake.

**Light linking (Project tab):** prefer Include mode, since "lights only this" is easier to track. Use Exclude to remove one item. Before linking, try moving the light, reducing spread or adding a blocker.

**Infinite, spot and sun lights**
- Shadows are razor sharp by default. Raise shadow softness and judge by scene scale.
- **Gobo:** put a black and white map (leaves, a window) in a spotlight texture to imply off-screen surroundings. Soften it with the gobo softness option or by blurring the map. Keep it subtle.
- Sun and Sky rig: more control than an HDRI over sun direction, and richer than a lone infinite light.

**Dome/HDRI:** best for natural reflections and ambient fill, but flat if used alone. Pair it with directed lights. Use one map, because two can create double suns in reflections. Choose a low-contrast map when it is only fill. Check the file's color space.

**Blocker recipe**
1. Place a plane between light and unwanted area. Bend it like a barber's cape if it must wrap a body.
2. Give it a dark diffuse material (about 10-20% gray) with reflection weight 0.
3. Add a Redshift Object tag, override visibility and turn off primary ray visibility. It still casts shadows.
4. Confirm the light really passes through it: a side plane does nothing against a top light.

## 7. Light shaders

Use these when direction is right but the falloff or shape isn't. Connect to the light's color:
- **Ramp** (vertical, horizontal or radial): fades part of a light, for example to keep the head lit and darken the feet. The most useful one; it often replaces softbox textures.
- **Noise:** breaks up an even light.
- **Ramp x Noise** through a vector multiply: black removes light, white keeps it. A color layer in multiply or screen mode also works.
- **A second, colored ramp after that:** tints bright and dark parts differently.
- **Softbox texture:** best when the light will be seen in reflections.

If the graph seems not to update, refresh the render view. A copied light shares the same shader, so changing exposure in it changes both. Duplicate, reassign and rename the shader first.

## 8. Special situations

- **Fog and volume:** with an environment volume on, every light may contribute. Set volume to 0 on all of them, then enable it only where wanted. A light can exist just to put silhouettes behind the subject; raising its volume contribution (for example to 3) is fine.
- **Glowing hero object:** place an area light matching its position and angle, a small light on nearby surfaces, and a faint point light behind it for volume.
- **Water:** add tight-spread accent lights for glints, and a low light behind for reflections. For depth, place a scattering volume beneath the surface.
- **Highly reflective symmetrical object:** a few small, narrow lights above, below and beside it. Slide them slowly; tiny moves reshape the reflections.
- **Product drama:** hard, small, low-spread light from one side, most of the frame in shadow, background light kept separate.
- **Several characters:** one shared key, then an individual rim for each. Use blockers to calm bodies so faces and silhouettes win.
- **Relighting an existing shot:** keep camera and layout, delete all lights, then change direction, color and the storytelling source together.

## 9. Render passes and compositing

**Before rendering**
- Typical passes: GI, reflection, specular, SSS, volume, emission, depth and Cryptomatte, alongside beauty. Skip what won't be used.
- Use light groups for lights you may rebalance, such as `object_volume` and `bg_volume`. This avoids rendering twice, but adds some time.
- For depth, enable the camera's near and far clip planes with a range that fits the scene, for example 0 to 5000 cm. Make sure nothing needed gets clipped.

**Compositing order (any node or layer app)**
1. Start from beauty. Add chosen passes lightly in Screen mode, masked to where they help, and lower the blend. Boost, don't rebuild.
2. Use depth as a mask to adjust the background separately.
3. Use Cryptomatte to tame or lift the subject.
4. Build the look: shift the overall hue gently, treating shadows, midtones and highlights separately. Making your own grade teaches more than a downloaded LUT.
5. Shape focus with large soft masks: a touch brighter at the focal point, darker where the eye strays.
6. Glow: set the threshold, tint it slightly, and blend well down. Treat emission separately.
7. Lift pure black slightly if that suits the taste of the piece.
8. Film grain last, with the same settings on every shot in the sequence.

Use 16-bit masks or higher to avoid banding. Compare with the raw render often. View through the correct color transform.

## Problem table

| Symptom | Try, in order |
|---|---|
| Flat image | Move light off camera axis; lower fill or HDRI; tighten spread; restore counterchange |
| Eye goes to the wrong place | Reduce contrast there; blocker; fog; then raise contrast on the subject |
| Subject merges with background | Move the background object; light or darken behind; then a modest rim |
| Cheap-looking edge | Lower rim exposure; reduce size; blend with nearby values |
| Harsh, busy shadows | Enlarge the light or move it closer; raise spread; add fill |
| Black shadows, no detail | Large weak fill or flat HDRI |
| Metal looks dead | Linked reflection-only light, or a large soft shape to reflect |
| Unwanted spill | Move; tighten spread; blocker; link |
| Can't find which light causes it | Solo lights one by one |
| Good in gray, bad with materials | Reduce rims and highlights on glossy surfaces |
| Background looks pasted on | Add a background light from the same side as the key |
| Noise from emissive objects | Replace with mesh lights |
| Colors won't grade | Look for channels at 0; lower light saturation and re-render |

## Review checklist

- [ ] Can the story be said in one sentence, and does the light support it?
- [ ] At thumbnail size, does the eye land in the right place?
- [ ] In grayscale, are there clear highlights, midtones and shadows in simple shapes?
- [ ] Does the silhouette read without an overblown rim?
- [ ] Is there one believable overall direction?
- [ ] Do light sizes make sense for the subject?
- [ ] One main and one supporting color, with no empty channels?
- [ ] Does each light have a name and a reason?
- [ ] Do colors and grain match the other shots?

## Practice

Take a favorite image and analyze it four times, once each for value, direction, scale and color. Then relight a simple scene to match one of those qualities.
