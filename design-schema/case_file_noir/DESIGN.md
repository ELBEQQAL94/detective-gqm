```markdown
# Design System: The Noir Dossier

## 1. Overview & Creative North Star
**Creative North Star: "The Analog Forensic"**

This design system is not a mere interface; it is a digital crime scene. We are moving away from the "app-like" cleanliness of modern mobile design and toward a tactile, editorial experience that feels like a cold case file spread across a mahogany desk. 

The aesthetic breaks the standard digital template by embracing **intentional brutality and structural honesty**. We achieve this through extreme high contrast, the absolute rejection of rounded corners (0px radius across the board), and a "layered evidence" layout philosophy where elements overlap as if tossed onto a table.

---

## 2. Colors & Tonal Depth
The palette is rooted in the "Midnight" spectrum—a series of deep charcols and ink-blacks that provide a heavy, atmospheric base.

### The Palette (Material 3 Derived)
- **Background:** `#131313` (The void of an unlit alleyway)
- **Primary:** `#FFFFFF` (The harsh glare of an interrogation lamp)
- **Primary Fixed (Accent):** `#B22A27` (Dried blood / Redacted ink)
- **Tertiary Fixed (Metal):** `#775A19` (Aged brass casings)
- **Surface Tiers:**
    - `surface-container-lowest`: `#0E0E0E` (Deepest shadows)
    - `surface-container-high`: `#2A2A2A` (Charcoal paper stock)

### The "No-Line" Rule
**Borders are forbidden.** To section content, designers must use tonal shifts. A "Dossier Card" (`surface-container-high`) should sit atop the `background` without a stroke. The boundary is defined by the value shift alone. This mimics physical objects overlapping in low light.

### The "Grain & Ink" Rule
To escape the "flat" look, use the `primary-fixed-dim` (#8F0E12) as a subtle gradient wash for CTAs. Avoid digital perfection; if possible, apply a subtle noise texture (2-3% opacity) over `surface` containers to simulate the grain of high-ISO film or pulp paper.

---

## 3. Typography: The Mechanical & The Bold
The typography strategy creates a tension between the **Mechanical** (the evidence) and the **Dramatic** (the narrative).

- **Display & Headline (Epilogue):** This bold, sans-serif is your "Title Card." Use `display-lg` for chapter starts and `headline-md` for primary navigation. It should feel like a newspaper headline from 1948—authoritative and immovable.
- **Body & Labels (Space Grotesk):** While modern in construction, Space Grotesk’s monospaced-adjacent rhythm mimics the look of a mechanical typewriter. 
    - **Body-md:** Use for clue descriptions and dialogue.
    - **Label-sm:** Use for timestamps and "Case File" metadata.
- **Hierarchy Note:** Use `on-surface-variant` (`#C6C6C6`) for secondary information to ensure the `primary` white text feels like a punch in the dark.

---

## 4. Elevation & Depth
In this system, depth is not achieved through light; it is achieved through **Tonal Layering**.

- **The Layering Principle:** Treat the screen as a stack of physical papers. Use `surface-container-lowest` for the base "desk" and `surface-container-highest` for active "files" or "clues."
- **Ambient Shadows:** Shadows must be "Inky." Use the `on-background` color as the shadow tint at 8% opacity with a massive 40px-60px blur. This creates a "smudge" effect rather than a traditional shadow, making elements look like they are floating just above the surface.
- **The "Ghost Border" Fallback:** If a tactile edge is needed for a button or input, use `outline-variant` at 20% opacity. It should look like a faint graphite pencil line, not a digital stroke.
- **Brass Accents:** Use the `tertiary` (`#FFDEA5`) and `tertiary-fixed` (`#775A19`) for interactable metal elements, like toggle switches or "fastenings" on the UI.

---

## 5. Components

### Buttons
- **Primary:** High-contrast white (`primary`) background with black (`on-primary`) text. 0px border radius. Bold Epilogue caps.
- **Secondary:** Transparent background with a `tertiary-fixed` (Brass) ghost border (20% opacity).
- **Tactile State:** On press, the button should shift to `primary-fixed-dim` (#8F0E12), simulating a blood-red ink stamp.

### Input Fields
- **Styling:** Underline only. Use the `outline` token for the bottom border. 
- **Active State:** The label should jump to the `primary-fixed` (Red) color, mimicking a typewriter's ribbon shifting to red for emphasis.

### Cards & Evidence Blocks
- **Constraint:** No dividers. Use `surface-container-low` for the card body. 
- **Asymmetry:** Shift the internal padding of cards (e.g., `padding-left: 24px`, `padding-right: 16px`) to create an off-kilter, frantic feel that suits the noir genre.

### Additional Component: "The Redaction"
- **Use:** To hide "locked" content or spoilers. 
- **Style:** A solid block of `on-surface` black. On hover/interaction, the block dissolves (using a noise-mask transition) to reveal the text in `spaceGrotesk`.

---

## 6. Do’s and Don'ts

### Do
- **Use 0px Radius:** Everything is sharp. Curves suggest comfort; this system is about tension.
- **Embrace Negative Space:** Let the "charcoal" breathe. Noir is defined as much by the shadows as the light.
- **Overprint Type:** Allow `display` type to slightly overlap images or other containers to create an editorial, "pasted-down" look.

### Don't
- **Don't use standard shadows:** No "Drop Shadow: 0 2px 4px." It looks cheap. Use large, diffuse, low-opacity ink smudges.
- **Don't use icons for everything:** In a noir world, words have weight. Use text labels in `label-sm` (Space Grotesk) instead of generic icon buttons.
- **Don't use pure blue/green:** All "Success" states should be handled via typography and white light; "Error" states must use the `error` (`#FFB4AB`) or `primary-fixed` (Red) tokens. Blue has no place in this alleyway.