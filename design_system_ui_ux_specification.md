# Design System & UI/UX Specification: SolisGrid

## 1. Visual Direction & Aesthetic Principles
* **Aesthetic Tone:** Architectural, clean, precision-engineered, and calm. Avoid clichéd "green leaves, bright blue skies, and clipart suns." Treat solar hardware like high-end consumer electronics (referencing *Apple*, *Polestar*, and *Linear*).
* **Whitespace Ratio:** Maintain 35–40% open whitespace on marketing sections to communicate trust, clarity, and modernity.
* **Surface Depth:** Use subtle 1px borders and soft diffused shadows rather than heavy drop shadows or cluttered gradients.

---

## 2. Color System (Design Tokens)

### Neutrals (Surfaces & Typography)
| Token Name | Hex Code | Usage |
| :--- | :--- | :--- |
| `bg-canvas` | `#F8FAFC` | Primary page background (Cool Alabaster) |
| `bg-surface` | `#FFFFFF` | Cards, calculator containers, modals |
| `bg-subtle` | `#F1F5F9` | Secondary card fills, input backgrounds, pill badges |
| `bg-obsidian` | `#0F172A` | Dark hardware showcase sections, footer, high-contrast cards |
| `border-default` | `#E2E8F0` | Standard 1px card and divider borders |
| `text-primary` | `#0F172A` | Primary headings and high-emphasis copy |
| `text-secondary` | `#475569` | Body paragraphs, descriptions, metadata |
| `text-muted` | `#94A3B8` | Placeholders, disabled labels, captions |

### Brand & Semantic Accents
| Token Name | Hex Code | Usage |
| :--- | :--- | :--- |
| `accent-solar` | `#F59E0B` | Primary brand accent, active step indicators, solar generation nodes |
| `accent-solar-hover` | `#D97706` | Hover/pressed state for solar accent elements |
| `accent-emerald` | `#10B981` | Battery charged status, monthly savings highlights, uptime badges |
| `accent-emerald-bg` | `#ECFDF5` | Soft tint background for positive ROI/savings badges |
| `status-warning` | `#EF4444` | High load alert (>85% inverter capacity) in calculator/app |

---

## 3. Typography Scale
* **Primary Font Family:** `Plus Jakarta Sans` (Headings & Display) — tight tracking (`-0.025em` to `-0.03em`) for a sharp, geometric tech feel.
* **Secondary Font Family:** `Inter` (Body, UI Controls & Data) — clean legibility with `font-variant-numeric: tabular-nums` enabled for all wattage, currency, and percentage figures.

| Style Role | Font | Size (Desktop / Mobile) | Weight | Line Height | Letter Spacing |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Display H1** | Plus Jakarta Sans | `56px` / `36px` | Bold (700) | `1.10` | `-0.03em` |
| **Section H2** | Plus Jakarta Sans | `40px` / `28px` | SemiBold (600) | `1.15` | `-0.025em` |
| **Card H3** | Plus Jakarta Sans | `22px` / `18px` | SemiBold (600) | `1.30` | `-0.015em` |
| **Body Large** | Inter | `18px` / `16px` | Regular (400) | `1.60` | `0em` |
| **Body Default** | Inter | `15px` / `14px` | Regular (400) | `1.55` | `0em` |
| **UI Label / Pill** | Inter | `13px` / `12px` | Medium (500) | `1.20` | `+0.02em` |
| **Data Metric** | Inter (Tabular) | `32px` / `24px` | Bold (700) | `1.10` | `-0.02em` |

---

## 4. Layout Grid & Spacing System
* **Base Unit:** Strict `8px` spatial grid (`4px`, `8px`, `16px`, `24px`, `32px`, `48px`, `64px`, `96px`, `128px`).
* **Desktop Frame (`1440px`):**
  * Max Container Width: `1240px` centered (`100px` outer margins).
  * Columns: `12` columns with `24px` gutter.
* **Mobile Frame (`390px`):**
  * Container Padding: `20px` left and right.
  * Columns: `4` columns with `16px` gutter.

---

## 5. Core UI Component Specifications

### Buttons
* **Primary CTA Button:**
  * Fill: `#0F172A` (Obsidian) with `#FFFFFF` text (or `#F59E0B` Solar Amber with `#0F172A` bold text on dark sections).
  * Padding: `14px 28px` | Border Radius: `9999px` (Full Pill).
  * Hover State: Subtle scale (`1.01`) + background shift to `#1E293B`.
* **Secondary Ghost Button:**
  * Fill: `#FFFFFF` | Border: `1px solid #E2E8F0` | Text: `#0F172A`.
  * Padding: `14px 24px` | Border Radius: `9999px`.

### Interactive Appliance Cards (Calculator)
* **Default State:** `#FFFFFF` fill, `1px solid #E2E8F0` border, `16px` border radius, `20px` internal padding. Shows monochrome Lucide icon (`24px`), appliance title, wattage subtitle, and quantity stepper (`- 0 +`).
* **Selected State (`quantity >= 1`):** `2px solid #0F172A` border, soft `#F8FAFC` fill, active amber badge showing total watts for that appliance.

### Form Inputs & Sliders
* **Input Fields:** Height `48px`, `12px` border radius, `1px solid #CBD5E1` border. Focus state applies `2px solid #0F172A` ring without shifting layout.
* **Range Sliders:** Track height `6px` (`#E2E8F0`), active fill (`#F59E0B`), circular thumb `20px` (`#FFFFFF` with `2px solid #0F172A` and `0 2px 6px rgba(15,23,42,0.15)` shadow).

---

## 6. Recommended Figma Setup Checklist
1. **Create Local Variables:** Add all Color and Spacing tokens listed above into Figma Variables so you can toggle Light/Dark hardware cards effortlessly.
2. **Iconography:** Use a single consistent stroke-weight icon library (**Lucide Icons** or **Phosphor Regular** at `1.75px` stroke).
3. **Auto Layout Everything:** Build every card, button, navbar, and calculator row using Figma Auto Layout so resizing from `1440px` desktop to `390px` mobile takes minutes.
4. **Interactive Prototyping:** Use Figma Component Variants for the Appliance Stepper (`0`, `1`, `2+`) and Payment Toggle (`Outright` vs. `Monthly`) so reviewers can click through your prototype live.