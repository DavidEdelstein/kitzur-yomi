# Kitzur Shulchan Aruch Yomi — Product & Technical Specification (v1)

## 1. Product Goal & Design Philosophy
A sleek, lightweight, zero-login Progressive Web App (PWA) for daily **Kitzur Shulchan Aruch Yomi** study.
- **Core Job:** Open the app, read today's Hebrew text (with nikud and Hebrew Gematria letters) alongside the English translation (with Arabic numerals), check off Seifim or the full day, and close.
- **Architecture:** Single primary reading view with 4 compact, on-demand modals (**Search Topics**, **Progress & Catch-Up**, **Calendar Rules**, **Reading Settings**)—no heavy tab bars, no user accounts, no backend required for v1.

---

## 2. Daily Calendar & Schedule Logic
- **Year-Agnostic Hebrew-Date Table:** All 355 days of the annual cycle (`24 Tishrei` `1:1-4` through `23 Tishrei` `100:17-End`, including `15 Elul` `Klalim`) are embedded directly in the app (`KITZUR_CALENDAR`).
- **Hebrew Date Resolution:** Uses Hebcal's date converter (`https://www.hebcal.com/converter?cfg=json&date=YYYY-MM-DD&g2h=1`) with an instant offline fallback using native `Intl.DateTimeFormat('en-u-ca-hebrew')`.
- **Variable Month & Leap-Year Rules:**
  - **Short Cheshvan (`29 days`):** `19:8–13` are combined on `29 Cheshvan`; `19:14–20:7` on `1 Kislev`.
  - **Short Kislev (`29 days`):** `32:23–33:2` on `29 Kislev`; `33:3–End` on `1 Teves`.
  - **Leap Year (`Adar I`):** All 30 days of **Adar I** have **no designated daily limud**—the app displays an *Adar I Review & Catch-Up* card with quick links to review Siman 14 (Berachos & Tefillah) or browse any Siman. The standard schedule resumes on **1 Adar II** (`66:7-10`).
  - **15 Elul (`Klalim`):** Displays a dedicated card for *Klalim* with quick access to Siman 221.

---

## 3. Text Rendering & Reading Experience
- **Bilingual Text Source:** Fetches Hebrew (`he`) and English (`text`) arrays from Sefaria's public CORS-enabled API:
  `https://www.sefaria.org/api/texts/Kitzur_Shulchan_Arukh.<siman>?lang=bi&commentary=0&context=0`
- **Multi-Siman & `-E` Parsing:** Handles single-seif (`136:1`), same-siman ranges (`66:7-10`), end-of-siman (`15:7-E`), and multi-siman ranges (`107:1-108:3`).
- **Numbering:** Displays Hebrew Gematria (`א׳`, `ב׳`, `ט״ו`, `ט״ז`) on the Hebrew side and Arabic numerals (`1`, `2`, ...) on the English side.
- **Navigation:** Previous/Next day buttons, native date picker, `Today` jump button, keyboard `←` / `→` arrows, and mobile horizontal touch swipe.

---

## 4. Core Features & Modals
1. **Per-Seif Checkboxes & Two-Way Sync:**
   - Every Seif has a checkbox (`siman:seif` key in `localStorage`) and a **`☆ Review`** star flag.
   - Checking all Seifim for the day automatically marks the day **Completed** (green); clicking **Mark Completed** auto-checks/unchecks all Seifim for that view.
   - Also works seamlessly when browsing Simanim outside the Daily Yomi.
2. **Progress & Catch-Up Modal (Header `calendar-check-2` pill):**
   - Summary strip: **Days Completed**, **Day Streak** (skipping Adar I review days), and **Seifim Checked**.
   - **Month View:** Full month calendar grid (`‹` / `›` month arrows) with a **`Tap: Check Off` | `Tap: Open Day`** toggle so podcast/shiur listeners can tap multiple missed days directly on one screen without navigating away.
   - **Checklist View:** Scrollable, PDF-style list of days in the selected month (`Date • Hebrew Date • Siman:Seif`) with checkboxes for rapid same-screen catch-up plus an `Open →` button per row.
   - **Year View:** 52-week contribution-style heatmap; tapping any square jumps to that date.
   - **Flagged for Review (`★`)** & **Simanim with Checked Seifim** quick-jump chips.
3. **Super Table of Contents & Keyword Search (`Search Topics 1–221`):**
   - Instant keyword search across 6 major categories (*Morning & Prayer*, *Charity & Ethics*, *Kosher & Berachos*, *Shabbos*, *Holidays*, *Family & Mourning*) plus direct Siman number jump (`1–221`).
4. **Reading Settings (`Settings`):**
   - **Display Layout:** `Side by Side` (2-column at all widths), `Stacked`, `עברית`, `English`.
   - **Text Size:** `S`, `M`, `L`, `XL`.
   - **Color Themes:** `Light`, `Sepia` (high-contrast), `Slate` (cool mid-dark), `Dark`.
   - **Daily Study Reminder:** Time picker + in-app/browser notification while open + 1-click **Add to Calendar (.ics)** recurring daily reminder export.
5. **Calendar Rules (`Rules`):** Explains the `*` (short Cheshvan/Kislev) and `**` (Adar I leap-year review) rules.

---

## 5. Persistence & PWA Deployment
- **Local Persistence (`localStorage`):**
  - `kitzur_yomi_prefs_v1` (layout, theme, font size)
  - `kitzur_yomi_learned_v1` (completed ISO dates)
  - `kitzur_yomi_seif_progress_v1` (`siman:seif` check-offs)
  - `kitzur_yomi_flagged_v1` (`siman:seif` review stars)
  - `kitzur_yomi_reminder_v1` (reminder toggle, time, last fired date)
  - `kitzur_yomi_siman_cache_v1` (offline cache of up to 40 recently fetched Simanim)
- **PWA Bundle (`kitzur-yomi-pwa.zip`):** Includes `index.html`, `manifest.json`, `sw.js` (network-first Service Worker), `icon.svg`, `icon-192.png`, `icon-512.png`, and `README.md` for static hosting on GitHub Pages.
