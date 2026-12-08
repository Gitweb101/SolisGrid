# Product Requirements Document (PRD): SolisGrid

| Metadata | Details |
| :--- | :--- |
| **Product Name** | SolisGrid Web Platform & Companion App |
| **Version** | 1.0 (Portfolio Flagship Build) |
| **Status** | Ready for Wireframing & UI Design |
| **Target Platforms** | Responsive Web (Desktop 1440px, Mobile 390px) & iOS/Android Companion Concept |

---

## 1. Problem Statement & Goals
### Problem Statement
Prospective solar buyers face three major friction points when shopping online:
1. **Technical Confusion:** Customers do not know how many kVA or kWh they need to run their home or office.
2. **Opaque Pricing:** Most providers hide pricing behind mandatory phone calls, leading to high bounce rates.
3. **Trust Deficit:** Customers worry about battery lifespan, installation quality, and post-installation support.

### Product Goals
* **Simplify System Sizing:** Enable users to calculate their exact power needs using everyday appliances rather than electrical formulas.
* **Drive Qualified Leads:** Convert website visitors into scheduled site inspections through transparent pricing and financing options.
* **Showcase Product Ecosystem:** Demonstrate seamless integration between SolisGrid hardware and the live mobile monitoring app.

---

## 2. Functional Requirements & User Flows

### Flow 1: High-Converting Landing Page
* **Navigation Bar:**
  * Left: SolisGrid Wordmark + Icon.
  * Center Links: *Home Solutions*, *Business*, *Hardware*, *How It Works*.
  * Right CTA: Primary button *"Calculate Your Setup"*.
* **Hero Section:**
  * Headline: *"Uninterrupted 24/7 Power. Zero Generator Noise."*
  * Subheadline: *"Custom-sized hybrid solar and lithium storage systems installed in 48 hours. See your exact system size and savings in 60 seconds."*
  * Quick-Start Widget: Property Type toggle (*Home* / *Business*) + Monthly Fuel & Utility Spend slider + *"Get Instant Estimate"* button.
  * Visual: Clean architectural showcase of a wall-mounted SolisGrid inverter and sleek battery stack.
* **Trust & Metrics Strip:**
  * Key proof points: *4,500+ Installations*, *99.98% System Uptime*, *10-Year Battery Warranty*, *48-Hour Deployment*.
* **Hardware Bento Grid:**
  * Card 1: **SolisCore Hybrid Inverter** (Seamless 10ms auto-switchover—computers and ACs never blink).
  * Card 2: **SolisVault LiFePO4 Battery** (Modular 5kWh–30kWh stackable storage with 6,000+ charge cycles).
  * Card 3: **SolisOS Mobile App** (Real-time solar vs. grid monitoring and remote load control).
  * Card 4: **24/7 Proactive Diagnostics** (Automated cloud health checks before you ever notice an issue).

### Flow 2: Interactive Energy & Savings Calculator (Core UX Feature)
* **Step 1: Select Your Appliances (Visual Grid)**
  * Interactive cards with `+` / `-` counters for common appliances:
    * Inverter Air Conditioner (1.5HP) — `1,200W`
    * Refrigerator / Freezer — `250W`
    * Home Office Setup (Laptops, Monitors, Wi-Fi) — `300W`
    * LED Lighting & Fans — `200W`
    * Smart TV & Entertainment — `180W`
    * Water Pump (1HP) — `750W`
  * Sticky Summary Bar showing **Total Running Load (Watts)** and **Recommended Backup Hours** slider (`6 hrs`, `12 hrs`, `24 hrs`).
* **Step 2: Recommended System & Pricing Breakdown**
  * Displays tailored package name (e.g., **SolisGrid Home Pro — 5kVA Inverter + 10kWh Battery**).
  * **Payment Toggle:** Switch between **Outright Purchase** (includes 10% discount) and **Flexible Monthly Plan** (e.g., 12 or 24 months).
  * **ROI Comparison Card:** Visual bar comparing *Current Monthly Fuel/Grid Spend* vs. *SolisGrid Monthly Savings* and *Estimated Payback Period*.
* **Step 3: Book a Free Site Inspection**
  * Clean date picker and morning/afternoon time-slot selector.
  * Minimal form inputs: Full Name, Phone Number / WhatsApp, City/Neighborhood.
  * Confirmation screen with instant quote summary PDF download option.

### Flow 3: Companion Mobile App (Post-Installation UX)
* **Live Power Flow Dashboard:**
  * Animated node diagram showing power flowing between **Solar Panels (3.4 kW)** $\rightarrow$ **Home Load (1.8 kW)** $\rightarrow$ **Battery Storage (92% Charged)**.
* **Smart Load Control:**
  * Toggle switches for heavy circuits (*Air Conditioning*, *Water Heater*) with an *"Auto-Shed Below 25% Battery"* automation rule.

---

## 3. Non-Functional & UX Requirements
* **Accessibility:** Minimum WCAG AA contrast ratios (`4.5:1` for body text); full keyboard navigation and clear focus states on all calculator toggles.
* **Performance Feel:** Zero page reloads between calculator steps; instant numerical updates using tabular figures (`tabular-nums`).
* **Mobile Responsiveness:** Calculator sticky summary bar docks cleanly at the bottom of mobile viewports (`390px`) for thumb-friendly interaction.