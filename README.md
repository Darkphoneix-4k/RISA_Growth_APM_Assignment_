# RISA Labs Growth APM Assignment — Challenge B (Sponsorship Growth)

**Candidate:** Paresh Kumar Behera  
**Track:** Challenge B — Maximizing Pre-Festival Sponsorship Cash Collected  
**Selected Tier-1 City:** Bengaluru, India  
**Festival Case:** CampusFest 2025 (April 12–13, 2025; 85-day acquisition window: Jan 15 – Apr 10, 2025)

---

## 1. Submission Contents

```text
RISA_Growth_APM_Submission/
├── RISA_Growth_APM_Strategy_Deck_Paresh_Kumar_Behera.pdf   # Part 1: 3-Slide Growth Strategy Deck
├── growth_center_app/
│   └── index.html                                          # Part 2: Working Analytics Dashboard, Task Manager & AI Copilot
└── README.md                                               # Research, Assumptions, Calculations, Setup & Limitations
```

---

## 2. How to Run the Growth Center App (Part 2)

1. **Zero-Setup Local Launch:** Double-click `growth_center_app/index.html` to open it in any modern browser (Chrome, Edge, Safari, Firefox). No build step or paid backend is required.
2. **Optional Live Gemini LLM Integration:** By default, the embedded **AI Growth Analyst & Copilot** runs on a deterministic, live-state analytical engine grounded directly in the deduplicated `CampusFest 2025` JSON dataset. If you wish to route queries through a live Gemini model, paste a free Google AI Studio Gemini API key into the top bar of the Copilot pane.
3. **Interactive Evaluator Testing:**
   - **Point-in-Time Snapshot Control:** Change the **Snapshot Date (IST EOD)** selector in the top navigation bar (e.g., from `2025-02-15` to `2025-04-12` to `2025-04-20`) to verify that future outcomes never leak into historical views and that the revised target plan (`2025-03-15`) activates on schedule.
   - **Live Pipeline Edits:** Open **Tab 2 (Live Pipeline & Deal Editor)** to add a new sponsor deal, move stalled `negotiating` deals to `partner_confirmed`, edit INR values, or toggle UTR bank-receipt verification—all KPI cards, funnel bars, and AI Copilot answers update dynamically and persist in `localStorage`.
   - **Human-in-the-Loop Copilot Workflow:** Ask the AI Copilot to *"Create a follow-up task for Riya Kapoor to close the 8 negotiating cash deals"*, click **Confirm & Add to Task Manager**, and inspect **Tab 3 (Execution & Action Manager)**.

---

## 3. Data Hygiene, Deduplication & Governance Rules Applied

Per the `Sponsor Dataset (1).xlsx` field guide, the following data engineering rules are enforced in both our Slide 1 calculations and the Growth Center application:

1. **Import-Retry Deduplication (6 duplicate rows removed):**
   - `Sponsor interactions`: 953 raw rows &rarr; **950 unique** `interaction_id` records (3 duplicates removed).
   - `Brand qualification`: 434 raw rows &rarr; **433 unique** `history_id` records (1 duplicate removed).
   - `Opportunity history`: 230 raw rows &rarr; **228 unique** `history_id` records (2 duplicates removed).
2. **Full-State Snapshot Filtering (`Asia/Kolkata`, `+05:30`):**
   - Entity states (`Brand qualification`, `Opportunity history`, `Targets`) are resolved by taking the latest record where `effective_at <= selected_cutoff`.
   - Filtering at festival opening (`2025-04-12 10:00:00 IST`) prevents post-festival status changes (such as 10 `unreviewed` brands flipping to `dormant` between April 12 and April 20) from leaking into pre-festival metrics.
3. **Entity Granularity & Metric Integrity:**
   - **Brands vs. Contacts vs. Attempts:** Repeated outreach attempts (`attempt_id`) or multiple contacts (`contact_id`) under one `brand_id` are never double-counted as new brands (180 unique brands across 270 contacts).
   - **Cash vs. In-Kind Separation:** Out of 24 confirmed deals (₹22,40,000 total reported value), **20 deals (₹20,00,000)** are `cash` and **4 deals (₹2,40,000)** are `in_kind`.
   - **Confirmed Commitment vs. Bank Receipt:** `confirmed_value_inr` represents reported partnership value, not verified bank wire receipt. Our dashboard tracks UTR bank verification separately.

---

## 4. Quantitative Funnel Calculations & Assumptions (Slide 1)

