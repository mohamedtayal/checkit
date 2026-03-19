```markdown
# Design System: Festive Elegance & Tonal Depth

This design system is a high-end, editorial approach to the digital Eid al-Fitr experience. It rejects the "templated" look of utility apps in favor of a signature visual identity characterized by atmospheric depth, luxurious typography, and a "No-Line" philosophy. It is designed to feel like a premium physical invitation—warm, intentional, and culturally resonant.

---

### 1. Creative North Star: "The Celestial Nocturne"
The Creative North Star for this system is **The Celestial Nocturne**. We are not just building a functional interface; we are evoking the quiet majesty of the night sky before the Eid moon is sighted. 

To achieve this, the design breaks the traditional rigid grid. We embrace **intentional asymmetry**, where high-quality illustrations of lanterns or crescents might bleed off the edge of the screen, and **layered surfaces** that mimic the physical stacking of fine cardstock. The goal is "Digital Craftsmanship"—every element must feel like it was placed by a human hand, not a layout engine.

---

### 2. Color & Atmospheric Surface
The palette transitions from the deep, observant silence of the night (`surface`) to the celebratory glow of the Eid morning (`primary`).

#### The "No-Line" Rule
**Explicit Instruction:** Designers are prohibited from using 1px solid borders to define sections. Boundaries must be defined solely through background color shifts or tonal transitions. To separate a card from the background, move from `surface` to `surface-container-low`. To highlight a featured section, use `surface-bright`. Lines are a crutch; let the color do the work.

#### Surface Hierarchy & Nesting
Treat the UI as a series of physical layers. Use the Material tiers to create depth:
*   **Base Level:** `surface` (#041329) – The infinite night sky.
*   **Secondary Level:** `surface-container-low` (#0d1c32) – Large structural sections.
*   **Interactive Level:** `surface-container-highest` (#27354c) – Floating cards or interactive elements.

#### Glass & Gradient Signature
*   **The Golden Glow:** Use a linear gradient from `primary` (#e9c349) to `on_primary_container` (#9e7e00) for main CTAs to simulate the flicker of a lantern.
*   **Glassmorphism:** For top navigation bars or floating action buttons, use `surface_container` with a 70% opacity and a `20px` backdrop blur. This allows the richness of the background patterns to bleed through, softening the interface.

---

### 3. Typography: The Editorial Voice
We use a high-contrast pairing to balance tradition with modernity.

*   **Display & Headlines (`notoSerif`):** This is our "Editorial" voice. Use `display-lg` for festive greetings. The serif nature conveys history and prestige. Use `primary` or `on_surface` color tokens.
*   **Body & Labels (`manrope`):** Our "Functional" voice. This clean sans-serif ensures high legibility on dark backgrounds. 
*   **Intentional Scale:** Do not fear large type. A `display-md` headline followed by a `body-sm` caption creates a sophisticated, boutique feel that mimics high-end magazine layouts.

---

### 4. Elevation & Depth: Tonal Layering
Traditional drop shadows are often too harsh for a "Festive" aesthetic. We use light and tone to create lift.

*   **The Layering Principle:** Instead of a shadow, place a `surface-container-lowest` (#010e24) element inside a `surface-container-high` (#1c2a41) area to create a "recessed" look.
*   **Ambient Shadows:** For floating elements (like an Eid Gift Card), use a shadow with a 40px blur, 0% spread, and an opacity of 6%. The shadow color must be a dark navy (#010e24), never pure black, to maintain the "Nocturne" atmosphere.
*   **The Ghost Border Fallback:** If a boundary is strictly required for accessibility, use `outline_variant` (#44474d) at 15% opacity. It should be felt, not seen.

---

### 5. Components & Primitives

#### Buttons (The "Jewel" Components)
*   **Primary:** A gradient fill (`primary` to `on_primary_fixed_variant`) with a `xl` (3rem) corner radius. Typography should be `title-sm` in `on_primary`.
*   **Secondary:** A "Ghost" style with a `outline` token at 20% opacity. 

#### Cards & Lists (The "Paper" Philosophy)
*   **Forbid Dividers:** Use vertical white space (Spacing `8` or `10`) to separate list items. 
*   **Rounding:** All cards must use `lg` (2rem) or `xl` (3rem) corner radii. This softness communicates warmth and welcome.
*   **Pattern Integration:** Apply a subtle Islamic geometric pattern (SVG) at 5% opacity as a background fill for cards in the `surface-variant` color.

#### Input Fields
*   **State:** Use `surface-container-highest` for the input background. Upon focus, the border should not change color; instead, the background should shift to `surface-bright` to "illuminate" the field.

#### Signature Component: The "Lunar Progress"
A custom circular progress tracker using the `primary` gold to show the moon phase or days remaining until Eid, utilizing a soft glow (outer glow effect) to mimic moonlight.

---

### 6. Do’s and Don’ts

#### Do
*   **Do** use asymmetrical layouts. Let an illustration of a lantern hang from the top right while text is anchored to the bottom left.
*   **Do** use the `24px+` (lg/xl) corner radius consistently to maintain the "Soft Festive" feel.
*   **Do** utilize `primary_fixed_dim` for text on dark backgrounds to ensure it feels like "Antique Gold" rather than harsh yellow.

#### Don’t
*   **Don't** use 1px solid lines. They break the immersive, organic feel of the celebration.
*   **Don't** use pure white (#FFFFFF) for body text. Use `on_surface_variant` (#c5c6cd) to reduce eye strain and maintain the "Nocturne" mood.
*   **Don't** crowd the screen. This system thrives on "Breathing Room." If a screen feels full, increase the spacing from `5` to `8`.

---

### 7. Spacing & Rhythm
The spacing scale is built on a 0.35rem base to create non-standard, rhythmic gaps.
*   **Container Padding:** Always use `spacing-6` (2rem) or `spacing-8` (2.75rem) for side margins. Standard 16px margins feel too "utility."
*   **Section Gaps:** Use `spacing-12` (4rem) to separate major content blocks, allowing the background depth to be appreciated.