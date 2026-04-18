```markdown
# Design System Documentation

## 1. Creative North Star: "The Precision Canvas"
This design system is built upon the philosophy of **The Precision Canvas**. For Ory Digital, we move beyond the generic "SaaS aesthetic" to create a high-end editorial experience. The goal is to convey professional authority through intentional white space, rhythmic asymmetry, and a rejection of traditional UI crutches like borders and heavy shadows.

We treat the interface as a physical gallery space—spacious, structured, and quiet—where the content is the exhibit and the `#12B5FF` accent acts as the guided path for the user’s eye. By utilizing tonal layering instead of lines, we create a digital environment that feels "built" rather than "assembled."

---

## 2. Color & Tonal Architecture
The palette is rooted in a sophisticated light-mode spectrum that favors breathability and depth over flat containers.

### The Color Tokens
- **Primary Pulse:** `primary_container` (#12B5FF). This is our signature high-energy blue. Use it sparingly for primary actions and critical highlights.
- **Surface Foundation:** `surface` (#FAF8FF) is our default canvas. It is intentionally off-white to reduce eye strain and provide a premium, "paper-like" feel.
- **The Typography Stack:** `on_surface` (#131B2E) for primary headers and `on_surface_variant` (#3E4851) for secondary text.

### The "No-Line" Rule
**Strict Mandate:** Designers are prohibited from using 1px solid borders to section off content. Sectioning must be achieved through:
1.  **Background Shifts:** Transitioning from `surface` to `surface_container_low` (#F2F3FF) to define a new content block.
2.  **Whitespace:** Using the spacing scale to create clear mental groupings.

### Surface Hierarchy & Nesting
Treat the UI as stacked sheets of fine material. To create depth without shadows:
- **Level 1 (Base):** `surface` (#FAF8FF)
- **Level 2 (In-page Section):** `surface_container_low` (#F2F3FF)
- **Level 3 (Interactive Card):** `surface_container_lowest` (#FFFFFF) placed on top of a lower-tier surface.

### The "Glass & Gradient" Rule
To elevate the "Modern" requirement, use **Glassmorphism** for floating elements (like navigation bars or hovering menus).
- **Effect:** Apply `surface` at 80% opacity with a `24px` backdrop blur.
- **Gradients:** For primary CTAs, use a subtle linear gradient from `primary` (#006590) to `primary_container` (#12B5FF) at a 135-degree angle to add "soul" and dimension.

---

## 3. Typography: The Editorial Voice
We use **Manrope** for its geometric purity and modern professional tone.

### Typographic Scales
- **Display (Large/Medium):** 3.5rem / 2.75rem. Use for hero sections. Set letter-spacing to `-0.02em` to create a "tight" editorial look.
- **Headline (Small/Medium):** 1.5rem / 1.75rem. These should be bold and authoritative.
- **Body (Large):** 1rem. This is the workhorse. Ensure a line-height of `1.6` for maximum readability and a "spacious" feel.
- **Label (Medium):** 0.75rem. Use All-Caps with `0.05em` letter-spacing for utility labels to differentiate them from body text.

**Hierarchy Strategy:** Distinguish headers not just by size, but by tonal weight. Use `on_surface` for headlines and `on_surface_variant` for body text to create a natural visual flow.

---

## 4. Elevation & Depth: Tonal Layering
Traditional drop shadows are often a sign of lazy design. In this system, we prioritize **Tonal Layering**.

- **The Layering Principle:** Place a `surface_container_lowest` (#FFFFFF) card on a `surface_container` (#EAEDFF) background. The subtle contrast creates a natural "lift" that feels high-end and intentional.
- **Ambient Shadows:** Shadows are only permitted for "floating" functional elements (Modals, Popovers).
    - **Specs:** `Y: 20px, Blur: 40px, Color: rgba(19, 27, 46, 0.06)`. 
    - The shadow color must be a tinted version of `on_surface`, never pure black.
- **The Ghost Border Fallback:** If a container absolutely requires a boundary for accessibility (e.g., an input field), use the **Ghost Border**: `outline_variant` (#BDC8D2) at **20% opacity**.

---

## 5. Components

### Buttons (The Interaction Pulse)
- **Primary:** Background `primary_container` (#12B5FF), Text `on_primary_container` (#004363). Roundedness: `lg` (0.5rem). Use the subtle gradient mentioned in Section 2 for hero CTAs.
- **Secondary:** Background `surface_container_high`, Text `on_surface`. No border.
- **Tertiary:** Text `primary` (#006590) with no background. Hover state uses a 5% opacity `primary` fill.

### Cards & Lists
- **The Rule of No Dividers:** Never use horizontal lines to separate list items or card sections. Use `1.5rem` to `2rem` of vertical whitespace or a change in background tone (`surface_container_low`).
- **Cards:** Always use `surface_container_lowest` (#FFFFFF) with a `xl` (0.75rem) corner radius.

### Input Fields
- **Styling:** Use `surface_container_low` as the background fill. No bottom line or full border.
- **States:** On focus, the background shifts to `surface_container_lowest` and a 2px "Ghost Border" of `primary_container` appears at 40% opacity.

### Navigation (The Glass Bar)
- **Styling:** Use the Glassmorphism rule (Section 2). Positioned with a top-offset to feel "detached" and modern rather than pinned to the edge.

---

## 6. Do’s and Don’ts

### Do
- **Embrace Asymmetry:** Align text to the left but allow imagery or accents to "break" the grid to the right to create an editorial feel.
- **Respect the Breath:** If you think there is enough whitespace, add 20% more. High-end design requires "empty" space to let the "important" elements shine.
- **Use Tonal Stacking:** Always check if a background color change can replace a border.

### Don’t
- **Don’t use 1px Borders:** They clutter the interface and make the design look "templated."
- **Don’t use Pure Black Shadows:** They look "muddy." Always tint your shadows with the primary text color.
- **Don’t Overuse the Blue:** #12B5FF is a "Strong Pulse." If used everywhere, it loses its power. Keep it for intent-driven actions.
- **Don't use Dividers:** Avoid the "line-heavy" look of 2010-era professional software. Use space to organize.

---

## 7. Signature Elements
To finalize the Ory Digital identity, every 4th or 5th section should utilize a **"Primary Flood."** This involves a full-width background of `primary_container` with `on_primary_container` text. This provides a rhythmic "reset" for the user and reinforces brand authority through bold color usage.```