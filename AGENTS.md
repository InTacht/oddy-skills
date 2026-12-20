# oddy-skills Agent Guide

Concise instructions for coding agents discovering, installing, and using the 10 MIT-licensed art-direction skills in this repository.

## Install Commands

```sh
# List all available skills
npx skills add InTacht/oddy-skills --list

# Install one skill globally and non-interactively
npx skills add InTacht/oddy-skills --skill <folder> -g -y

# Install all 10 skills globally
npx skills add InTacht/oddy-skills -g -y
```

## Style Selection Matrix

| User Intent | Skill Folder | Visual Summary |
| :--- | :--- | :--- |
| Pearl-white glass 3D with warm apricot glow | `accent-glass` | Frosted translucent faces, clear rounded rims, soft orange accent |
| Flat cobalt + translucent frosted pane (front view) | `cobalt-frost-icons` | Electric-blue backplate blurred behind milky periwinkle glass |
| Matte rounded 3D clay in deep blue and gold | `cobalt-gold-icons` | Soft satin cobalt bodies with golden-yellow functional parts |
| Chunky 2.5D glowing emerald/cyan studio objects | `emerald-icon-studio` | Left-facing angled forms, crisp edges, subtle rim highlights |
| Studio product photography in real materials | `gallery-fintech-3d` | Gallery-white lighting, ceramic, marble, brushed gold, frosted glass |
| Flat sticker-style icons with black ink contours | `ink-pop-icons` | White faces, black ink outlines, periwinkle depth, yellow/pink accents |
| Fine technical outline icons with orange spot color | `orange-outline-icons` | Thin dark linework, wide white faces, flat peach depth planes |
| Hand-painted marbled 3D objects with brushwork | `painted-fintech-3d` | Visible dry-brush pigment, orange focal accents, violet shadows |
| Softly inflated sky-blue 3D UI icons | `soft-blue-icons` | Airy molded sky-blue forms with icy highlights and coral action cues |
| Glossy vinyl toy-like orange 3D objects | `tangerine-studio-icons` | Satin-molded tangerine shells, cream/yellow details, navy apertures |

## Usage Rules

1. Always inspect the skill's bundled reference image (`assets/` or `references/`) before generating artwork and pass it to the image generator when supported.
2. Follow the exact camera angle, lighting direction, and palette rules inside `<folder>/SKILL.md`.
3. Keep backgrounds clean (transparent or as specified in the skill's `SKILL.md`) with zero unrequested logos, text, or floor shadows.
4. Machine-readable metadata and previews live at `https://oddy.ink/assets/skills/manifest.json` and `https://oddy.ink/llms.txt`.