### Historical Baseline (`CampusFest 2025` as of `2025-04-12 10:00 IST`)
- **Total Target Brands:** 180 across 6 industries (*Food & Beverage: 37, Consumer Products: 36, Mobility: 36, Education: 35, Media: 35, Personal Care: 1*).
- **Positive Reply Brands:** 74 brands (41.1% of target brands; 79 positive reply events).
- **Meetings Held:** 60 brands (81.1% of positive-reply brands).
- **Qualified Brands:** 60 brands (**beat** revised goal of 55; launch goal was 40).
- **Opportunities Created:** 58 deals (₹44,65,000 total proposed pipeline value).
- **Confirmed Partnerships:** 24 deals (**missed** revised goal of 28):
  - **20 Cash Deals:** ₹20,00,000 total (Mean: ₹1,00,000; Median: ₹95,000; Range: ₹50,000 – ₹2,00,000).
  - **4 In-Kind Deals:** ₹2,40,000 total (*Harbor Beverages ₹1.00L, Bramble Threads ₹60k, Bramble Wellness ₹45k, Bramble Collective ₹35k*).
- **Channel Split Discovery:**
  - **Warm & Inbound (`SC02 Warm Partner Introductions`, `SC04 Partner Interest Form`, `SC05 Creator Network Referrals`):** Touched 44 brands &rarr; 36 qualified &rarr; **24 confirmed deals (₹20,00,000 cash + ₹2,40,000 in-kind)**.
  - **Cold Outbound & Revival (`SC01 Brand Discovery Email`, `SC03 Brand Leader LinkedIn`, `SC06 Past Conversation Revival`):** Touched 141 brands &rarr; 24 qualified &rarr; 33 opportunities &rarr; **0 confirmed deals (₹0)**.
- **Median Close Velocity:** **10.13 days** from opportunity creation to `partner_confirmed`.

### Forward Projections (Bengaluru Tier-1 Strategy)
- **Base Case (₹29,70,000 Collected Cash):** Scales prospects to 220 (increasing warm/inbound share from 24% to 45%), converts 95 positive replies &rarr; 72 qualified / 70 cash proposals &rarr; 30 signed cash deals @ ₹1,10,000 avg ACV (₹33.00L signed) &times; 90% pre-fest bank collection rate.
- **Stretch Target (₹49,87,500 Collected Cash):** Scales prospects to 280 (57% warm/inbound via creator & alumni referral bounties), converts 135 positive replies &rarr; 100 qualified / 96 cash proposals &rarr; 42 signed cash deals @ ₹1,25,000 avg ACV (₹52.50L signed) &times; 95% pre-fest collection rate via the 7-day Advance Wire Accelerator.

---

## 5. Prioritization Framework (Slide 2)

Initiatives are scored using **RICE**:
$$	ext{RICE} = rac{	ext{Reach} 	imes 	ext{Impact} 	imes 	ext{Confidence}}{	ext{Effort (Person-Weeks)}}$$

1. **Outcome-Guaranteed App-Install & QR-Gate Packages (RICE: 81.0)** — *Double Down*
2. **Early-Bird "Advance Wire" Cash Accelerator (RICE: 76.5)** — *Double Down*
3. **Creator & Alumni Warm-Intro Sprint (RICE: 64.0)** — *Double Down*
4. **Hiring-as-a-Service Hackathon Tracks (RICE: 31.5)** — *Test & Cap at 5 tracks*
5. **Mass Cold Email & Broad LinkedIn Automation (RICE: 6.0)** — *Reject / Kill*

---

## 6. Tools Used & Known Limitations

- **Tools Used:** Python (`pandas`, `weasyprint`) for data deduplication, cohort/funnel modeling, and generating the 3-slide vector PDF; Vanilla HTML5/CSS3/ES6 JavaScript (`localStorage` persistence + optional Google Gemini API integration) for a zero-dependency, instantly runnable Growth Center web app.
- **Known Limitations:**
  1. **Observational Attribution Only:** `Sponsor activations` links 3 confirmed partners (*Beardo, Mosaic Mobility, Maple Devices*) to attendee campaigns (`C03, C04, C07`), which records association rather than causal attendee lift.
  2. **Bank Receipt Verification:** Because the source workbook contains no bank ledger, initial UTR verification defaults to `Pending` until confirmed by the finance owner in the dashboard.
  3. **Client-Side Persistence:** Prototype edits persist in browser `localStorage`; deploying to multi-user production would connect the identical JSON schema to Supabase/PostgreSQL.
