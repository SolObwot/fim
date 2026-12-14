# Design System Specification: Forest Inventory Manager (FIM)

## 1. Visual Philosophy & Aesthetic Direction
The **Forest Inventory Manager (FIM)** interface balances editorial sophistication with rugged, field-ready utility. It pairs high-contrast, classic serif display typography with crisp, modern sans-serif UI controls and warm, organic neutrals. The aesthetic evokes trust, scientific precision, and environmental stewardship without resorting to overly saturated "tech-green" clichés.

* **Key Characteristics:** Editorial serif headings, warm alabaster/stone surfaces, deep canopy greens, hairline structural borders, and subtle top-edge color coding for operational modules.

---

## 2. Color Palette

### Core Surfaces
| Token | Hex | Usage |
| :--- | :--- | :--- |
| `--bg-canvas` | `#F6F5EF` | Primary page background (warm stone/alabaster) |
| `--bg-surface-elevated` | `#FBFBF8` | Card surfaces and top navigation bar |
| `--bg-surface-subtle` | `#EFECE4` | Footer surface and secondary tinted sections |
| `--bg-hero-overlay` | `rgba(12, 31, 21, 0.72)` | Deep forest gradient overlay ensuring white text legibility over photography |

### Brand & Accent Colors
| Token | Hex | Usage |
| :--- | :--- | :--- |
| `--brand-forest-deep` | `#0F2A1D` | Primary dark green, hero anchor, primary text |
| `--brand-forest-mid` | `#1C4230` | Interactive hover states, SeedTrace card top border |
| `--brand-moss-btn` | `#E4E8D5` | Primary CTA button fill over dark hero imagery |
| `--brand-moss-btn-text` | `#142B1E` | Text and icon color inside primary hero button |
| `--accent-earth-amber` | `#8F6B3E` | Field Operations / Plantation card top accent border |
| `--accent-slate-teal` | `#244F4B` | Carbon MRV card top accent border |

### Text & Border Neutrals
| Token | Hex | Usage |
| :--- | :--- | :--- |
| `--text-primary` | `#14231B` | Headings, card titles, primary action links |
| `--text-secondary` | `#46544D` | Body copy, card descriptions |
| `--text-muted` | `#637069` | Uppercase eyebrow labels, metadata |
| `--border-hairline` | `#DCDAD1` | Card outlines, button borders, horizontal dividers |

---

## 3. Typography

The typographic hierarchy relies on a high-contrast pairing between a traditional editorial serif and a clean geometric/humanist sans-serif.

### Font Families
* **Display & Headings (`--font-serif`):** `'Newsreader'`, `'Playfair Display'`, `'Georgia'`, serif — *Tightly tracked, medium-to-regular weight, conveying institutional authority.*
* **UI, Body & Labels (`--font-sans`):** `'Inter'`, `'Plus Jakarta Sans'`, system-ui, sans-serif — *High legibility at small sizes with crisp numerals.*

### Type Scale
| Role | Font Family | Size (Desktop) | Line Height | Weight | Letter Spacing |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Hero Display (`H1`)** | Serif | `64px` (`4rem`) | `1.05` | `400` | `-0.025em` |
| **Section Title (`H2`)** | Serif | `32px` (`2rem`) | `1.2` | `400` | `-0.015em` |
| **Card Title (`H3`)** | Serif | `28px` (`1.75rem`) | `1.2` | `400` | `-0.01em` |
| **Footer Heading (`H4`)** | Serif | `20px` (`1.25rem`) | `1.3` | `400` | `-0.01em` |
| **Hero Lead Copy** | Sans-serif | `18px` (`1.125rem`) | `1.5` | `400` | `0em` |
| **Body / Card Copy** | Sans-serif | `14px` (`0.875rem`) | `1.6` | `400` | `0em` |
| **Eyebrow / Kicker** | Sans-serif | `11px` (`0.6875rem`) | `1.4` | `600` | `0.08em` (Uppercase) |
| **Button / Action Link** | Sans-serif | `13px` (`0.8125rem`) | `1.0` | `600` | `0.01em` |

---

## 4. Layout & Spatial Architecture

