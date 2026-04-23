# Design System Document: Architectural Editorial

## 1. Overview & Creative North Star: "The Ethereal Monolith"
This design system is built for 'Beyond Habitat' to transcend the traditional digital grid. Our Creative North Star is **"The Ethereal Monolith"**—a philosophy that balances the grounded, tactile nature of architecture with the airy, expansive feeling of light-filled spaces. 

To achieve a "premium" feel, we move away from standard structural templates. Instead, we utilize **intentional asymmetry**, vast amounts of white space (or "beige space"), and high-contrast typography scales. The goal is to make every page feel like a curated spread in a high-end architectural monograph. We do not "box" content; we allow it to breathe and interact with the environment.

---

## 2. Colors: Tonal Depth & The "No-Line" Rule
The palette is rooted in organic materiality. We use a warm, earthy spectrum to mimic stone, clay, and light.

*   **Primary (`#94442e`):** Our Terracotta accent. Used sparingly for high-impact moments, CTAs, and meaningful highlights.
*   **Surface (`#fdf9f4`):** Our Beige canvas. This is the "air" in the design.
*   **Neutral/Text (`#1c1c19`):** Our Warm Grey. Used for high-readability and grounding the airy layout.

### The "No-Line" Rule
**Explicit Instruction:** Designers are prohibited from using 1px solid borders to section off content. Traditional dividers are replaced by:
1.  **Background Shifts:** Transitioning from `surface` to `surface-container-low` to define a new content area.
2.  **Negative Space:** Using the spacing scale to create mental boundaries.
3.  **Ghost Borders:** If a boundary is functional (e.g., an input), use `outline-variant` at 15% opacity.

### Surface Hierarchy & Nesting
Treat the UI as stacked sheets of fine textured paper. 
*   **Base:** `surface` (The foundation).
*   **Lowered:** `surface-container-low` (Subtle inset areas for secondary info).
*   **Raised:** `surface-container-highest` (Used for floating elements or "top-level" focus).

### Signature Textures
For hero sections and primary buttons, do not use flat fills. Utilize a **Signature Gradient**: a soft linear transition from `primary` (#94442e) to `primary-container` (#b35c44) at a 45-degree angle. This adds a "soul" to the color, mimicking the way light hits a terracotta tile.

---

## 3. Typography: Editorial Authority
We pair the intellectual rigor of a serif with the functional clarity of a modern sans-serif.

*   **The Display Voice (Newsreader/Playfair):** Used for `display` and `headline` scales. This is our architectural statement. It should be typeset with slightly tighter letter-spacing (-2%) to feel modern and authoritative.
*   **The Functional Voice (Manrope):** Used for `title`, `body`, and `labels`. This provides a clean, technical counterpoint to the romanticism of the serif.

**Scale Interpretation:**
*   **Display-LG (3.5rem):** Used for hero statements. High impact, minimal words.
*   **Body-LG (1rem):** Our standard for narrative text. Ensure a line height of at least 1.6 to maintain the "airy" feel.
*   **Label-SM (0.6875rem):** All-caps with 10% letter-spacing for technical data points or architectural specs.

---

## 4. Elevation & Depth: Tonal Layering
In this system, "Elevation" does not mean shadows; it means light and layering.

*   **The Layering Principle:** To lift a card, place a `surface-container-lowest` (#ffffff) object on a `surface-container` (#f1ede8) background. The contrast in "cleanliness" creates a natural lift.
*   **Ambient Shadows:** If a floating element (like a mobile nav or a light-box) requires a shadow, it must be the "Architecture Shadow": `0px 24px 48px -12px`, color: `on-surface` at 6% opacity. It should feel like a soft glow of occlusion, not a dark drop-shadow.
*   **Glassmorphism:** For navigation bars and floating action elements, use a `surface` color with 80% opacity and a `24px` backdrop-blur. This allows the architectural photography underneath to bleed through, maintaining the "Airy" mood.

---

## 5. Components: Refined Utility

### Buttons: The "Monolith" Button
*   **Primary:** A gradient fill (`primary` to `primary-container`) with `on-primary` text. No border. Radius: `DEFAULT` (0.25rem).
*   **Secondary:** No fill. A "Ghost Border" of `outline` at 20% opacity. Text in `primary`.
*   **Interaction:** On hover, the primary button should subtly scale (1.02) rather than just changing color.

### Navigation: The "Floating Lintel"
*   Desktop navigation should be a centered, floating bar using the Glassmorphism rule. 
*   Avoid a full-width header. Treat the navigation as a floating tool that rests on the architecture.

### Cards & Lists: The "Whitespace Divider"
*   **Forbid standard dividers.** 
*   Separate list items with a 32px vertical gap. 
*   Use a small `label-sm` numeral (e.g., 01, 02, 03) in `primary` to denote list hierarchy rather than a line.

### Inputs: The "Ghost Input"
*   Text inputs should have no background. Only a bottom border using `outline-variant` at 40% opacity. 
*   Focus state: The bottom border transitions to 100% `primary` opacity with a 2px thickness.

---

## 6. Do’s and Don’ts

### Do:
*   **Do** use asymmetrical layouts (e.g., a headline on the left, an image offset to the right).
*   **Do** prioritize high-quality architectural photography as a core "UI element."
*   **Do** use `surface-container-lowest` to highlight the most important interactive cards.
*   **Do** let text run long and thin (column-style) like a magazine.

### Don’t:
*   **Don't** use 100% black. Use `on-surface` (#1c1c19) for all text to maintain warmth.
*   **Don't** use rounded corners larger than `lg` (0.5rem). Architecture is about structure; excessive roundness feels too "tech/startup."
*   **Don't** use standard "card shadows." Use tonal shifts and white space to separate ideas.
*   **Don't** crowd the edges. A minimum of 40px padding on mobile and 120px on desktop is required for the "Airy" feel.