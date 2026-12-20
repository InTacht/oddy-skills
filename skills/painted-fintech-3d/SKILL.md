---
name: painted-fintech-3d
description: Generate original hand-painted, marbled Blender-style 3D illustrations for mobile onboarding, security and success states, empty states, and small feature icons. Use for a single transparent asset or matched sets with orange focal accents and violet secondary planes.
---

# Painted Fintech 3D

Inspect the bundled visual reference at `assets/painted-objects.png` before rendering. Use its geometry, pigment scale and composition as the visual anchor. Translate the reference into the warm orange-and-violet palette below. Generate the requested artwork using the available image generator. Return a prompt alone when the user requests a prompt.

## Shape and finish

- Start with a familiar physical object. Preserve the cutout that identifies it, such as a lock shackle, basket handle, or bell mouth. Give paper a crisp fold and thin visible edge. Give cast objects thicker rims and small bevels. Keep large faces open enough to show the paint.
- Pose the object as if suspended. Use a near-front orthographic view, a glimpse of the top and right faces, and a slight diagonal gesture suited to the subject. The moodboard's bell tips at the mouth and its key hangs diagonally. Preserve gravity for upright subjects such as candlesticks.
- Paint broad, uneven fields around the volume. Let a second, neighboring pigment break through in a few overlapping dry-brush streaks, dragged swaths or scumbled patches. Carry one patch around an edge. Keep the cutout and focal mark clean. Avoid all-over speckles, fine marble veins and repetitive procedural clouds.
- Light from upper left with one large soft source. Keep a broad satin highlight on the lit bevel and a colored shadow on the side face. Darken the inside of holes and the contact between touching pieces. Keep the floating silhouette clear of a floor, cast-shadow oval or tile.

## Color palette

| Color | Apply it to |
| --- | --- |
| Focal orange `#F76B15` | The first-read feature, such as the active candle, top security or disc passing through a filter |
| Violet `#62439A` | A secondary plane, turned edge, handle or underside |
| Apricot `#FAA483` | Warm scuffs and lit ridges over orange |
| Pale lavender `#C3B2D1` | A cool body plane or lighter pigment over violet |
| Warm ivory `#FFF3E3` | An open face, pale paper or negative-space separation |
| Deep plum `#311D41` | A narrow recess or the deepest side shadow |

Use two main local colors per object and one related highlight. Make orange primary through placement and saturation. A mostly ivory basket with one orange certificate can give orange more emphasis than a fully orange basket. For a naturally warm object such as a bell, allow a larger orange field and vary it with apricot. Keep status semantics when specified. Use the user's approved asset or palette override throughout a set.

## Choose detail for the placement

- **Onboarding or feature hero.** Use one large object with up to two subordinate elements when they explain an action. For a basket, tuck a pair of securities inside its opening. Expose one bevel, one broad patch of broken color and a few close-up brush marks.
- **Verification or success.** Choose one unmistakable symbol with a readable profile, such as a key or a thick folded tick. Check it on the intended light or dark stage. Adjust a disappearing edge with a lighter painted plane. Keep the background transparent unless requested.
- **Empty state or inline spot.** Reuse an approved object for the same meaning, as the moodboard reuses the calendar for scheduled activity. At 48 px, retain the identifying gap and one readable paint transition. Remove hairline markings and detached ornament. Scale a thin object by optical weight so it holds its own beside a dense one.

## Produce a matched set

1. Map each label to a distinct silhouette and identify the one detail that conveys its purpose. Trade Ideas uses three candle bodies with visible wicks. Baskets uses an arched handle framing securities. Screeners uses a wide funnel bowl narrowing to a stem, with a single disc passing through.
2. Render the first subject with a square canvas, roughly 15% clear margin per side and true alpha transparency by default. Supply the reference sheet to the renderer as style guidance when supported. Describe the subject, pose, orange focal area, violet secondary plane, paint marks and lighting explicitly.
3. Use the first satisfactory result as the visual reference for each sibling. Keep light direction, bevel softness, paint-mark scale, apparent size and visual weight consistent. Export each subject as an individual transparent PNG unless the user requests another arrangement.
4. Inspect large and at intended display size. Check for a readable silhouette, open gaps, clean alpha edges and a visible change of plane under the paint. If the surface looks like smooth molded plastic, introduce a broad directional pigment break. If it looks muddy at mobile size, merge small strokes into one larger patch. Regenerate the affected subject while retaining the established set reference.