### Grid & Containers
* **Max Content Width:** `1280px` centered with `48px` horizontal padding on desktop (`24px` on mobile).
* **Platform Grid:** 3-column equal-width CSS Grid (`grid-template-columns: repeat(3, 1fr)`) with `24px` gutter gap. Collapses to 1 column below `900px`.
* **Footer Grid:** 2-column asymmetric or balanced split (`repeat(2, 1fr)`) with `48px` gap.

### Vertical Rhythm
* **Top Navigation Bar:** Fixed/sticky `64px` height.
* **Hero Banner:** Full-bleed width, minimum height `440px`, generous internal padding (`72px` top/bottom).
* **Main Platform Section:** `64px` top padding, `80px` bottom padding.
* **Footer Section:** Separated by a `1px solid #DCDAD1` top border, `48px` top/bottom padding.

---

## 5. Component Specifications

### 5.1 Top Navigation Bar
* **Background:** `#FBFBF8` with `1px solid #DCDAD1` bottom border.
* **Brand Lockup (Left):** Bold sans-serif acronym **`FIM`** (`15px`, weight `800`, `#14231B`) paired with regular title `Forest Inventory Manager` (`13px`, weight `400`, `#46544D`), separated by `10px`.
* **Navigation Links (Right):** Horizontal list (`Platform`, `Contact`) with `28px` gap, `13px` font size, `#14231B`.
* **Secondary Portal Button:** Outlined pill/rounded rectangle (`border-radius: 4px`), `1px solid #DCDAD1`, padding `8px 14px`, background `#FFFFFF`, featuring right-upward external arrow (`↗`).

### 5.2 Hero Section
* **Background Treatment:** Full-bleed aerial forestry photography overlaid with a directional linear gradient (`linear-gradient(90deg, rgba(11, 29, 20, 0.92) 0%, rgba(11, 29, 20, 0.65) 55%, rgba(11, 29, 20, 0.25) 100%)`) so the left text column has maximum contrast while the forest road remains visible on the right.
* **Primary CTA Button:**
  * Background: `#E4E8D5`
  * Text: `#142B1E` (`13px`, SemiBold)
  * Padding: `12px 20px`
  * Border Radius: `4px`
  * Icon: Downward anchor arrow (`↓`) spaced `16px` from label.

### 5.3 Platform Module Cards
Each card represents a core operational pillar and follows a strict internal anatomy:
* **Container:** Background `#FBFBF8`, border `1px solid #DCDAD1`, `border-radius: 4px`, padding `24px`.
* **Top Accent Rule:** A `2px` solid top border distinguishing the module domain:
  * *Nursery Operations:* `#1C4230` (Deep Forest Green)
  * *Field Operations:* `#8F6B3E` (Warm Earth Amber)
  * *Carbon Monitoring:* `#244F4B` (Deep Slate Teal)
* **Card Anatomy (Top to Bottom):**
  1. **Eyebrow Label:** Uppercase sans-serif (`11px`, `#637069`), optional status tag separated by a middle dot (`· PREVIEW`).
  2. **Module Title (`H3`):** Serif (`28px`, `#14231B`), `8px` top margin, `12px` bottom margin.
  3. **Description:** Sans-serif (`14px`, `#46544D`), `28px` bottom margin.
  4. **Card Footer Action:** Separated by a `1px solid #E6E4DC` horizontal rule (`16px` top padding). Flex row (`justify-content: space-between`) with bold action text (`Open SeedTrace` / `Explore Plantation`) and a crisp diagonal arrow (`↗`).

### 5.4 Footer
* **Background:** `#EFECE4`
* **Structure:** Two-column layout (`About FIM` on left, `Contact` on right).
* **Inline Action Link:** Underlined semi-bold text (`Existing clients can open the client portal ↗`) in `#14231B`.

---

## 6. Interactive States & Motion
* **Card Hover:** Subtle elevation (`transform: translateY(-2px)`), border darkens slightly to `#BDBAB0`, and the diagonal arrow (`↗`) translates `2px` up and right (`transition: all 180ms ease-out`).
* **Hero CTA Hover:** Background shifts from `#E4E8D5` to `#F2F4E8`.
* **Focus Rings:** `2px solid #1C4230` with `2px` offset for keyboard accessibility.