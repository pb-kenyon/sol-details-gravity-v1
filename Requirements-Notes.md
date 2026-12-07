# Requirements Notes: Solicitation Details › Bidding Requirements

PlanetBids Agency Hub · Functional Detail Screen · Last updated 11/24/2026

Canvas: Solicitation Details (Bidding Requirements row + "Bidding Requirements states" row).

---

## Real-world solicitation data (Metabase)

Live dashboard of the production data researched for this redesign: **https://reports.planetbids.com/dashboard/137** ("Solicitation Details Redesign: Real-World Solicitation Data", collection "Claude Created - Not Validated").
Rolling last-24-month windows (pre-bid details: all solicitations). Questions covered, and what each informed:
- Pre-bid meeting location/details length → Additional details 1,000 characters, 3-row auto-grow.
- Prospective bidder changes and pre-bid attendance → Participation card first on Prospective Bidder Details.
- Internal notification emails per solicitation (and distribution) → Internal Notifications list, Move to Own Card at 6+.
- Internal notification lists with personal email domains → candidate "not on your agency's domain" warning.
- Owner's agent length → 2-row auto-grow, 100 characters (proposed).
- Restrictions by type and classifications per restricted solicitation → compact Restrictions lists on Distribution.
- Preferences, preference programs per solicitation, most used codes → compact Eligibility Preferences list; "Local" in the stored list = Prefer Local.
Notes: preferences are stored as a comma list on the bid (the bidpreference table has no rows in the window); restriction types 1 and 2 are unlabeled in the data; no email addresses are shown. Figures are not validated by Data/Analytics.

---

## 0. Mode rule (Kenyon, 10/26/2026)

Read Only and Edit Mode render the **same controls**. The only input difference is read-only/disabled vs enabled, except for approved exceptions. Never swap a control for a text value (or the reverse) between modes.

Applied on Bidding Requirements:

| Control | Read Only | Edit Mode |
|---|---|---|
| `Input`, `Select`, `DatePicker`, `Text Area` | `read-only` (Gravity `State = Read Only`) | enabled |
| `Radio Group`, `Checkbox` | `disabled` (no Read Only state exists, see G-4) | enabled |
| Bond format `Toggle` | `disabled` | enabled |
| Edit-only functions: delete / remove buttons, Add (+) buttons, "Edit" and "Edit in [page]" buttons and links, Scheduler buttons (all pages) | **hidden** (approved exception, Kenyon 10/28/2026) | visible, enabled |
| Q&A due on | plain label + value text in both modes (not an Input): echoed from the Q&A page, edited there | same |

Edit-only functions audit (10/28/2026), now hidden in Read Only: Bidding Requirements: Scheduler buttons (3), "Edit in Q&A" link, Remove Attachment, Add Attachment, Edit buttons for Preferences, Classifications and Groups. Distribution & Admin: Remove Email, Add Email, "Edit in Overview", "Edit in Bidding Requirements". Overview: Solicitation administrator "Edit in Distribution & Admin" icon link. No edit-only functions on the other pages (placeholder pages). Not changed: Tool Bar Edit (enters Edit Mode), Title Bar record actions, Find Vendors / Send Email / Export (Read Only actions).

Tool Bar button dividers (Kenyon 10/28/2026): 1px Border/Subtle divider (the token Gravity's Toolbar uses natively) between adjacent Tool Bar buttons and on every button edge that faces non-button content; none on the Tool Bar's outer edges. Dividers and spacing are drawn on a plain 48px cell inside each Toolbar.Item, because inline style on the Toolbar.Item x-import did not render; Toolbar.Filler's native divider is turned off so the right-side group's left divider isn't doubled. Border/Very Subtle was tried first and was not visible on Surface/L3. Spacing: 16px between the Back divider and the Solicitation type, 16px between the Solicitation type and the Stage chip (the Stage chip's own left padding is removed: ◐ override on `Chip`, padding-left 0, Kenyon 10/28/2026).

Conflicts elsewhere on the canvas: Overview's Categories and Special Notices cards switch from a sorted list (Read Only) to a search + checkbox list (Edit Mode). Under this rule they need either the same control in both modes or a recorded approved exception.

## 0b. Fixed-data field width (Kenyon, 10/26/2026)

Inputs for fixed-format data (date, time, date + time) are only as wide as their longest value, plus room for any internal button.

| Field | Longest value | Width |
|---|---|---|
| Date (`DatePicker`) | 12/31/2026 (10ch) | 10ch + Input padding (Space-L × 2) + Space-S + 2rem trigger button + 2px border. Same width in Read Only. |
| Time (Time Picker placeholder) | 12:00 PM PT (11ch) | 11ch + the same padding and 2rem button allowance. The Time Picker's internal button is unverified (Figma-only component). |
| Q&A due on (read-only echo) | 12/31/2026 12:00 PM PT (22ch) | 22ch + padding, no button. |

`ch` is measured at the Input text size (Text-L Regular), so widths track the type scale. All widths cap at 100% of the card.

**New gap G-9: embedded labels longer than the data.** At these widths the floating label truncates with an ellipsis: "Scheduled for publish on" (and possibly "Submissions due on *") no longer fits. The full label is still the accessible name, but it's visually cut off. Options: (a) shorter labels (copy change), (b) `Label Position = Above` from the Figma `Input` (not in the React library), (c) let the label set a minimum width (breaks this rule). Needs a ruling. *Owner: Design System (Kenyon).*

## 0c. Time format deviation (review comment, 10/26/2026)

Times use the mask **hh:mm xm zzz** (02:00 PM PST), per review. This conflicts with the Data Formatting Standards page: hour not padded (2:00 PM) and generic timezone (PT). Needs a ruling: update the standard, or revert this page. Applied to every time on Bidding Requirements, including the Q&A due on echo, so the page uses one format. Field widths: time 12ch + icon allowance; Q&A due on 23ch.

## 0d. Scheduler (review comment, 10/26/2026)

**Scheduler-only fields (Kenyon, 11/18/2026; replaces the 10/26 date and time inputs and the collapsible conflict alert).** Every field set with the Scheduler (Scheduled for publish on, Submissions due on, Pre-bid meeting date and time) is set **only** through the Scheduler modal; there are no date or time inputs. No value: Edit Mode shows only a "Schedule" button (outline `Button`, text + `grid` icon, accessible name "Schedule [field]"); Read Only shows "Not scheduled". With a value: the date and time as read-only text, "MM/DD/YYYY h:mm AM/PM TZ" (e.g. 11/24/2026 2:00 PM PST), followed by the Schedule button (Edit Mode only, edit-only functions rule). Conflict: an Attention `Chip`, Style = Minimal, "Possible conflict" (accessible name "Possible scheduling conflict") right of the Schedule button, wrapping below only when the row is too narrow; no details and no expand (Kenyon, 11/18/2026); the details are in the Scheduler. New conflicts are still announced in the page live region. Applies everywhere the Scheduler is used.


Each date/time pair in Key Dates (Scheduled for publish on, Submissions due on, Pre-bid meeting date and time) has its own **Scheduler** button to the right of its inputs: icon-only `ButtonIcon` (outline, md, icon `grid`), accessible name and tooltip "Open Scheduler for [field]", disabled in Read Only (Kenyon, 10/26/2026: icon-only, and distinct from the DatePicker calendar icon and the time field clock icon). A Scheduler sets only its own pair. Q&A due on has none: it's a read-only echo, scheduled on the Q&A page. It opens a Gravity `Modal` with two steps: (1) a month calendar where each day shows its count of other scheduled events as text plus a heat fill (Open, Light 1 to 2, Busy 3 to 4, Heavy 5+; fills from Positive-Very-Subtle, Attention-Subtle, Attention); (2) the chosen day's slots as `CardSelector` radios listing existing events: **30-minute slots covering all 24 hours** (12:00 AM to 11:30 PM). The list opens scrolled to the start of business hours (08:00 AM, assumed); the user can scroll earlier or later and pick any slot. Slots outside business hours are labelled "Outside business hours" (text, not color) and dimmed slightly with tokens: Background/Subtlest fill and Text/Secondary time label (not opacity, so contrast holds; busy fill takes precedence). A dashed divider (role="separator", named "Business hours start/end, [time]") separates the groups at 08:00 AM and 05:00 PM. G-15: Gravity `Divider` has no dashed style; built from Border/Subtle. Picking a slot that already has events shows a Warning `Alert`. **Use This Time Slot** sets that row's date and time, then returns focus to that row's Scheduler button.

Gaps and open questions:
- G-10: Gravity has no inline calendar or calendar heatmap component; the day grid is native buttons styled only with Gravity tokens. Figma `Date Picker/Calendar` has no load or heatmap state. *Owner: Design System.*
- G-11: Load thresholds, which events count (submissions due, Q&A due, pre-bid meetings; which solicitations and staff) and the agency's business hours (assumed 08:00 AM to 05:00 PM; source: agency settings?) are undefined. Slot length is 30 minutes (decided 10/26/2026). Sample data only.
- Decided 10/26/2026: **double booking is allowed.** There is no business rule to block it; legitimate use cases exist. Busy slots, the slot Alert and the manual-entry conflict Alert only warn, and their copy says booking is still allowed.
- G-14: Busy slots should use **Background/Alert Subtlest**, which is not a Gravity token. Semantic: Color has Attention, Warning, Negative, Positive, Brand Subtlest and plain Subtlest. Background/Warning Subtlest stands in (matches the Warning Alert on booked slots); one CSS variable to swap. *Owner: Design System (Kenyon).* Busy slots also show their event count, so the fill is never the only cue.
- G-13: Should the Q&A page's Q&A due on get a Scheduler too (there, not here)?
- Modal footer: Back to Calendar (text), Cancel (secondary), Use This Time Slot (primary). `Modal.Footer` stretches buttons to equal width, so the Footer Button Placement left cluster for the tertiary action is not achievable with the React component.
- **Conflict check on manual entry.** Whenever a Key Dates date or time changes, by typing or picking a date, the page checks the same event data the Scheduler uses. If the slot holds events from other solicitations, a collapsed conflict alert appears below that row's inputs (progressive disclosure): warning icon and "Possible scheduling conflict" left, chevron right. Activating it (native `button`, `aria-expanded`, `aria-controls`) expands the details naming the time, date and clashing events, plus an **Open Scheduler** button that opens that row's Scheduler. G-16: Gravity `Alert` has no collapsible variant; built to the Alert, Type = In-line, Status = Warning spec from tokens with real `Icon` and `Button`. Shown in Edit Mode only; it's validation feedback, not saved data. New conflicts are announced through the page live region. A conflict means another event in the same 30-minute slot (a typed time is rounded down to its slot, e.g. 02:10 PM falls in 02:00 PM); the real rule (same hour, overlapping window, per team) is part of G-11. Sample defaults show conflicts on Submissions due on (02:00 PM PST, 11/24/2026) and Scheduled for publish on.
- Keyboard: day buttons are tab stops; arrow-key roving across the grid is not built.

## 0e. Spacing hierarchy (Kenyon, 10/26/2026; base raised to 16px the same day)

Vertical spacing steps 4px per level of the content hierarchy (gestalt proximity), **starting at 16px** between stacked items. The more related, the tighter.

| Level | Token | Used for on Bidding Requirements |
|---|---|---|
| 1 | 16px `Space-L` | Related items under a sub-header: Pre-bid meeting details, General Attachments rows, Bid Bond, Payment and Performance Bond; a date/time row to its conflict alert; wrapped rows |
| 2 | 20px `Unit-20` | Fields within a card section. GAP G-18: no semantic `Space` token for 20px; the primitive `Unit-20` is used |
| 3 | 24px `Space-XL` | Sections within a card |

Inside a single field (label or legend to its control, control to its helper text) stays 4px `Space-XS`: field anatomy, not a gap between items. The 16px base also clears the floating Input labels, so the earlier label-overlap risk (G-17) is resolved. Card-to-card gutters stay 24px. Overview still uses the older 24px field stack.

## 0f. Response format (Kenyon, 10/26/2026)

Response format has exactly three options: **Electronic Only**, **Paper Only**, **Electronic & Paper**. Required; one choice per solicitation. Because there are 3 or fewer options, it is a Radio Group, not a dropdown (Gravity rule). Resolves open item OI-3. Sample default: Electronic Only. Open question: does the choice drive other fields (e.g. hide Response file / Cost file uploads when Paper Only, or require a physical submission address)? Not yet specified.

## 0g. Pre-bid meeting Additional details: production data (Metabase, 10/26/2026)

Production has **no separate Additional details field**. The closest is `agencydb_dbo.bid.prebidmtglocation` (varchar 1024; the app caps entry at 500 characters), one free-text field that today holds the address, virtual-meeting links and instructions together. Bids with a pre-bid meeting and text, last 24 months (n = 8,369):

| Metric | Characters |
|---|---|
| Average | 113 |
| Median | 69 |
| 75th / 90th / 95th / 99th percentile | 123 / 290 / 389 / 499 |
| Max | 500 (the app limit) |

- 33% are 50 characters or fewer, 46% are 51 to 150, 12% are 151 to 300, 9% are over 300. 1.4% are at or near the 500 cap, so some users run out of room.
- 24% use line breaks; 26% contain a virtual-meeting link or credentials (URL, Zoom, Teams, Webex, meeting ID, passcode); 66% contain a street address.
- All-time figures are nearly identical (n = 44,092; average 114; median 76).

Design implications (proposed, not decided): with the address split into Meeting address, Additional details will usually be shorter than today's combined text. A 3-row Text Area covers the median-to-75th-percentile case; it should grow or scroll beyond that. Open questions: keep the 500-character limit (and show a character counter near it)? Should virtual-meeting links get their own field when Remote and Hybrid are defined (26% of entries contain one)? Migration: how existing combined text maps to Meeting address versus Additional details.

Each General Attachments entry is one row: [Attachment label] [Required] [Remove]. The row never wraps; the label field shrinks.

### General Attachments: production data and placement (Kenyon, 10/26/2026)

Source: Metabase data lake, `bidgeneralattachmentlabel` (one row per attachment label) joined to `bid`; non-draft solicitations issued in the last 24 months (n = 23,041).

- **It is a response type in the data.** `bid.bidresponsetypeids` value `3` = General attachments: every solicitation with attachment labels has it, and none without labels do. It is also the most-used response type (59% of solicitations).
- **Count per solicitation, when enabled (n = 13,678):** median 2, average 3.5; 75th percentile 5, 90th 8, 95th 10, 99th 15; maximum 62. One label: 41%; 1 to 5: 77%; 1 to 8: 90%; 1 to 10: 95%.
- **Required:** on average 68% of a solicitation's labels are marked Required.
- **Label length:** the longest label per solicitation has a median of 23 characters (95th percentile 70).
- **"Normal" for layout:** 1 to 5 rows. Design must still hold at 10 (95th percentile) and must not break at 60+, because there is no limit.

**Placement rule:** the General attachments checkbox stays in the Response types group (it is a response type, and every checkbox there behaves the same: checking it reveals its detail section). Detail sections follow the checkbox order: Bid Bond, then General Attachments. General Attachments is the last section in Response Requirements, so a growing list only lengthens the card downward and never moves the Bid Bond or any other control. No inner scroll area (a nested scroll region inside a card is a keyboard and screen-reader trap and hides rows from review).

### Pre-bid meeting Location (Kenyon, 10/26/2026; resolves the former open item OI-2)

- Location label and its Radio Group (On-site / Remote / Hybrid) sit on one row.
- **On-site** shows Meeting address (required). **Remote** shows Meeting link (required, URL) in place of the address. **Hybrid** shows both. Changes are announced.
- Meeting link is published to vendors with the solicitation: it must be an attendee join link, never host credentials or a host key. Production data shows 26% of today's combined pre-bid text already contains a link or meeting credentials (section 0g). Open: URL validation rules, and whether a separate passcode field is needed.
- Switching Location keeps both values for the session; which values are saved when Location is On-site or Remote is open (same question as None on Restrictions).

## 0h. Bond Items (Kenyon, 10/26/2026)

Every bond uses one **Bond Item** pattern (Kenyon's design): bond name label, Format `Toggle` (% / $; disabled in Read Only), Amount `Input`.
- **Response Requirements › Bid Bond:** Format and Amount depend on Response types › Bid bond = Yes, so they sit directly below that toggle inside the Response types group and show only when it is Yes, the same reveal pattern as General attachments (Kenyon, 11/18/2026).
- **Contract Terms:** Payment Bond and Performance Bond, always shown.
Each bond appears in one place only (no duplicate fields across cards).

## 0i. Bond amounts: production data (Metabase, 10/26/2026)

Source: `agencydb_dbo.bid.bidbond / paymentbond / performancebond` (stored as `double precision`) with `...format` (0 = %, 1 = $). Legacy UI allows 17 characters. All-time, all solicitations (139,399; 34,678 with any bond).

**% format** (bid 30,612 · payment 28,541 · performance 29,431 non-zero)
- Bid bond: 10% (85%), 5% (12%), 100%, 2.5%. Payment and performance: 100% (98%+), then 10%, 50%, 25%.
- Decimals are rare (under 1%) and never more than 2 places: 2.5, 1.25, 0.5, 0.1, 0.05, 33.3.
- Valid values are at most 4 characters (e.g. "2.5", "100", "33.3"). 110% appears 35 times (payment/performance), so a 100% cap would block real use.
- Bad data: values over 110 under % (e.g. 25000) are dollar amounts saved with the wrong format (9 bid, 26 payment, 31 performance all-time).

**$ format** (bid 1,220 · payment 184 · performance 223 non-zero; about 1-in-60 bonds)
- Bid bond median $5,000; 90th percentile $25,000. Payment median $545,000, performance $500,000; 99th percentile about $5.85M.
- Max ever $20,000,000 (8 digits); last 5 years max $10,000,000, 99th percentile $2,000,000.
- No one has ever entered cents.
- Integer digits: 3 (131), 4 (627), 5 (490), 6 (178), 7 (188), 8 (6).

**Proposed limits (for decision)**
- % : 0.01 to 999.99, up to 2 decimals; max 6 characters ("110.25"). Field sized to 3 characters ("100", "2.5"), the common values (Kenyon 10/28/2026); longer values still type and scroll in the field. Open question: hard cap at 110, or warn above 100?
- $ : whole dollars or cents, up to 9 integer digits (max $999,999,999.99, about 50x the largest ever entered); displays with grouping separators, longest "999,999,999.99" (14 characters). Bond Amount field sized to 8ch, which fits the common values (up to 7 digits with commas, e.g. "1,500,000"); longer values still type and scroll in the field (Kenyon 10/28/2026). Target bid amount stays sized to 14 characters.
- Validation: warn when a % value is over 100, or when a $ value is under 100 (likely the wrong format).
- Engineering flag: amounts are stored as floating point, which already shows rounding noise (e.g. 461999.99999998906, 110.00000000000001). Recommend fixed-point storage (e.g. DECIMAL(11,2) for $, DECIMAL(5,2) for %).

## 0j. Bond amount entry (Kenyon, 10/26/2026)

Amount behavior is bound to the Format toggle on every Bond Item (Bid, Payment, Performance).

| | % | $ |
|---|---|---|
| Entry | 0.01–999.99, up to 2 decimals (mask) | Whole dollars only, up to 9 digits; grouping separators added while typing (999,999,999) |
| Max characters | 6 | 11 |
| Unit | In the label: "Amount (%)" (Kenyon 10/28/2026); no affix in the field | In the label: "Amount ($)"; no affix in the field. Target bid amount: "Target bid amount ($)" |
| Field width | fits "100.25" + % | fits "999,999,999" + $ |
| Soft warning (save still allowed) | over 100: "Bonds over 100% are unusual. Check the amount." | under 100: "This looks like a percentage. Switch Format to %?" |

- **Common Values** (Gravity `ButtonChip` xs, from production data; four per format): Bid % 10, 5, 100, 2.5 · Bid $ 1,000 / 5,000 / 25,000 / 50,000 · Payment % 100, 10, 50, 5 · Performance % 100, 10, 50, 25 (4th pick is each bond's next most-used value) · Payment and Performance $ 100,000 / 500,000 / 1,000,000 / 1,500,000. Picking fills Amount; typing any other value is always allowed; the pick matching the current value shows active (`aria-pressed`).
- **Layout (Kenyon 10/26/2026):** one row per Bond Item: [Format toggle] [Amount] [Common Values]. Common Values = a 2×2 grid of square, equal-width buttons with single shared borders (reads as one block), exactly the Amount field's 48px height (two 24px rows). No visible label (removed 10/26/2026, Kenyon); the group keeps an accessible name through aria-label, and each button's value text is its own label. When the row is too narrow, Common Values wraps to the next line as one unit.
- **Common Values hide in Read Only.** Approved exception to the mode rule (Kenyon, 10/26/2026): they are entry shortcuts, not data.
- **Prefill:** new bonds start on % with the most common value: Bid Bond 10% (prefilled when Bid bond is checked and Amount is empty), Payment and Performance Bond 100%.
- **Switching Format clears Amount** (no conversion without a contract value) and announces it; switching back restores that format's last value for the session.
- Percent hard limit stays 999.99 with the warning over 100 (110% is in real use).

## 0k. Required dependency for Jira tickets: React Numeric Input (Kenyon, 10/26/2026)

When Bidding Requirements epics and stories are created, a **React `Input - Numeric`** in `@planetbids/gravity` is a **required dependency**, not optional polish. Create it as its own Gravity library ticket and link it as a **blocker of every story that ships a numeric amount input**, on this screen and any other. On Bidding Requirements that includes the Bid, Payment and Performance Bond amounts and Target bid amount. Re-check Estimated award value and Liquidated damages, which are free text today but carry amounts: if they become numeric, they are blocked too. The Figma component already exists (`Input - Numeric`, node 40007316:59748); this is an implementation task.

Acceptance criteria (from this design):
- Same anatomy and states as `Input` (embedded label, Read Only, Disabled, Negative/Positive status, prefix/suffix slots).
- Modes: **percent** (0.01–999.99, up to 2 decimals) and **whole-dollar currency** (up to 9 digits, grouping separators while typing, e.g. 999,999,999); configurable min, max, decimal places.
- Caret stays where the user is typing when separators are inserted or removed (the prototype's mask jumps the caret to the end: the known defect this component fixes).
- Emits the raw number to the app (no separators); displays the formatted value.
- `inputmode` numeric/decimal for mobile keyboards; paste is cleaned to digits/decimal.
- Accessible name from the label; value read with its unit (percent / dollars); validation messages via `aria-describedby`.
- **Text is right-aligned** (entered value, placeholder and Read Only value), so digits line up by place value.
- **Increment / decrement buttons are required** (Figma `Show Numeric UpDown Buttons` on), matching Figma `Numeric UpDown Buttons` (node 40007316:60125): stacked up/down chevrons in a 48px column at the right edge. They step by a **`step` property, default 1**, set per instance to match that field's needs.
  - A step respects min, max and decimal places; values clamp at min/max, and the button at a limit is disabled.
  - Keyboard: ArrowUp / ArrowDown step by the same amount (standard spinbutton behavior); typing stays free.
  - Each button has an accessible name with the field and step ("Increase Bid bond amount by 1"). Target size: the Figma spec gives each button 48 × 23.5px, just under the WCAG 2.2 24px minimum; it passes under the Equivalent exception because the same value can be set by typing in the full-size field. Flag for Design System: consider 48 × 24 by growing the field to 50px or trimming the divider; the input exposes `role="spinbutton"` semantics (`aria-valuenow`, `aria-valuemin`, `aria-valuemax`).
  - Read Only: buttons hidden.

Decided 10/26/2026 (Kenyon):
- Step per instance on Bidding Requirements: % amounts step **1**; $ amounts step **1,000** (bond amounts; Target bid amount uses 1,000 too, an assumption to confirm).
- Read Only: step buttons are **hidden** (matches DatePicker hiding its calendar button). Approved exception to the mode rule.

## 0l. Restrictions card (Kenyon, 10/26/2026)

Yes/No setting pattern (Kenyon, 10/26/2026): single on/off settings (Restrict to Local; Prefer Local and Inclusive in Eligibility; Pre-bid meeting and "Attendance Required" in Key Dates) are one row each: label left, Yes / No `Toggle` right-justified, disabled in Read Only. Replaces checkboxes for these settings.

Restrictions moved out of Eligibility into its own card (between Eligibility and Contract Terms). It is a multi-part selection, not a single dropdown. License requirements stays in Eligibility.

- **Restriction** (default None; no visible legend or required marker, since the card title names it and a radio group always has a value; accessible name via `aria-label`; centered in the card): Radio Group, three mutually exclusive options: **None**, **Downloads & eBidding**, **eBidding Only**. Replaces the old `Select`.
- **Downloads & eBids** or **eBids Only** (labels shortened 12/04/2026 to fit the segmented control; were "Downloads & eBidding" / "eBidding Only") reveals (indented, announced): **Restrict to Local** row (label left, Yes / No Toggle right-justified), **Classifications** list, **Groups** list. **None** shows none of them.
- **Switching to None** hides the details but keeps the selections for the session; switching back restores them (same approach as bond amounts). Whether a saved solicitation with None should clear stored selections is open (below).
- **Lists view (both modes):** each collection shows its selected items sorted by code, with a count, or "None". Classifications: Code, Description, "Internal" marker for Internal Classifications. Groups: Number, Group. An "Edit" button (outline, xs, edit icon) sits in each section heading row, right-justified (outside the heading element); accessible name "Edit Classifications" / "Edit Groups"; disabled in Read Only (mode rule).
- **Chooser view (Edit Mode only), hybrid of the Categories pattern:** Add/Edit turns the whole Restrictions card into the selector for that one collection: heading "Select Classifications" (or Groups), "n of N selected" count, **Done**; Search; sort/filter tools (Sort: Code or Number / Description or Group; Show: All / Selected Only; Type for Classifications: All / Classification / Internal); checkbox `CardSelector` list in a 420px scroll area (same as Categories). Done returns to the lists view and puts focus back on the button that opened it.
- **Selections apply immediately**; the Tool Bar Cancel / Save decides whether they are kept, like every other field on the page. Leaving Edit Mode closes the chooser.
- **Source of truth:** Classifications = the agency's vendor types (Classification and Internal Classification); Groups = the agency's vendor groups. Agencies pick from these lists here; they don't create them here.
- Sample catalogs in the prototype are placeholders (12 classifications, 3 internal; 10 groups). Production counts not yet checked.

**Preferences (Eligibility card) follow the same pattern** (Kenyon, 10/26/2026; resolves the former gap G-7, Add Preference flow undefined): "Preferences (n)" heading with Edit right-justified; selected list (Code, Preference) or "None"; Edit turns the whole Eligibility card into the Preferences chooser (search, sort / show tools, checkbox list, Done). Source of truth: the agency's preference programs (placeholder catalog of 8 in the prototype). Open: the real preference list and whether it has types worth filtering.

Open questions (Product):
- **Matching rule:** with both Classifications and Groups set, must a vendor match any one item (OR) or one from each list (AND)? Drives helper text.
- **Internal Classifications:** are they ever shown to vendors on the solicitation? If not, the public view must filter them (data exposure).
- **Restrict to Local vs Prefer Local** (Eligibility): related or independent? Both kept as is.
- **None on save:** clear stored Classifications / Groups, or keep them dormant?

## D. Distribution & Admin page (built 10/28/2026)

**Internal only.** Everything on this page (who gets notified, who runs the solicitation) is agency-internal. Vendors never see any of it. Server-side exclusion applies, not just UI hiding.

### Shared Title Bar (every Side Nav page)
- Title = solicitation name, subtitle = Invitation # (sample "Sample Water Services RFQ", "RFQ-00-000"). Below Desktop the subtitle also carries the page name ("Distribution & Admin • RFQ-00-000").
- **Record actions on every page:** "Export" (added 10/28/2026, Kenyon; accessible name "Export Solicitation"; exports the whole solicitation record, distinct from the Previously Notified Vendors table export), "Re-issue" (label shortened from "Re-issue Solicitation", Kenyon 10/28/2026; accessible name stays "Re-issue Solicitation") and "Archive" act on the whole record, so they live in the shared Title Bar, not on one page. Group labelled "Solicitation actions". Outline `Button` only (never filled Primary).
- **Action order (Kenyon 11/04/2026; replaces 10/28/2026):** Archive, Re-issue, Export, left to right. The Split Button default is the rightmost action (Export); the dropdown lists Archive, then Re-issue. Departs from the current Gravit8r wording ("least to most final, completion action rightmost").
- **Visibility by permission (Kenyon 11/04/2026):** Export is visible to every user who can open the solicitation. Archive and Re-issue are visible only to users with Edit permission. Without Edit permission the Title Bar shows Export alone, as a single button at every width. Enforce server-side too (hiding is not authorization; NIST SP 800-53 AC-3, SOC 2 CC6.1).
- **Edit Mode (Kenyon 11/04/2026; replaces the 10/28 disabled-with-tooltip rule):** record actions are the same in Read Only and Edit Mode: visible and enabled. They are not edit-only functions.
- **Overflow:** below 1100px of Title Bar width (and always at Tablet/Phone) all record actions collapse into one `Split Button` (Outline Mono); default = Export (rightmost), dropdown Archive then Re-issue. Without Edit permission: Export button only, no Split Button.
- **Key Dates timeline:** Kenyon 10/28/2026: keep the approved workflow progress (now the Title Bar status rail, 10/28/2026) for now; no separate "Key Dates timeline (pending component)" placeholder. The Key Dates timeline component and its position remain open.
- Open: what Export produces (format, which pages and fields, whether internal-only data such as the Internal Planning card and target bid amount is included or excluded); which stages allow Re-issue and Archive; whether Archive becomes "Unarchive" on an archived record; what Archive or Re-issue does when Edit Mode has unsaved changes (save first, discard, or confirm); whether Export includes unsaved Edit Mode changes (assumed: no, saved record only); whether users without Edit permission see the Tool Bar Edit button (assumed: no).
- **Title Bar status rail (applied to every page, Kenyon 10/28/2026):** the workflow progress bar and the record actions competed for Title Bar width, so progress moved to a 4px segmented rail on the Title Bar's bottom edge, modelled on Vendor Compliance › Document Health strip. Approved exception; replaces the 10/22/2026 Title Bar progress bar exception. State artboards: "Title Bar states" row. Rules:
  - Rest: the rail is a real button (accessible name carries percent, step and step name); the record actions keep their normal size and position.
  - Open: activating the rail, or clicking an empty part of the Title Bar, raises a panel over the whole Title Bar (current step, full segmented bar with legend and counts, "Go to Workflow", close). Everything under the panel is inert.
  - Close: X, Escape (focus returns to the rail) or a click outside. Available in Read Only and Edit Mode (information only).
  - Open questions: rail hit area is 16px (WCAG 2.2 SC 2.5.8 asks 24px or an equivalent); Attention (yellow) and Neutral (gray) segments are below 3:1 on Surface/L3 (SC 1.4.11), meaning carried by text in the panel and the accessible name; opens on click / tap / Enter / Space only (no hover, so it never covers the actions by accident); a Gravity Design System proposal for the rail is still to be written.

### Card structure (reorganized 10/28/2026, Kenyon)

**Principle:** cards on this module's pages are narrowly focused, single-purpose sets of data. A card that mixes settings, lists, echoes or navigation gets split.

The former Distribution and Administration cards are now six cards, in this order (wrapping container):

| # | Card | Holds | Moved from |
|---|---|---|---|
| 1 | Notification Settings | By invitation only; Send notifications to the PlanetBids Vendor Network; Network notifications remaining; actions Send Email (Secondary) + Find Vendors (Primary) | Distribution (Section B + card actions) |
| 2 | Previously Notified Vendors (n) | The vendor table (the card holds it; no collapsible wrapper); Export | Distribution (Section C + Export) |
| 3 | Administration | Solicitation administrator; Internal notification emails | Administration (stays) |
| 4 | Related Records | Related requests, solicitations, contracts and documents (Fast Forward design) | Administration (was "Go to Evaluations") |
| 5 | Categories (n) | Read-only category list | Distribution (Section A) |
| 6 | Preferences and Restrictions | Read-only summary | Distribution (Section A) |

The Distribution card no longer exists.

- **Labelled regions:** each card is a region named by its card title (count included where the title has one).
- **Sizing:** each card sets its min/max width by content; every element inside has a min width so wrapping works; cards in a row share the tallest height where content allows. Main content is the only page-level scroll region.
- **Max height + internal scroll:** Previously Notified Vendors and Categories (480px). Only the table / list body scrolls; the table header and the Sort chips stay visible.
- **Rule: table headers stay fixed** (Kenyon, 10/28/2026; applies to every table in a card, panel or page): only the data rows scroll; the header row never scrolls out of view. Built by making the Gravity `Table.Wrapper` the only scroll container (its header cells are sticky) and sizing it to the available space. Applied to Previously Notified Vendors and Related Records › Documents. The scrolling wrapper is keyboard-focusable and named ("…table, scrollable").

### 1. Notification Settings
- No section headings inside; the card title carries the meaning.
- By invitation only and Send notifications to the PlanetBids Vendor Network use the Yes/No setting pattern (`SettingToggle`; Kenyon 10/28/2026 chose this over the brief's checkboxes). Network notifications remaining is a read-only count ("200 remaining").
- Actions in the card footer (`Card.Footer`, Kenyon 10/28/2026), per Footer Button Placement: Send Email (Secondary), Find Vendors (Primary, rightmost; the only primary). Available in Read Only and Edit Mode because they do not change the record. Send Email opens the existing email flow (out of scope).
- Open: does By invitation only = Yes turn off or disable network notifications? Does the remaining count show when network notifications are off? What happens at 0 remaining? Should Find Vendors be available in Edit Mode?

### 2. Previously Notified Vendors (n)
- `Table` with Vendor ID and Vendor Name; the title carries the count. Empty (Planning stage, nothing sent): "No vendors notified yet. Use Find Vendors to choose vendors to notify."
- **Export** sits in the card header actions so it stays visible while the table scrolls. The file contains vendor data (names, IDs, contact details): **sensitive output**, internal use only, handled per the data-handling policy, exports should be audit-logged. Annotated on the canvas and in the button's description.

### 5. Categories (n) and 6. Preferences and Restrictions (read-only echoes)
- Both render from the same stored value as their source fields (Overview Categories; Bidding Requirements Eligibility and Restrictions) and stay read-only in Edit Mode. The only way to change them is the "Edit in [page]" link in the card header.
- Categories uses the Categories card design (Requests Design › Category Chooser Card, Read Only state; same as Overview): Sort by Number / Description, then the Number + Description list. Max height with internal scroll replaces the earlier "Show All (n)" control. The sample now has 24 categories on both Overview and here (4 from the Requests Design sample + 20 neutral placeholders).
- Preferences and Restrictions: Prefer local, Preferences, Inclusive, Restriction.
- Open: where Distribution stops and the Prospective Bidders and Addenda & Emails pages start.

### Vendor Search Panel (opened by Find Vendors)
- Modal Panel per Panel Standards: right edge, covers the full viewport including the Header, scrim, background inert, focus trapped, Esc closes, focus returns to Find Vendors. Width 50% max 600px (90% below 1024px). Panel Header 72px (56px at Tablet/Phone), title "Find Vendors", subtitle "Search vendors to notify about this solicitation".
- **Filters:** Category (multi-select, **pre-filled with the solicitation's categories**, count Chip); Vendor type (multi-select, count Chip); Local (checkbox, **pre-checked when Prefer local is on**); Country; State/Province (options follow Country); City; Zip/Postal code (prefix match). "Clear Search" empties every filter (including the pre-fills). Results update as filters change; no separate Search button. Open: should Clear Search restore the pre-fills instead?
- Multi-select is built with the Overview Categories chooser pattern (search, Show All / Selected Only, `CardSelector` checkbox list; Kenyon 10/28/2026), because Gravity `Select` is single-select only.
- **Results:** `CardSelector` checkbox list (name, vendor ID, type, city/state, Local). Empty: "No Matching Vendors / Try adjusting your filters or search terms." + Clear Search.
- **Footer:** left = status text "n vendors selected" (live region; no left button cluster, per the status-text rule); right = Cancel (Secondary) + "[Primary action TBD]" (Primary, disabled with 0 selected). OPEN: what the primary action does with the selected vendors.
- **Unsaved selections:** closing (X, Cancel, Esc, scrim) with 1+ selected raises the `Dirty Navigation Modal` (title "Unsaved Changes", body names the count; Discard Selections / Return to Search). Copy proposed, not ratified.

### 3. Administration
- **Solicitation administrator:** `Select`, required; echoed read-only on Overview from the same stored value (Overview sample "Sample Admin").
- **Internal notification emails:** repeatable rows (Email address + remove), "Add Email". Email inputs read-only in Read Only; Add Email and the remove buttons are hidden in Read Only (edit-only functions rule, 10/28/2026). Internal staff addresses only. Open: email format validation and duplicates.
- Archive and Re-issue Solicitation are **not** repeated here (Title Bar on every page).

### 4. Related Records
- **Design source (Kenyon 10/28/2026):** the Related Records card already implemented in other modules, Figma Fast Forward › Related Records Card (node 5022:179326, Cards 12–15). Replaces the earlier "Go to Evaluations" placeholder.
- **Tabs** (Gravity `Tabs`, Heading M size): Requests · Solicitations · Contracts · Documents. Default tab: Requests.
- **Record Mini-Detail** (Requests, Solicitations, Contracts): title link + open-in-new-tab button; status `Chip` (Minimal, dot + text, per the entity's status mapping); "Parent:" link when the record has a parent; Direct / Indirect link indicator (Direct = linked to this solicitation; Indirect = linked through another record); two views toggled by `ButtonChip`s: the contact (Requestor for requests, Administrator for solicitations, Vendor for contracts: name, email, phone with copy buttons) or Details (record-type fields, e.g. Request: Requested, Approved, Approved by, Total Estimated Cost ($), Department).
- **Documents:** `Table` with sortable Status (Public / Private), Record (link to the owning record) and Document (file link).
- Empty tab: "No related [records]." Sample: one direct request, no related solicitations or contracts yet (Bidding stage), 6 documents.
- Shown only in the Bidding stage or later; in Planning the card is removed and the remaining cards reflow with no gap. Card max height 640px; the tab panel scrolls inside it.
- **Contact data is personal data** (names, emails, phones of requesters, administrators, vendor contacts): internal page only, never vendor-facing.
- Open: does "Go to Evaluations" still need a home (it is not in the Fast Forward design; Evaluations is not one of the tabs)? Which records count as related for a solicitation (transitive depth)? Default tab when Requests is empty?

### States built (Distribution & Admin row on the canvas)
1. Read Only, Bidding: all six cards; Previously Notified Vendors (24); Categories (24); Title Bar actions enabled.
2. Edit Mode, same data: Title Bar actions disabled with tooltips; Categories and Preferences and Restrictions stay read-only.
3. Read Only, Planning: Related Records hidden; Previously Notified Vendors shows its empty state.
4. Vendor Search Panel open with 3 results selected.
5. Vendor Search Panel empty state.

## L. Line Items page (built 11/04/2026; Jira ES-505)

Source: Figma "Line Items 2.0" (ES-505), Gravity elements only: Line Items Table, Action Bar, Formulas Panel, Columns Panel. Shared Header, Title Bar, Tool Bar and Side Nav unchanged.

### Decisions (Kenyon, 11/04/2026)
1. Panels follow Gravity Panel Standards: modal, right edge, cover the full viewport including the Header, with scrim. Everything behind is inert.
2. Panel width: Gravity standard, 50% max **600px** (90% below 1024px). Overrides the ES-505 ticket's 800px.
3. No Export in the Tool Bar: the Title Bar's Export (Solicitation) is the only Export.
4. Panel "Save" is **Apply**: it applies to the page draft (the table updates). Nothing is saved until the page's Save; page Cancel discards panel changes too.
5. Panels and the Tool Bar buttons that open them are edit-only functions: hidden in Read Only (registry rule).
6. Naming made consistent: "Extended Total" everywhere (Figma used "Ext. Total" in places); edit views use "Back to Columns" / "Back to Formulas".

### Page structure
- **Table page layout (Kenyon 11/04/2026):** zero margin. The table fills 100% of main content's width and height, edge to edge (no padding, border or radius around it); the Side Nav, Tool Bar and viewport edges frame it. Card pages keep 24px (`Space-XL`; 16px on Phone).
- Main content = the Line Items Table only (no card). Main does not scroll; the `Table.Wrapper` is the only scroll container (fixed headers rule), both axes.
- Columns: Description, Allow No Bid?, Include for Totals?, UOM, Quantity, Unit Cost ("Editable by vendor"), Extended Total ($0.00). Columns render from the Columns panel's list, so reorder / rename / add / delete in the panel changes the table.
- Sections (Figma Row Group Header) as full-width rows; one level of sub-section (Library Workstations › Main Bids / Alternates). Ungrouped rows last.
- Read Only: no selection column; Yes/No cells are disabled `Checkbox`es (mode rule).
- Edit Mode: selection column with Select all.

### Tool Bar (Figma Action Bar translated; edit-only)
Order, left to right after the Filler: Edit Columns · Edit Formulas · Add Section · Add Row · [n rows selected · Group · Delete Rows] · Cancel · Save. The selection group shows only with a selection.
Width-driven reduction: lowest-priority buttons collapse into one Split Button (Type = Toolbar, secondary); its default is the highest-priority collapsed action. Priority (last to collapse first): Add Row, Delete Rows, Group, Edit Columns, Edit Formulas, Add Section. The "n rows selected" text hides first when width runs out.
Implemented as an optional `tools` prop on the shared Tool Bar; pages without tools are unchanged.

### Import (Title Bar, Line Items only; Kenyon 11/04/2026)
Import moved from the Tool Bar to the Title Bar record actions: Archive | Re-issue | Import | Export. Shown only on Line Items, only to users with Edit permission, in Read Only and Edit Mode (same rule as Archive and Re-issue). Accessible name "Import Line Items". In the Title Bar Split Button (below 1200px Title Bar width, Tablet, Phone) it is a dropdown item after Re-issue; Export stays the default. Approved exception to Gravity §3.5, which places content actions in the Tool Bar.

### Columns panel (Edit Columns)
- List: tool bar "Showing n columns" + Add Column; table Name / Actions (Move up, Move down, Edit, Delete). Move up / down is the non-drag reorder (WCAG 2.2 SC 2.5.7).
- Edit: tool bar Back to Columns (left), Cancel, Apply (right); fields Name (required), Type, Formula, "Editable by vendor"; footer Delete Column (existing column only).

### Formulas panel (Edit Formulas)
- List: "Showing n formulas" + Add Formula; Name / Actions (Edit, Delete). Sample names from Figma: Extended Total, Contingency/Markup, Grand Total/Section Subtotal, Total with Contingency, Custom Formula 1–3.
- Edit: Back to Formulas, Cancel, Apply; Name (required), Expression (required; "Unit Cost * Quantity"); "Formula Operators and Columns" chips (+ - * / ( ) and every column); "Quick Formulas" chips (other formulas). Chips append to the expression. Figma's two columns stack in one column at 600px.
- Leaving an edit view with unapplied changes (X, Esc, scrim, Back, Cancel) opens the Dirty Navigation Modal (Discard Changes / Keep Editing).

### Open items (not resolved)
- Section row More (⋯) menu: contents undefined in Figma; omitted.
- Inline cell editing (Description, UOM, Quantity, Unit Cost) not designed.
- Column data types: only "Text" in Figma; Yes/No, Number, Currency are bracketed placeholders.
- Import: file format, mapping and errors undefined. What Import does in Read Only (assumed: switches the page to Edit Mode and stages imported rows in the draft, saved only with Save); whether it replaces or appends rows.
- UOM values and item numbering not in the design ([UOM] placeholder).
- Group: how the new section is named; row drag reorder.
- Delete Rows / Delete Column / Delete Formula: confirmation step not designed (prototype deletes from the draft; recoverable with page Cancel).
- Extended Total and subtotals not calculated in the prototype ($0.00).
- Deleting a column referenced by a formula: behavior undefined.

### Compliance and data handling
- Unit Cost and totals are vendor bid pricing once bidding opens: treat as sensitive bid data (role-based access, audit trail on column/formula changes; relevant to SOC 2 CC6/CC8, NIST SP 800-53 AC-3 and AU-2). Formula changes after bids exist would change computed totals: needs a rule (lock, or addendum flow).
- Import parses agency-supplied files: validate and sanitize (formula injection in CSV/XLSX, NIST SI-10).
- Sample data are neutral placeholders from the Figma file; no real agency or vendor data.

### States built (Line Items row on the canvas)
1. Read Only (main artboard).
2. Edit Mode, three rows selected.
3. Edit Columns panel, list.
4. Column edit (Description).
5. Edit Formulas panel, list.
6. Formula edit (Extended Total).

## M. Documents page (built 11/13/2026)

Pattern: table in a record detail (Gravity Pattern Library 4). A table of the documents attached to this solicitation.

### Decisions (Kenyon, 11/13/2026)
1. **Require document terms and conditions** and **Download cost** sit in the Tool Bar (precedent in other modules), right group, left of the page actions. When the bar is too narrow (always at Tablet/Phone) they fold into **Document Settings**, which opens a Modal with the same two fields: a menu item in the Add Split Button in Edit Mode, a Tool Bar button in Read Only. In Read Only the Modal shows them read-only with Close; in Edit Mode it has Cancel and Apply (applied to the draft, saved with Save).
2. **Add Document** is a Tool Bar Split Button (Edit Mode only): default **Add from Library** (most common for legacy users); menu Create Document, Upload Files.
3. **Sorting** on Title, File Name, Upload Date, Uploaded By and Public. No sorting on #, Size, Status, Actions. No Move up / Move down. Default order: upload order (#).
4. **No filter controls** (small data set).
5. **Add a Document wizard** opens as a modal Panel (legacy: centered modal). Steps after Continue: to be designed after the page.
6. **Edit Mode layout:** the table and the drop area are separate containers. The table grows with its rows until it runs out of room, then scrolls inside (fixed header). The drop area takes the space below the last row with the dropzone centered in it; its minimum height is the dropzone plus 16px above and below, so it is never pushed off screen and never pinned to the bottom. Read Only has no drop area; the table fills main content (zero margin).

### Columns
#, Title, File Name, Size, Upload Date, Uploaded By, Public, Status, Actions (order Kenyon 11/16/2026). Fixed-format columns (#, Size, Upload Date, Public, Status, Actions) are sized to their widest value; Title, File Name and Uploaded By share the remaining width.
- **#**: the document's sequence number; it stays with the document when the table is sorted.
- **Title**: required; editable in Edit Mode (inline Input). Save with an empty title is blocked and the field is marked.
- **File Name / Uploaded By**: truncated with the full value on hover and to screen readers.
- **Size**: KB / MB, one decimal, right-aligned.
- **Status**: Chip (Minimal) with a status dot. Prototype values: On Server (Positive), Uploading (Attention), Failed (Negative). No ratified document status list or mapping.
- **Actions**: Download and View (icon buttons, both modes; named "Download [file]" / "View [file]"). **Remove** (text button, negative outline) in Edit Mode only: destructive actions are never icon-only. Removal takes effect on Save; Cancel restores.
- **Public**: Checkbox; disabled in Read Only. Public documents are visible to vendors.

### Adding documents (Edit Mode only)
- **Add from Library:** modal Panel with a filter and a checkbox list of the agency library; documents already on the solicitation show as checked and disabled. Footer: "n documents selected", Cancel, Add Documents.
- **Create Document:** Add a Document wizard (modal Panel; step 1: Select a Request / this Solicitation / Select a Contract; Cancel, Continue).
- **Upload Files / drag and drop:** Gravity FileUpload dropzone ("Browse Files or drag and drop files here"; "Documents, images, drawings, audio, video and ZIP files"). Accepted types (legacy list): .avi .bmp .csv .dgn .doc .docx .dwf .dwg .heic .jpeg .jpg .mp3 .mp4 .mpeg .mpg .pdf .png .ppt .pptx .rtf .tif .tiff .txt .wmv .xls .xlsm .xlsx .xml .zip .zipx. Rejected files are listed in a negative Alert above the dropzone. New rows use the file name (without extension) as the title and Public = No.
- Everything added is part of the draft: saved with Save, discarded with Cancel.

### Open items
- Wizard steps after Continue.
- Maximum file size.
- Document status values and their Chip mapping.
- View: Gravity DocumentViewer in a Panel, or a new tab.
- Download cost: payment flow, who collects, refunds.
- Terms and conditions: which text, and how acceptance is recorded.

### Compliance and data handling
- **Public** controls what vendors can see and download: log every change (who, when) (SOC 2 CC6/CC8, NIST SP 800-53 AU-2).
- **Uploads:** server-side malware scanning and content-type verification for every file (NIST SI-3, SI-10). `.xlsm` can carry macros (block or strip, warn); `.zip`/`.zipx` need archive-content scanning and decompression-bomb limits; `.xml` needs XXE-safe parsing; CAD files (`.dwg`, `.dgn`, `.dwf`) need a size limit.
- **Download cost** charges vendors: confirm payment handling with Finance; Stripe changes need review before release.
- **Terms and conditions:** legal review of the text; record each vendor's acceptance with a timestamp.
- Sample data are neutral placeholders; Uploaded By shows a placeholder (names are PII).

### States built (Documents row on the canvas)
1. Read Only (main artboard). 2. Edit Mode. 3. Edit Mode, 24 documents (table scrolls, dropzone stays). 4. Add from Library panel. 5. Add a Document wizard, step 1. 6. No documents. 7. Tablet 768, settings folded. 8. Document Settings modal.

## P. Prospective Bidders page (built 11/16/2026)

Pattern: table in a record detail (Gravity Pattern Library 4). Legacy screens used for function only; flows redesigned.

### Decisions (Kenyon, 11/16/2026)
1. **Mode:** Add Bidder and Update Status are Edit Mode only (Remove Bidder is not a feature, Kenyon 12/04/2026) and are saved together with Save (Cancel discards). **Send Email** takes effect immediately, so it is a Read Only action (no emailing a list with unsaved changes).
2. **Title Bar outputs on this page only:** Archive | Re-issue | Status Reasons Report | Export Bidders | Export (Export = the solicitation). Status Reasons Report and Export Bidders are for every user, both modes; Split Button dropdown items when the bar is narrow.
3. **Snapshot rule:** vendor details picked from the vendor directory can be changed during Add or in the bidder detail. Changes apply only to this solicitation's prospective bidder record (a snapshot); they are never written back to the vendor's own record.
4. **Update Status** appears when 1 or more rows are selected (same as Line Items selection actions).
5. Public site list content: out of scope.
6. Send Email has no "selected bidders only" option.

### Page
- Tool Bar right: "Show list on public site" (Yes/No; accessible name "Display prospective bidders list on public site"; editable in Edit Mode only), then Read Only: Send Email; Edit Mode: [n selected · Update Status] · Add Bidder. The setting folds into **Bidder Settings** (Modal) when narrow (Documents pattern).
- No record count (Gravity: not on a detail screen); the legacy "Showing n Prospective Bidders" is dropped.
- Columns: [select, Edit Mode] · Vendor (name + City, State) · Contact (name + phone; email on hover) · Type · Status (Chip) · Pre-Bid Meeting · Date Added · VBID. Sortable: Vendor, Type, Status, Pre-Bid Meeting, Date Added, VBID.
- The vendor name (or the row) opens **Prospective Bidder Details**, a full page (12/04/2026; was a Panel).

### Add Prospective Bidder (modal Panel, 2 steps)
- **Step 1, find a vendor:** search the vendor directory (name or city); single-choice list showing city, state and registered / not registered. Vendors already on the solicitation are disabled. "Can't find the vendor?" → **Add a New Vendor**. Footer: Cancel · Next.
- **Step 2, bidder details:** Company (name*, DBA, address*, address 2, city*, state, country, zip*, vendor type) · Contact (pick one of the vendor's contacts or New contact; first*, last*, email*, phone*, ext, fax) · Participation (Pre-bid meeting radio Attended / Did not attend, default Did not attend, no required marker; Status*, default Bidder; Non-bidder comment when a non-bidder status; Date added, default today; Reason added, default Agency). Picked vendor: pre-filled, with the snapshot note. Footer: Back to Search (left) · Cancel · Add Bidder.
- **New vendor:** same form, blank, plus **FEI/SSN** (required, masked). If the company name matches a directory vendor, a warning offers **Use Existing Vendor** to avoid a duplicate.
- Required fields are checked on Add Bidder; empty fields are marked and the count is announced.

### Update Status (modal Panel)
Selected bidder names (collapsible), Status (required), Non-bidder comment (only for a non-bidder status; applied to every selected bidder). Footer: Cancel · Apply (draft; saved with Save). Selection clears after Apply.

### Prospective Bidder Details (full page; Kenyon 12/04/2026, replaces the Bidder detail Panel)
Same model as Vendor Submission Details, for consistency: a child record shown as one scrolling page of cards.
- **Title Bar:** title = vendor name, subtitle "VBID [n]"; the "Prospective Bidders" section link returns to the list. No Title Bar actions.
- **Tool Bar:** Back to Prospective Bidders · bidder status Chip | Edit. Edit Mode: Cancel · Save. Remove Bidder is not a feature of this page (Kenyon 12/04/2026). The record has its own Edit Mode (independent of the list's Edit Mode); Save saves this bidder immediately.
- **Cards, in order:** **Participation** (Pre-bid meeting Attended / Did not attend; Status*; Non-bidder comment for a non-bidder status; Date added; Reason added) · **Company** (name*, DBA, address*, address 2, city*, state, country, zip*, vendor type) · **Contact** (contact picker when the vendor has contacts; first*, last*, email*, phone*, ext, fax) · **Downloads (n)** (read only: document and date/time) · **Addenda (n)** (read only: addendum and acknowledged date/time). Two separate cards (12/04/2026).
- **Why Participation is first:** marking pre-bid meeting attendance is the most common agency edit on prospective bidder records (Metabase, production, last 24 months: 13,196 records marked attended, 99% updated after the meeting, vs 3,389 status changes by agency users). It is still used on only 17.5% of solicitations with a held pre-bid meeting. Contact edits by agencies are not tracked in the data lake, and there is no click or view data for this screen.
- **Edit Mode:** the Snapshot info alert (dismissible) shows as a page alert at the top: changes apply only to this solicitation's record, never the vendor's own record. Required fields are checked on Save; empty fields are marked and the count is announced.
- **Leaving with unsaved edits** (Back, the section link, Side Nav, Cancel): Dirty Navigation Modal (Discard Changes · Keep Editing).
- Add Prospective Bidder stays a 2-step Panel (search, then the same Company / Contact / Participation fields).

### Send Email (modal Panel, Read Only)
Replaces the legacy chooser modal and the second email modal. Email type (single-choice cards, Kenyon 11/16/2026, from the legacy Send Email options): **Custom Email** (all prospective bidders except "Non-Bidder, no communications"; also posted on the Vendor Portal for the public), **Pre-Bid Reminder** (prospective bidders who have not said no to the pre-bid RSVP; add to the message), **Bid Closing Reminder** (all prospective bidders; add to the message), **Non-Participation Survey** (status Bidder, no offer submitted; add to the message). Each card shows its audience and recipient count. Information alert (kept from legacy): "Prospective bidders with the status 'Non-Bidder, no communications' are excluded from all emails." To (read-only): "Prospective Bidders (n of m; k excluded)". Custom: Subject* and Message*. Closing Reminder: Subject pre-filled, system message read-only (due date and time), optional additional message. Attachments: Gravity FileUpload. Footer: recipient count · Cancel · **Send Email** (legacy "Save"). After sending, the Panel closes and the count is announced.

### Panels
Closing any Panel with unapplied changes opens the Dirty Navigation Modal (Discard Changes / Keep Editing).

### Open items
- Prospective bidder status list and its Chip mapping (prototype values: Bidder, Undecided, Non-Bidder, Non-Bidder no communications).
- Status Reasons Report content; Export Bidders file format and columns.
- Reason added values.
- Downloads and Addenda data sources.

### Compliance and data handling
- **FEI/SSN:** masked on entry, never shown in the table or detail after entry, encrypted at rest, role-restricted (NIST SP 800-53 SC-28, AC-3; TX-RAMP).
- **Contact details** (names, emails, phones) are PII: role-based access; Export Bidders output is sensitive (internal use, logged).
- **"No communications" exclusion** enforced server-side; every email logged with recipients, sender and time (AU-2).
- **Closing reminder** text is external communication stating deadlines: legal review of the template.
- **Email attachments:** same malware scanning and file-type checks as Documents.
- Sample data are neutral placeholders (555 numbers, example.com).

### States built (Prospective Bidders row on the canvas)
1. Read Only. 2. Edit Mode, 2 selected. 3. Add, find a vendor. 4. Add, bidder details. 5. Add, new vendor. 6. Update Status. 7. Bidder detail (Read Only). 8. Send Email, Custom. 9. Send Email, Closing Reminder. 10. Tablet 768.

## Q. Q&A page (11/16/2026)

The Q&A page uses the **Solicitation Q&A Redesign** (IDEA-628; Jira ES-745 to ES-790 MVP, ES-800 to ES-805 internal comments), designed and ticketed in its own prototype (https://claude.ai/artifact/J61YwbxUvYgB7djGGZtSXV) and being built in the legacy app now.

- **Decision (Kenyon, Option A):** this prototype links to the Q&A Redesign instead of copying it, so the vetted design stays the single source of truth while the legacy build is under way. The Q&A content region is ported into this page when Solicitation Details is implemented.
- **Integration (proposed, to confirm):** the Q&A content replaces the page's content region; its legacy header and tabs are dropped and the Gravity shell stays. Draft Answers / Review / Released are tabs inside the content region. Q&A Export (ES-748) becomes a Title Bar output on this page. Add New and the opt-in switch are Tool Bar page actions; Release is immediate, so it is a Read Only action. The solicitation stage chip stays in the Tool Bar; answer stages stay in the content region.
- **Port checklist (later):** align to this prototype's Gravity build; upload the Q&A motion and icon scripts and assets; apply this project's Title Bar, Tool Bar, table and Panel rules; carry the Q&A Redesign's approved overrides (Badge sm, Toast entry animation) and open items (AI data flow security review, TX-RAMP boundary).

## A. Addenda & Emails page (built 11/16/2026)

### Information architecture (Kenyon, 11/16/2026)
- **One list of communications.** Every addendum is always accompanied by an email notification, and solicitation managers can also send emails on their own. An **addendum row** carries its own emails (Addenda Notice, every Addenda Reminder, Addenda Recall Notice); a **standalone email** (any other type) is its own row. Addenda are never listed twice.
- **Two panes, same pattern as the Q&A Redesign** (ES-753): Gravity Splitter, list left (resizable), detail right. Zero margin. Tablet/Phone: the Splitter collapses to one pane with its List | Details toggle; selecting a row shows Details.
- List columns: Date (date and time PT, `MM/DD/YYYY h:mm AM/PM PT`: an addendum shows when its Addenda Notice was sent, a pending addendum shows "Not released"; an email shows when it was sent. Sorts by date and time. 184px; comment 11/16/2026), Communication (type label + title/subject; Addendum rows show a status chip when not simply released, and the email count), Recipients, Acknowledged ("n of m" for live addenda). Sort: Date (default newest first), Communication, Acknowledged. Arrow keys move the selection.
- Detail: addendum number and title, status, release date; description, attachments, acknowledgment summary; then every email (type, sent date and time PT, Vendor Portal posting, subject, recipient count ("Sent to n recipients") with a View Recipients action; an email can go to hundreds of recipients, so they are never listed inline: 5 or fewer recipients: View Recipients opens a dropdown listing them (name and email); more than 5: View Recipients opens a modal Panel with a recipient search, a fixed-header table (Prospective Bidder, Email) and Export Recipients (Kenyon comment 11/16/2026), body, attachments). A standalone email shows the same email block.
- **Search** (Tool Bar search button opens an inline search field; closing it clears the search): addendum title, description, attachment names; email subject, body, recipient names. Matches are highlighted in the detail. **Filter by** menu (Tool Bar; same as the Vault Documents page; the button tooltip lists the active filters; each option shows its count of rows in the whole list, e.g. "Addenda (2)"; selections apply immediately; "Clear all filters (n)" in the menu footer, or the circle-x on the "Filter by (n)" button, clears every group without opening the menu): Kind (Addenda, Emails); Email type (15 types in 4 groups: Vendor and bidder messages, Solicitation, Addenda, Outcome; an addendum matches when any of its emails has the type); Addendum status (Released, Recalled); Acknowledgment (All acknowledged, Missing acknowledgments). OR within a group, AND across groups.

### Rules (legacy Addenda/Emails documentation and Kenyon, 11/16/2026)
- **Post Addendum** (Edit Mode only; for addenda not created by edits on Overview, Line Items or Documents): highly controlled. Releasing an addendum notifies every planholder, extends the bid due date by a mandatory 7 days, and lengthens the Publish and Receive Offers workflow stage. Apply holds it as **Pending release**; it is released with **Save** (legacy: Done, then Save Bid and Publish); Cancel discards it. The number is the next available (a recalled addendum's number can be reused).
- **Recall** (Edit Mode only; authorized users, allowed solicitation stages, per existing business logic): confirm Modal, then **Recall pending** until Save. On Save: an Addenda Recall Notice goes to prospective bidders with the appropriate status; the addendum is no longer public and no longer needs acknowledgment; its number can be reused.
- **Send Reminder** (Read Only; immediate): one-time action, in the Tool Bar of the list and of the Acknowledgments page. Sends an Addenda Reminder to every prospective bidder in **Bidder** status who has not acknowledged **all** released addenda; confirmation lists who receives it. Disabled when no one is missing an acknowledgment. Logged under each addendum the recipient had not acknowledged.
- **Acknowledgments page** (Kenyon 11/16/2026, option B; replaces the panel, too narrow for vendor × addendum data): "Acknowledgments" (Tool Bar, Read Only; and in an addendum's detail) opens a full-page view in place of the two panes. The Tool Bar Back becomes "Back to Addenda & Emails" (returns to the list, same row selected); the Side Nav stays. Table page, zero margin: Vendor (pinned, fixed 300px), Pre-Bid Meeting (176px), one column per released addendum (248px). **No data column stretches**: a trailing empty filler column takes any extra width so rows reach the right edge on wide screens; the table min-width is the sum of the data columns, so it scrolls horizontally when there are many addenda or the page is narrow. Every row is 48px. Addendum header: "Addendum n (x/y)" (acknowledged of required), sub-text = date and time the Addenda Notice was sent, with an info icon that opens a popover: title, released, acknowledged count, emails, attachments, description. Alternating row backgrounds (Background/Table Row, Table Row Alt). Fixed header, scrolls both ways. Cell: positive circle-check + acknowledged date and time (MM/DD/YYYY h:mm AM/PM PT); **empty when not acknowledged**. Rows: every prospective bidder required to acknowledge (not No Communication). Default sort: bidders missing any shown addendum first, then A–Z; sortable by Prospective Bidder, Pre-Bid Meeting and each addendum. Tool Bar: vendor search; Filter by: Acknowledgment (All acknowledged, Missing any), Pre-Bid Meeting (Attended, Not attended), Addendum (limits the columns shown; "Missing any" then applies to the shown addenda); Read Only: Export Acknowledgments, Send Reminder.
- **Public posting:** custom emails, except those to individual bidders, are posted on the Vendor Portal; addendum notice emails are not. Each email block says which.
- No Send Email on this page (sent from Prospective Bidders).

### Open items
- Which solicitation stages allow Post and Recall; permission names.
- Where the 7-day due-date extension is shown before Save (Title Bar status rail? Bidding Requirements key dates).
- Addenda created by edits on other pages and by Q&A release appear in this same list.
- Acknowledgment required for which statuses (prototype: all prospective bidders except "Non-Bidder, no communications"; reminders: status Bidder only, per legacy).

### Compliance
- Recipient email addresses and acknowledgment records are vendor personal data: shown only in the detail and the panel, to permitted users; server-side permission checks for search over email bodies and recipients.
- Addenda, emails, recalls and acknowledgments are procurement records: immutable audit trail and agency retention (NIST SP 800-53 AU-2, AU-9; SOC 2 CC7). Recall notice wording: legal review. Export Acknowledgments is sensitive and logged.

## S. Submissions page and Vendor Submission Details (built 11/19/2026)

Submissions are vendors' responses (bids) to the solicitation; they arrive while the solicitation is in the Bidding stage.

### Decisions (Kenyon, 11/19/2026)
- Title Bar follows the registry: Archive | Re-issue | [Submissions Report] | Export Submissions | Export, same in Read Only and Edit Mode, Export for every user, Archive and Re-issue by Edit permission. The spec's "disabled in Edit Mode" is not applied (registry wins).
- **Submissions Report** (Title Bar page output, this page only): shown only when Stage is Award Pending or later. Exception to the same-Title-Bar-on-every-page rule (CLAUDE.md exceptions).
- **Export Submissions** (Title Bar page output, Prospective Bidders pattern, every user): downloads the submissions list. **Sensitive: the file contains vendor and pricing data.**
- Key Dates timeline: not used; the approved workflow status rail stays (Kenyon: OI-1 is erroneous).
- Title Bar action order on this page is OPEN.

### Submissions page (Gravity Pattern Library 4, table in a record detail)
- Side Nav stays, "Submissions (n)" selected (n = submission count; count adornment spec is a gap, plain text in the label). Table fills main content, zero margin. No record count in the Tool Bar (detail screen). Stage Chip Minimal from the Bid Stage mapping: Bidding = Positive, Closed = Generic, Award Pending = Generic.
- Tool Bar left: Side Nav toggle · Back to Solicitations · search (vendor name, Bid ID, certification) · Filter by (Status, Format, Responsive, Cost file once closed) · Type · Stage Chip.
- Tool Bar right, Read Only: Public Results · Request Documents · Send Email | Edit · Columns. Edit Mode: Public Results · Release Cost Files (or "All cost files released") · Add Submission · [n selected] · Update Selected | Cancel · Save · Columns. Request Documents and Send Email are immediate actions, so Read Only only (registry). Add Submission and Update Selected are Edit Mode only; Update Selected is enabled only with rows selected. Lower-priority actions collapse into a Toolbar Split Button when width runs short.
- Public Results shows whether submissions are public: Toolbar Button active state when public (saved value); accessible name and tooltip "Submissions are public" / "Submissions are not public".
- Table columns (headers shortened, Kenyon 11/20/2026: "Bid" is not repeated): ID (80px, 5 digits) · Vendor (truncate, full name in tooltip) · Certifications (truncate, full list in tooltip) · Amount ($1,800,000.00; 144px, fits $##,###,###.##) · Rank (88px, header "Rank"; values at most 2 digits) · Format (Electronic / Paper) · Submitted (MM/DD/YYYY h:mm:ss AM/PM TZ) · Status (Chip Minimal; header info button explains statuses; 136px) · Responsive (Yes / No / Withdrawn / empty = no decision, screen-reader text "No decision"; 136px, header "Responsive") · Cost File Released (date-time or empty). Selection checkboxes in Edit Mode, named by vendor. Row click (and the Vendor Name button) opens Vendor Submission Details. Default sort Bid Rank ascending; every column except Certifications sortable. Columns selector (ID and Vendor always shown). Alternating rows. Only the table scrolls horizontally.
- Empty state: Table.EmptyState "No submissions yet. Vendors submit while the solicitation is in the Bidding stage."

### Public Results (modal Panel)
- Title "Public Results", subtitle "Choose what vendors and the public see". Fields: Make submissions public (checkbox), Public notes (text area), Line item detail, Show status, Vendor detail (dropdowns; one known option each: "All line items and totals", "Yes, no comment", "Complete vendor info"; full lists PENDING; if a list is 3 or fewer it becomes a Radio Group with a default selection), Display ranking (checkbox).
- Read Only: all fields read only, footer Close. Edit Mode: Cancel + Apply; Apply holds the change until the page Save and shows an Attention Alert "Public results changes apply when you save." Closing with unapplied changes raises the Dirty Navigation Modal.
- On page Save, if Make submissions public changed from off to on: confirmation Modal "Make Submissions Public?" (bid data becomes visible to vendors and the public), Make Public / Cancel. Cancel keeps Edit Mode.

### Release Cost Files (Edit Mode, bulk)
- Shown only when ALL are true: solicitation closed (Closed stage or later); Cost File is a response type; user has "Allowed to Release Cost File"; at least one cost file is unreleased. Prototype: response type and permission assumed true.
- Click marks every unreleased cost file for release; Attention Alert "Cost files will be released when you save."; rows show "Release pending".
- On Save: confirmation Modal "Release Cost Files?" ("Releasing cost files can't be undone. Agency users will be able to view and download every vendor's cost file."), Release Cost Files / Cancel. Confirmations run in order: Release Cost Files, then Make Submissions Public.
- When every cost file is released, the button is replaced by read-only text "All cost files released" (Edit Mode).
- **Audit:** every release records the user and the time; the Cost File Released column updates.

### Add Submission, Update Selected, Request Documents, Send Email
- Add Submission (Edit Mode): placeholder full page "New Submission" (Back to Submissions), note "Fields to be defined". OPEN.
- ~~Update Selected~~: removed 12/01/2026 (Kenyon), together with the row and header checkboxes in the Submissions table. No bulk update or row selection on this page.
- Request Documents, Send Email: existing flows, out of scope; placeholder modal Panels "Existing flow, to be designed separately".

### Vendor Submission Details (child record, full page)
- Opened from a Submissions row; Tool Bar Back becomes "Back to Submissions" (Sub-view Back registry pattern). Legacy Detail and Attachments tabs become one scrolling page of cards (compact headers).
- Title Bar: title = vendor name, subtitle "Bid ID • Invitation #", action Print Submission (group "Submission actions"); status rail stays. Tool Bar: Back to Submissions · submission status Chip (Minimal) · Edit, or Cancel + Save.
- **ASSUMPTION:** this page has its own Edit Mode and Save that persist directly (legacy held changes until the parent page Save). Back with unsaved edits raises the Dirty Navigation Modal.
- **ASSUMPTION:** the solicitation Side Nav stays visible with "Submissions (n)" selected.
- Cards: Vendor; Respondee; Submission (vendor-provided, always read only; in Edit Mode each shows "Provided by the vendor. Not editable." with a lock icon); Pricing (Bid amount and Ranking editable; Discounted total read only); Agency Review (Responsive dropdown: No decision (default), Yes, No, Withdrawn; Buyer comment); Attachments (Download All; one row per required item: Cost File, Response File, Attachment A, dynamic; requirement + "Required", Title, File name, Status "On server", View and Download; Cost File row adds "Released by [user] on [MM/DD/YYYY h:mm AM/PM TZ]"; BAFO section placeholder).
- **Only 4 fields are editable:** Responsive, Buyer comment, Bid amount, Ranking. Everything else is vendor-provided and always read only.
- Release Cost File (Edit Mode, Cost File row, release conditions met): Attention Alert "[Vendor]'s cost file will be released when you save."; on Save confirmation Modal "Release Cost File?" worded for one vendor.
- **Audit:** a Bid amount change records the original value, the new value, the user and the time in Activity (Overview) (note under the field). Every cost file release records the user and the time.

### Open items
- Title Bar action order on the Submissions page.
- Submission status names and colors (placeholder "Submitted", Generic).
- Option lists for Line item detail, Show status, Vendor detail.
- Add Submission fields.
- Whether Bid amount and Ranking are hidden or locked before cost file release.
- Whether "Withdrawn" is also a submission Status.
- Whether Buyer comment is visible to vendors.
- BAFO section purpose and contents.
- Child page Save behavior and Side Nav visibility (ASSUMPTIONS above).
- Side Nav count "(n)" adornment spec.
- Time format with seconds (h:mm:ss) to be added to Gravity Data Formatting standards.

### Compliance and data handling
- Export Submissions and Print Submission output vendor and pricing data: sensitive; restrict by permission and log access (SOC 2 / NIST SP 800-53 AU-2, AC-3; TX-RAMP).
- Cost file release is irreversible and audited (user + time); confirmation required.
- Make Submissions Public exposes bid data to vendors and the public; confirmation required. Public notes and Buyer comment may be published; confirm visibility rules before release (legal/procurement review).
- Sample data only: Sample Vendor A–E, Bid IDs 10001–10005, example.com, 555 numbers, [User name].

### Accessibility
- Selection checkboxes named "Select [vendor]"; sortable headers expose aria-sort and announce the new order; empty Responsive cells read "No decision"; unreleased cost cells read "Not released".
- Title Bar action groups labelled "Solicitation actions" / "Submission actions".
- Panels: modal, focus trapped, background inert, Esc closes, focus returns to the trigger. Modals: Gravity Modal.
- Live region: mode changes, Apply, selection count, cost file release, sort.
- Status Chips and Alerts carry text; Public Results active state is also in its name and tooltip.

### States built (Submissions row on the canvas)
1 Read Only, Award Pending (all cost files released, results not public, Submissions Report shown) · 2 Edit Mode, Closed (some unreleased, two rows selected) · 3 Release pending Alert · 4 Release Cost Files confirmation · 5 Public Results Panel (Edit Mode) · 6 Make Submissions Public confirmation · 7 Bidding stage · 8 Empty · 9 Vendor Submission Details, Read Only · 10 Vendor Submission Details, Edit Mode.

## W. Awards page (built 11/24/2026)

The buyer records who wins the solicitation and for which line items. The award is a formal procurement record: it moves the solicitation to its final stage, can be published, and may be protested, so every decision must be clear, deliberate and auditable.

### Decisions (Kenyon, 11/24/2026)
- **Choosing winners: bid tabulation + bulk award (options a + c).** Line items are rows (in collapsible sections), bidders are columns showing each bidder's price for the line (quantity × unit price) and unit price, with a lowest-bid marker on the lowest price (arrow-down icon (Icon/Primary) at the left of the cell, hidden once that vendor is awarded the line); **awarded (selected) cells** in All Bids use Background/Positive Subtlest (changed from Very Subtle 11/25/2026); in Awarded Only the winning vendor name and amount are bold (500) (Split: the awarded vendor on each line; Lump Sum: winning vendors on included lines) (Kenyon 11/24/2026; tooltip and screen reader text "Lowest bid", so never color alone). Split: a labelled checkbox per bidder per line ("Award line n to [vendor], $price"); one or more bidders per line; the Award column shows the result. Bulk: select line items and choose **Award Selected** (Panel: bidders with their price for the selected lines, Rank, Responsive; Apply replaces the winners on those lines). Tablet/Phone, or more than 5 bidders: bidder columns give way to a per-line **Choose Winners** button that opens the **Award Line Item** Panel (option b as fallback).
  **Why:** the legacy screen's main failure is choosing without seeing prices; the tabulation keeps every price visible while choosing. Changing a decision is one checkbox and the totals update at once (bidder subtotals row, Award total), so trying different awards is cheap and nothing is hidden behind a cell click. Bulk covers the common case of one bidder winning most lines.
- **Lump Sum** is two visible, separate decisions: **Winning Vendors** (step 1: one or more vendors; Total for the included items, Responsive, Rank) and **Included** line items (step 2: per-line checkbox, all included by default, include-all per section). Bidder prices stay visible for comparison.
- **Award total:** Split = sum of the awarded prices. Lump Sum = sum of each winning vendor's total for the included line items.
- **Award Type** (Lump Sum / Split; Segmented Control, never a dropdown, always a value) is one stored value. Editable on Bidding Requirements (card renamed **Award Terms**, was Contract Terms) until the Closed stage; from Closed it is edited only on the Awards page (Edit Mode) and is read only on Bidding Requirements.
- **Non-responsive and withdrawn bidders are hidden** (note under the tables: "2 bidders are not shown: not responsive or withdrawn").
- **Split: every line item must be awarded** before Award is enabled (unawarded lines not allowed). An Info Alert states how many lines are still unawarded.
- **No Award status field.** Stage shows only in the Tool Bar Chip (Minimal): Closed = Generic, Award Pending = Generic, Awarded = Brand, Canceled = Generic, Rejected = Negative.
- **Stage changes are Tool Bar actions** (not Title Bar): **Cancel Solicitation**, **Reject**, **Award** (happy path; enabled only when the award is complete: Split every line awarded; Lump Sum at least one vendor and one included line). **Shown only in Edit Mode** (Kenyon 11/24/2026, Tool Bar visibility rule: Read Only shows only information and actions available to all users). Award saves the award with the stage change; Cancel Solicitation and Reject discard unsaved award changes; each confirmation leaves Edit Mode. Each opens a confirmation Modal naming the consequence: "Award Solicitation?" lists each winning vendor, their lines and amounts, and the award total. These answer the earlier open question of how Stage changes.
- Title Bar actions (Archive, Re-issue, Export) stay enabled in both modes (registry). **Export Award** is a Title Bar page output (Submissions precedent), every user; **sensitive: vendor and pricing data**.
- **Details (Kenyon 11/24/2026)** replaces the separate Notes and Public Results buttons and panels. One Tool Bar button labelled **Details** (no icon; available to every user) opens one non-modal **Details** Panel with three sections: **Award** (Award Type: Segmented Controller Lump Sum / Split with help text, Edit Mode only; Award date + time, editable in Edit Mode), **Internal Notes** (internal only, lock note), **Public Results** (Show awards on the Vendor Portal, Show award amounts, Public notes). Read Only: read only + Close; Edit Mode: Cancel + Apply (held until the page Save; Dirty Navigation Modal on unapplied changes). Changing Award Type shows an Attention Alert before Apply ("Changing to Lump Sum clears the n line items awarded" / "Changing to Split clears the n winning vendors chosen"); Apply clears those choices. On Save, turning Show awards or Show award amounts on asks "Make Award Public?".
- **Award date (Kenyon 11/24/2026, corrected: editable).** Edited in the Details panel, Award section, in Edit Mode: Gravity `DatePicker` (date) + `Input` (time, h:mm AM/PM; Gravity Time Picker gap G-1), in the viewer's local time zone (the time label names it). **Stored as UTC** (ISO 8601); the UI shows it in the viewer's local time zone as MM/DD/YYYY h:mm AM/PM TZ. Choosing a date with no time fills 12:00 PM; an invalid time blocks Apply with an inline error. If the Award date is still empty when the user confirms **Award**, it is set to that moment (the confirmation states the date). Production uses server time for the automatic value. Compliance: every change to the Award date is recorded in Activity (Overview) with the user and time (NIST SP 800-53 AU-3, AU-12; SOC 2 CC7.2).
- **Awards page availability:** enabled from the Closed stage until the solicitation is fully awarded; the Side Nav item is disabled otherwise (tooltip explains). Implemented where a page knows its stage (Submissions); other pages pass no stage yet.
- Panels for award choices follow page Edit Mode: their primary action is **Apply** (held until Save).

- **Layout update (Kenyon 11/24/2026): no summary strip.** The strip between the Tool Bar and the table is removed. A **sticky footer** at the bottom of the page (outside the table scroll, Tool Bar–style bar, right-aligned) shows **Items awarded** (Split: lines with a winner, "n of m"; Lump Sum: included lines once a winner is chosen) and **Award total**, both live. Award Type and Award date show only in the Details panel. The All bids / Awarded control is now a **Tool Bar two-state switch** immediately left of the Columns selector: a Gravity `ToolbarButton` with a "Show" caption (Text/XS, top-left) and a label showing the **current** view, **All Bids** or **Awarded Only**; each click switches views (no icon, no pressed state). Supersedes the strip described in the next bullet and the "Show" Segmented Control in the Table view toggle bullet.
- **Layout (Kenyon 11/24/2026, option A): table page, no cards.** Large tables never sit inside cards. An **Award summary strip** (one row under the Tool Bar, wraps when narrow) holds Award Type and Award date (both read-only text; strip content to be revisited), Award total (live), progress ("n of m" line items awarded, Split) or the winning vendors (Lump Sum), and the Show toggle. Award Type is edited only in the Details panel. The line items table fills the rest of the page with zero margin. Lump Sum winner choice is an **Award checkbox in a "Winning vendor" row** at the top of the table, one cell per bidder (Read Only: Awarded / Not awarded). **Bidder columns** are 152px, only as wide as the largest possible value ($##,###,###.##): a 20px slot at the left of the cell stacks the award checkbox (Edit Mode) or Awarded icon (Read Only) above the lowest-bid arrow, and the value sits to its right; Description takes any extra table width so bidder columns never stretch; the bid cell uses the standard cell text (Text M Regular), with the unit price as small subtext (Text S, Text/Secondary, truncates with tooltip; unit abbreviated, Hour → hr; the UOM column keeps the full word). **Bidder column headers** show only the vendor name, truncated on one line, plus an `info` icon opening a popover with Total bid, Rank and Responsive (Gravity Dropdown stand-in for Popover; logged in gaps). The strip is composed from Gravity components; logged as a pattern for review.

- **Implementation note (SegmentedControl).** Gravity `SegmentedControl` takes `activeIndex` = `"first"` | `"second"` and `onToggle` returns the same strings (not 0/1). Wrapper is `role="group"` (buttons use `aria-pressed`). Applies to Award Type here and on Bidding Requirements.
- **Table view toggle (Kenyon 11/24/2026).** A "Show" Segmented Control in the Award summary strip: **All bids** (bidder columns; no Award column) or **Awarded** (Award column only: winning vendor and amount per line). Works in Read Only and Edit Mode. In Edit Mode on Awarded, Split lines show **Choose Winners** (Award Line Item panel). Lump Sum keeps the Included column in both views; winners are chosen in the bidder column headers, so only on All bids. The toggle is always shown and enabled (Kenyon 11/24/2026); in compact mode (Tablet/Phone or more than 5 bidders) it defaults to Awarded. Columns selector lists only the columns of the current view.

### Audit and compliance
- Recording or changing an award, and every stage change, records the user, the time and the before/after values in Activity (Overview). The award basis (who, which items, what price) must be reconstructable from the record (protests, public-records requests).
- Making awards or award amounts public is a disclosure: confirmed on Save.
- Export Award contains vendor and pricing data: restrict by permission and log access (SOC 2, NIST SP 800-53 AU-2/AC-3, TX-RAMP). Legal or procurement review may be needed for notification wording on Award, Cancel and Reject.
- Internal notes are internal only (lock note); Public notes are published.

### Open items
- Vendor notifications on Award, Cancel Solicitation and Reject.
- Exact meaning and reversibility of Reject and Cancel Solicitation.
- Whether Closed is set by the system when bidding ends (no user action assumed).
- Awards page after Awarded: disabled by the rule; how users view or change a recorded award.
- Stage-change actions on every Side Nav page once each page knows the stage and the award state.

### States built (Awards row on the canvas)
1 Read Only, Award Pending, Split, three lines unawarded · 2 Edit Mode, Split tabulation · 3 Award Selected Panel · 4 Lump Sum, Edit Mode · 5 Details Panel, Edit Mode · 6 Award Solicitation? confirmation · 7 Tablet 768: Choose Winners + Award Line Item Panel · 8 Closed, nothing awarded.

## 1. Open items (visible placeholders, not resolved)

| # | Item | Where it shows | Placeholder |
|---|---|---|---|
| OI-1 | Key Dates timeline component and its Title Bar position | Title Bar (shared shell) | Title Bar left as is. It currently shows the approved workflow timeline progress bar (exception approved 10/22/2026), not a Key Dates timeline. Confirm whether the Key Dates mini timeline replaces it, sits beside it, or is the same component. |
| OI-4 | Whether Prevailing wage, Cooperative bid and Piggy-backable are public | Internal Planning card | Kept in the internal card with a dashed note until decided. |

## 2. Gravity gaps (logged, not invented)

| # | Gap | What the canvas does | Needed | Owner |
|---|---|---|---|---|
| G-1 | `Time Picker` exists in Gravity Figma (node 40005120:148870) but not in the React library | Gravity `Input` masked to **hh:mm xm zzz** (e.g. 02:00 PM PST) via its `transformers.onInput` prop, with a Gravity `clock` Icon in `suffixSlot` (Edit Mode only, matching the DatePicker trigger). Dates use `DatePicker` `triggerIcon = calendar`. The clock is decorative: no time dropdown. Cursor jumps to the end while typing. | React `TimePicker` (Figma Time Dropdown Row). Implementation task. | Design System / Eng |
| G-2 | `Input - Numeric` (Figma) not in React | Bid bond, Payment bond, Performance bond amounts and Target bid amount use `Input` with `inputmode="decimal"`; the unit is in the label ("Amount (%)", "Amount ($)"), not a slot (10/28/2026). No live currency formatting. | React numeric/currency input with $500,000.00 formatting. Implementation task. | Design System / Eng |
| G-3 | React `Chip` has no `Status` or `Style` props | Tool Bar Stage chip: `Style = Minimal` (transparent background and border) and `Status` dot set through the Chip's `--chip-dot` custom property (Bidding = `Icon-Positive`, Planning = `Icon-Attention`). Label text carries the meaning. | `Status` / `Style` props on React `Chip`. | Design System / Eng |
| G-4 | `Radio Group` and `Checkbox` have no Read Only state (Figma or React); only Disabled / Selected Disabled | Per the mode rule (section 0), Read Only uses the same controls with `disabled`. Disabled styling reads as "unavailable", and WCAG exempts disabled controls from contrast, so values may be hard to read. | A Read Only state for `Radio`, `Radio Group`, `Checkbox` (readable contrast, not focusable as an editor). | Design System (Kenyon) |
| G-5 | Resolved 10/26/2026: bond formats now use Gravity `Toggle` (has `disabled`) instead of `SegmentedControl`. | | | |
| G-6 | No ratified "internal only" treatment | Proposed, from existing parts only: separate section after a `Divider`, `h2` "Internal Only: Not Visible to Vendors" with `lock` icon, card title "Internal Planning (Internal Only)", `eye-off` icon in Card Actions. Same card styling otherwise. | Ratify or replace. Candidate for hub page §3 (cross-screen consistency). | Design System (Kenyon) |
| G-8 | Figma `Checkbox Group` not in React | Individual `Checkbox` components inside `fieldset` + `Legend`. | React `CheckboxGroup`. | Eng |

## 3. Decisions to confirm

1. **Shared shell changes (all Solicitation Details pages).** Applied to the shell so every page stays consistent (Gravity §3.2 rule 5):
   - Tool Bar: Type is now plain text (no chip, no border); Stage is a `Chip`, `Style = Minimal`, with `Status` from the Bid Stage mapping. New `stage` prop, default `bidding`. Every other page now shows "Bidding" (`Positive`) instead of "[Sol Stage]".
   - Side Nav: new `showLineItems` prop (default shown). Bidding Requirements hides Line Items when Line item is unchecked. Other artboards always show it (each artboard keeps its own state in the prototype).
2. **Side Nav differs from the brief.** The shell has a "Workflow" item above Setup and labels Q&A as "Q & A". Left unchanged to avoid changing every page. Confirm: remove Workflow? Rename to "Q&A"?
3. **"Edit in Q&A" is a text link.** Overview's echoed Solicitation administrator uses an icon-only edit link. Same pattern, two treatments: pick one for both pages.
4. **Timezone** shown as "PT" (sample). Source of the agency timezone is not specified.
5. **Overview conflict sample.** Overview shows a Special Notice conflict by default; Bidding Requirements State 1 shows none (State 4 shows it). Sample data only, but the two pages tell different stories in their default state.
6. **Required-field validation** on Save is not prototyped.

## 4. States built

| State | Artboard | Setup |
|---|---|---|
| 1 | Bidding Requirements | Read Only, Bidding, pre-bid Yes / On-site, General attachments with one row, Bid bond checked |
| 2 | Bidding Requirements: State 2, Edit Mode | Same data, Edit Mode (Surface/Edit Mode, Shadow/L3, Save + Cancel) |
| 3 | Bidding Requirements: State 3, Planning, pre-bid No | Read Only, Planning (Attention), Scheduled for publish on visible |
| 4 | Bidding Requirements: State 4, Eligibility conflict | Read Only, Bidding. Prefer Local = No; `Alert`, Status = Warning, at top of Eligibility |

The main artboard's Tweaks also expose these switches (stage, Edit Mode on load, pre-bid, eligibility conflict, Online Q&A).

## 5. Compliance and data handling

- **Target bid amount is sensitive financial data.** Internal users only; never on vendor-facing pages, exports, emails, notifications, search indexes or logs. Needs role-based access on read and write, and audit logging on change. Map to NIST SP 800-53 AC-3 / AC-6 (access), AU-2 / AU-12 (audit) and the SOC 2 confidentiality criteria; confirm TX-RAMP data classification.
- **Internal-only fields must be excluded server-side**, not hidden in the UI. Applies to the whole Internal Planning card (and to the three Yes/No fields until OI-4 is decided).
- **Sample data only.** No real agency names, people, emails or phone numbers. Bracketed placeholders match the rest of the canvas.

## 6. Accessibility notes

- Every input has a programmatic label (Gravity `label` prop, `Legend` in a `fieldset` for Radio Groups, checkbox groups; `Label` via `aria-labelledby` for the bond format and Yes/No Toggles).
- Revealed fields: controlling Radio Groups and checkboxes carry `aria-controls`; reveals and hides are announced in the page live region. Edit Mode on/off is announced.
- Radio Groups use native radios (arrow keys move selection). Bond format Toggles are switches (Space toggles); off = %, on = $, explained in an `aria-describedby` hint.
- Links and buttons have at least 24×24 px targets. Status is never color alone (Stage chip text; Alert heading and text; "(Internal Only)" title text + icons).
- After removing an attachment row, focus moves to Add Attachment.

## Technical requirements

Every UI element on Bidding Requirements, Distribution & Admin and Line Items mapped to `@planetbids/gravity`. Distribution & Admin rows are prefixed "D&A"; Line Items rows "LI". Other Solicitation Details screens are not mapped yet.

**Legend:** stock = Gravity component as shipped · **◐ override** = Gravity component with a documented, approved deviation · **⚠ gap** = no Gravity equivalent; build needed.

### Already on Gravity (stock)

| Element | Gravity component |
|---|---|
| LI: Line Items Table | `Table.Wrapper`, `Table`, `Table.Header`, `Table.Head` (`align`), `Table.Body`, `Table.Row` (`selected`), `Table.Cell`, `Table.EmptyState`; sticky headers via the fixed-headers CSS |
| LI: Row selection, Yes/No cells, "Editable by vendor" | `Checkbox` (disabled in Read Only) |
| LI: Tool Bar page tools | `Toolbar.Item`, `ToolbarButton` (`tertiary`, `lg`); trailing `Icon` on Group and Delete Rows only (Edit Columns, Edit Formulas, Add Section, Add Row are text-only, Kenyon 11/04/2026); overflow `SplitButton` (`primaryVariant = toolbar-secondary`) |
| LI: Panel tool bars | `Toolbar`, `Toolbar.Item`, `Toolbar.Filler`, `ToolbarButton` (Apply `primary`) |
| LI: Panel list actions | `ButtonIcon` (`tertiary-mono`, sm: chevron-up, chevron-down, edit, trash-2) |
| LI: Column / formula forms | `Input`, `Select` (`usePortal`), `Checkbox`, `Field` + `Field.Textarea` |
| LI: Formula operator, column and quick-formula chips | `ButtonChip` (`size = xs`) |
| LI: Panel footer Delete, Dirty Navigation Modal | `Button` (`negative-outline`, `primary`), `Modal` |
| DOC: Documents table | `Table.Wrapper`, `Table`, `Table.Header`, `Table.Head` (`align`, `aria-sort`), `Table.Body`, `Table.Row`, `Table.Cell`, `Table.EmptyState`; sort headers composed as on D&A Related Records (native button + `Icon` "code" rotated) |
| DOC: Title (Edit Mode), Public | `Input` (no label, `aria-label`, `status = negative` when empty on Save), `Checkbox` |
| DOC: Status | `Chip` (Minimal + `--chip-dot`, same override as the Tool Bar Stage chip) |
| DOC: Download, View, Remove | `ButtonIcon` (`tertiary-mono`, sm: download, eye), `Button` (`negative-outline`, xs) |
| DOC: Upload | `FileUpload` (dropzone only; `acceptedFileTypes`, `allowMultiple`, `browseText`, `dropHintText`, `description`), `Alert` (`negative`) for rejected files |
| DOC: Add Document | Toolbar `SplitButton` (`primaryVariant = toolbar-secondary`) via the Tool Bar `tools` prop (`type: 'split'`) |
| DOC: Tool Bar settings | `Toggle` (sm, Yes/No labels, label above as on Bidding Requirements bond Format), `Input` "Download cost ($)"; folded: `ToolbarButton` or Split Button item, then `Modal` with `SettingToggle` and `Input` |
| DOC: Add from Library panel list | `SearchInput`, `CardSelector` (`triggerType = checkbox`), `Button` |
| DOC: Wizard step 1 | `CardSelector` (`triggerType = radio`), `Button`; legacy illustrations not reproduced |
| PB: Prospective bidders table | `Table` family (as Documents); selection `Checkbox`; status `Chip` (Minimal + `--chip-dot`); vendor name as a native button styled as a link |
| PB: Add, Update Status, detail, Send Email panels | Panel stand-in (see gap) with `SearchInput`, `CardSelector` (radio), `Input`, `Select` (`onSelect`), `RadioGroup` (horizontal), `Field` + `Field.Textarea`, `Tabs`, `Alert` (`info`, `warning`), `SegmentedControl` (2 segments), `FileUpload`, `Button`, `Modal` (Dirty Navigation, Bidder Settings) |
| PB: Title Bar outputs | Shared Title Bar `outputs` prop: outline-mono `Button`s / Split Button items |
| AE: Two-pane list and detail | `Splitter` (vertical, collapsible with `panelLabels` below 760px), `Table` family (sortable headers, selected row), `Chip` (Minimal + dot), `Alert`, `Button`, `Icon`; detail email blocks composed from tokens |
| AE: Recipients | ≤5 recipients: Gravity `Dropdown` (`Dropdown.Trigger` styled with the Gravity `Button` text/sm classes, `Dropdown.Label`, static name/email list). >5: `Button` variant `text` sm "View Recipients" (text button, no background; Kenyon 11/16/2026) in each email; modal Panel (stand-in, as the other AE panels) with `SearchInput`, `Table` (fixed header) and footer `Button`s Export Recipients (tertiary) and Close (secondary) |
| AE: Search and Filter | Same as Vault Documents: search toggle `ToolbarButton` (search icon) opening an inline 340px search cell with `ButtonIcon` x-circle (Clear Search) and x (Close Search); "Filter by" Gravity `Dropdown` (148px `Dropdown.Trigger`; `Dropdown.Label`, `Dropdown.CheckboxItem` + `Checkbox` right, `Dropdown.Separator`, footer `Dropdown.Item` "Clear all filters (n)"); shared Tool Bar `search` / `filter` props |
| AE: Acknowledgments page | Shared Tool Bar (`backLabel`/`onBack`, `search`, `filter`, `tools`); `Table` with sortable `Table.Head`s, pinned vendor column (sticky CSS, as before), `Icon` `check-circle` (Icon/Positive) + date; `Table.EmptyState`; zebra rows via `Background/Table Row` / `Background/Table Row Alt`; addendum info popover: Gravity `Dropdown` (non-modal) used as a popover ◐ override (variant stretching: Dropdown content holds read-only details, not menu items) — Gravity has no `Popover` component (⚠ gap: Popover) |
| AE: Post Addendum, Recall, Send Reminder | Panel stand-in (`Alert`, `Input`, `Field.Textarea`, `FileUpload`), `Modal` confirmations |
| D&A: Related Records tabs and panels | `Tabs` (`fontSize = xl`), `TabContent` |
| D&A: Related Records record cards (Record Mini-Detail) | Composed from `ButtonIcon` (external-link, `mono`, xs; copy, `tertiary-mono`, xs), `Chip` (Minimal + status dot), `ButtonChip` (xs toggles with `Icon` user / info), `Icon` (direct-link / indirect-link-2) and tokens, matching the Fast Forward design (product pattern, not a Gravity component) |
| D&A: Related Records Documents table | `Table` family; sort headers with `Icon` "code" rotated (the design's sort glyph) and `aria-sort` |
| Title Bar record actions (all pages): Archive, Re-issue, [Import, Line Items only], Export (order Kenyon 11/04/2026) (Export icon `download`) | `Button` `variant = outline-mono` (neutral, Kenyon 10/28/2026); Re-issue `aria-label = "Re-issue Solicitation"`, Export `aria-label = "Export Solicitation"` + `Icon` (archive, refresh-cw, download); enabled in both modes; Archive and Re-issue rendered only with Edit permission (`canEdit`); overflow `SplitButton` `primaryVariant = outline-mono` (default Export) |
| Title Bar workflow status rail (all pages) | Rail and panel are composed markup (rail = native `button` with segmented spans; panel = region with `progressbar`, `Icon`, link, and `ButtonIcon` `icon = x`, `variant = tertiary-mono` to close). Tokens: Background/Brand, Background/Attention, Background/Neutral, Surface/L3, Border/Subtle, Border/Focus. | ⚠ gap: Gravity has no status rail / collapsible progress pattern for the Title Bar; propose to the Design System. Approved exception 10/28/2026 (Kenyon). |
| D&A: Cards Notification Settings, Previously Notified Vendors, Administration, Related Records, Categories, Preferences and Restrictions | `Card`, `Card.Header`, `Card.Title`, `Card.Content`, `Card.Actions` (Export; "Edit in [page]" links) (Compact header per registry); max height 480px on Previously Notified Vendors and Categories |
| D&A: Categories sort (Number / Description) | `ButtonChip` (xs, sort direction) |
| D&A: By invitation only, Send notifications to the PlanetBids Vendor Network | `SettingToggle` (project component: `Label` + `Toggle`) |
| D&A: Clear Search, Export | `Button` `variant = text` + `Icon` |
| D&A: Previously Notified Vendors table | `Table`, `Table.Wrapper`, `Table.Header`, `Table.Row`, `Table.Head`, `Table.Body`, `Table.Cell`, `Table.EmptyState` |
| D&A: Find Vendors (primary), Send Email (secondary) | `Button` `variant = primary` / `secondary` + `Icon` |
| D&A: Solicitation administrator, Country, State/Province | `Select` |
| D&A: Email address rows, City, Zip/Postal code | `Input` |
| D&A: Remove email | `ButtonIcon` `icon = trash-2`, `variant = tertiary-mono`; not rendered in Read Only (edit-only functions rule, 10/28/2026) |
| D&A: Add Email | `Button` `variant = outline` + `Icon` plus |
| D&A: Category / Vendor type filters | `SearchInput`, `ButtonChip` (Show All / Selected Only), `CardSelector` checkbox list, `Chip` (count) |
| D&A: Local filter | `Checkbox` |
| D&A: Vendor results | `CardSelector` (`triggerType = checkbox`) |
| D&A: Dirty Navigation Modal | `Modal`, `Modal.Header`, `Modal.Body`, `Modal.Footer`, `Button` `negative-outline` / `primary` |
| Cards (Key Dates, Response Requirements, Eligibility, Restrictions, Contract Terms, Internal Planning) | `Card`, `Card.Header`, `Card.Title`, `Card.Content`, `Card.Actions` (eye-off icon on Internal Planning) |
| Text fields (Meeting address, Meeting link, License requirements, Contract Terms fields, Reference ID, Attachment label) | `Input` (embedded label; `readOnly` in Read Only) |
| Dropdown (Type of award) | `Select` (`readOnly` in Read Only) |
| Restriction | `RadioGroup` (horizontal, centered, no `Legend`, `aria-label` "Restriction"; `disabled` in Read Only) |
| Restrict to Local (Restrictions); Prefer Local, Inclusive (Eligibility); Pre-bid meeting, Attendance Required (Yes = required, No = optional) (Key Dates) | `Label` + `Toggle` (`size = sm`, `variant = normal`, `showTextLabels`, `textLabels` No / Yes; `disabled` in Read Only), one row, Toggle right-justified |
| Edit (Classifications, Groups, Preferences) | `Button`, `variant = outline`, `size = xs` + `Icon` edit; `aria-label` names the collection |
| Restrictions chooser: Done | `Button`, `variant = secondary`, `size = sm` |
| Restrictions chooser: search, tools, sort / show / type chips, checkbox list | `SearchInput`, `ButtonIcon` (sliders), `ButtonChip` (xs, sort direction / `aria-pressed`), `CardSelector` (`triggerType = checkbox`); same composition as the Overview Categories card |
| Selected Classifications / Groups / Preferences lists; "None" | Plain list and text with Gravity tokens |
| Response format | `RadioGroup` (horizontal, required via `Legend`; `disabled` in Read Only) |
| Date fields (Scheduled for publish on, Submissions due on, Meeting date) | `DatePicker`, `triggerIcon = calendar` |
| Additional details | `Field`, `Field.Label`, `Field.Textarea` |
| Group labels for radios and checkboxes | `Legend` |
| Bid / Payment / Performance bond format | `Toggle` (`size = md`, `variant = normal`, `showTextLabels`, `textLabels` off `%` / on `$`; `disabled` in Read Only) with `Label`. Replaced `SegmentedControl` 10/26/2026 (Kenyon): Toggle has a disabled state |
| Eligibility conflict; Scheduler "Time slot has other events" | `Alert`, `variant = warning` |
| Schedule button (per Scheduler field) | `Button`, `variant = outline`, `size = md`, text "Schedule" + `Icon` `grid`; `aria-label` "Schedule [field]"; Edit Mode only |
| Scheduler field value and conflict chip | Value: text styled with Gravity tokens. Conflict: `Chip`, Status = Attention, Style = Minimal, text "Possible conflict" (Status/Style set through CSS variables, G-3) |
| Add Attachment | `Button`, `variant = outline` + `Icon` |
| Remove attachment | `ButtonIcon`, `icon = trash-2`, `variant = tertiary-mono` (neutral, not red), `size = md`; `aria-label` and tooltip "Remove Attachment: [label]". Icon-only by Kenyon's decision 10/26/2026, a deliberate departure from the Gravit8r rule that destructive actions keep a text label (removing an unsaved row is undone by Cancel). Not rendered in Read Only (edit-only functions rule, Kenyon 10/28/2026) |
| Scheduler footer: Back to Calendar / Cancel / Use This Time Slot | `Button` `text` / `secondary` / `primary` inside `Modal.Footer` (note: `Modal.Footer` stretches buttons to equal width, so the Footer Button Placement left cluster isn't achievable) |
| Scheduler dialog | `Modal`, `Modal.Header` (title + subtitle), `Modal.Body`, `Modal.Footer` |
| Scheduler month navigation | `ButtonIcon` chevron-left / chevron-right |
| Internal Only section separator | `Divider` |
| Icons (calendar, clock, lock, eye-off, arrow-right, plus, trash, status-warning, chevrons) | `Icon` |
| Tool Bar, Edit / Cancel / Save, Phone Split Button | `Toolbar`, `Toolbar.Item`, `ToolbarButton`, `SplitButton` (shared shell); Edit and Save width: see ◐ override |

### ◐ override

| Element | Component | Override | Why stock didn't cover it | Approved |
|---|---|---|---|---|
| Summary page background | Page surface | Surface/L3 instead of the Read Only Surface/L0 | Long document page without cards; content sits directly on the page surface | Kenyon, 11/27/2026 |
| All table pages: Filter by + Columns (TRIAL) | Shared Tool Bar, `Dropdown` triggers | Columns moved from the right group to the left group beside Filter by (Gravity §3.5 puts Columns on the right); trailing `filter` / `columns` icons instead of a chevron; three responsive sizes (Wide text + icon, Medium count + icon, Small icon); these two shrink first; quick-clear circle-x removed | Keep table view controls together and use less Tool Bar width | Kenyon, 11/25/2026 (trial) |
| Table rows (Documents, Prospective Bidders, Distribution & Admin, Addenda & Emails, Acknowledgments, Recipients, Submissions, Attachments) | `Table.Row` | Zebra set per row (`data-alt`); hover Background/Hover on every row; selected row keeps Background/Selected with no hover | Library zebra (:nth-child) does not reach sc-for rows; library hover outranks selected (logged gap) | Kenyon, 11/20/2026 |
| Status column widths | `Table.Head` | Documents 160px (Chip "Uploading"), Submissions 148px (Minimal Chip "Submitted" + header info button) | Longest value must not truncate | Kenyon, 11/20/2026 |
| Submissions: Status Chip, Stage Chip (Closed, Award Pending) | `Chip` | Minimal style + status dot via CSS variables (G-3: React Chip has no Status/Style props) | No Status/Style props in React | Registry pattern |
| Scheduler conflict chip ("Possible conflict") | `Chip` (Status = Attention, Style = Minimal) | Text size: Text L → Label M Semi Bold size, line height and letter spacing (the md `Button` size); weight unchanged. Left and right padding removed (0) | Match the Schedule button beside it and sit closer to it | Kenyon, 11/18/2026 |
| Modal body height (Bidding Requirements, incl. Scheduler) | `Modal.Body` | `max-height` 25rem → hugs content, capped at the viewport (100vh − 220px), scrolls only when the viewport is too short | Stock 25rem cap forced a vertical scroll on the Scheduler calendar. Scheduler step 2 (time slots) keeps the calendar step's modal height; the slot list fills it and scrolls inside | Kenyon, 11/18/2026 |
| Tool Bar money input (Documents Download cost) | `Input` `variant = toolbar` (stock: no border, no radius) | Fills the 48px Tool Bar cell edge to edge (no cell padding, height 100%); floated label kept inside the cell (top 4px, no translate, no background notch) with the value below it; inset focus outline | Stock floated label sits on the top border and would overflow the Tool Bar | Approved 11/16/2026 (Kenyon, comment) |
| Tool Bar Edit, Cancel and Save buttons (all pages) | `ToolbarButton` | `min-width: 148px` (set by CSS on the rendered button), label centered, so Edit (Read Only), Cancel and Save (Edit Mode) share one width and the mode swap doesn't shift the bar. Label "Save Changes" shortened to "Save" | `ToolbarButton` sizes to its label; no width or min-width prop | Approved 11/04/2026 (Kenyon) |
| Card header, Compact variant (all cards, all Solicitation Details artboards) | `Card.Header`, `Card.Title` | Title font Heading M Semi Bold 24px / 32px -> **Heading S Semi Bold 20px / 28px** (size, line height, letter spacing, weight tokens); header padding Space-XL 24px (sides, bottom) -> **Space-M 12px** all sides; `Card` top padding Space-M 12px -> **0** (it stacked above the header's own 12px); card content side padding (page-level containers) 24px -> **16px** (Space-L), indented 4px from the title (Kenyon, 10/26/2026) | Usability testing: cards too large, too much wasted space. React `Card` has no size or compact prop | Approved 10/26/2026 (Kenyon). Applies to all future cards (project CLAUDE.md registry) |
| Tool Bar Stage | `Chip` | Background and border transparent (Minimal); dot via `--chip-dot` = `Icon-Positive` (Bidding) / `Icon-Attention` (Planning) | React `Chip` has no `Status` or `Style` props (Figma has both) | Spec, 10/26/2026 (Kenyon) |
| Read Only radio groups and checkboxes | `RadioGroup`, `Checkbox` | `disabled` used to mean Read Only (variant stretching) | No Read Only state exists; mode rule requires the same controls in both modes | Mode rule, 10/26/2026 (Kenyon) |
| Numeric amounts (Bid, Payment, Performance Bond amount; Target bid amount) | `Input` | **Right-aligned text**; **stacked chevron-up / chevron-down buttons in `suffixSlot`, built to the Figma `Numeric UpDown Buttons` spec** (48px column flush to the field's right edge, 1px Border/Subtle left divider and divider between, 16px Gravity `Icon`s; suffix slot repositioned to the edge; no $ prefix or % suffix: the unit is in the label, "Amount (%)" / "Amount ($)" / "Target bid amount ($)", Kenyon 10/28/2026; accessible name e.g. "Bid bond amount (%)" keeps the visible label; value right-aligned 8px from the stepper divider; Gravity Input's built-in right padding (suffix + 24px) and floating-label right inset are overridden to suffix + 8px, Read Only 16px; each field is at least as wide as its floating label so neither value nor label clips, Kenyon 10/28/2026), step % 1 / $ 1,000, clamped 0 to max, disabled at limits, ArrowUp/ArrowDown step, `role="spinbutton"` with `aria-valuenow/min/max/valuetext`; buttons hidden in Read Only. Stand-in until React `Input - Numeric` ships | React `Input` has no numeric mode, alignment or stepper | Approved 10/26/2026 (Kenyon) |
| Bond Format toggle (% / $) | `Toggle` `size = md`, `variant = normal`, text labels % / $ | Track Background/Brand and label Text/Primary-Inverse in **both** positions; disabled (Read Only) keeps Gravity styling | Stock unchecked track is gray, which reads as "off"; % and $ are equal choices. Stock alternative with no override: `variant = subtle` (Background/Brand-Subtle in both positions) | 10/28/2026 (Kenyon) |
| Bond Common Values (Bid, Payment, Performance) | `ButtonChip` (`size = xs`, `isActive` + `aria-pressed`) | Rendered as one block: 2×2 grid of **identical buttons**: same width (widest label) and 24px height, text centered, **no gap, margin or radius**; borders drawn as inset 1px lines so every seam is a **single** line (no doubled border between rows or columns); block height 48px, matching Amount; outer corners of the block rounded 8px (Border-Radius-S) with a 1px Border/Primary container border (same color and width as the seams), drawn as an overlay above the buttons so it stays visible and follows the rounded corners, inner corners square; selected = Background/Selected fill with Text/Selected only (no border change). Accessibility: selection is shown by fill color plus the matching value in Amount and `aria-pressed`. Sits immediately after the Amount field with the same 16px gap as Format to Amount (Amount container hugs the field). Hidden in Read Only (approved exception) | No grouped / button-grid variant of `ButtonChip` (or a `ButtonGroup` in React) | Approved 10/26/2026 (Kenyon) |
| Scheduler busy time slots | `CardSelector` | Background `--sch-busy-bg` = Background/Warning Subtlest | Requested token Background/Alert Subtlest does not exist (see open question) | Requested and Scheduler layout approved 10/26/2026 (Kenyon); token pending |
| Scheduler off-hours time slots | `CardSelector` | Background/Subtlest fill; time label Text/Secondary | No dimmed or secondary state | Requested and Scheduler layout approved 10/26/2026 (Kenyon) |
| Time slot list | `CardSelector` (radio) | Used for a 48-row selectable time list (variant stretching) | No compact time list in React; Figma Time Dropdown Row not shipped | Scheduler layout approved 10/26/2026 (Kenyon) |

### Submissions: components (stock)
| Element | Component |
|---|---|
| Submissions table, attachments table | `Table` (Wrapper, Header, Head, Body, Row, Cell, EmptyState), `Checkbox` (selection), `Chip` (status) |
| Tool Bar tools, search, Filter by, Columns | `ToolbarButton` (active state for Public Results), `Dropdown` (Trigger, Content, Label, CheckboxItem, Separator, Item), `ButtonIcon` |
| Title Bar outputs and Print Submission | `Button` `outline-mono` + `Icon` |
| Alerts (release pending, public results applied) | `Alert` `variant = attention` |
| Confirmations, Dirty Navigation | `Modal` (Header, Body, Footer), `Button` |
| Public Results fields | `Checkbox`, `Field` + `Field.Textarea`, `Select` + `Field.HelpText` |
| Details cards and fields | `Card` (compact header override), `Input`, `Select`, `Field.Textarea`, `Button`, `ButtonIcon` |

### Awards: components (stock)
| Element | Component |
|---|---|
| Award Type | `SegmentedControl` (2 options) in a `fieldset` + `Legend` |
| Award summary strip (Award Type, Award date, total, progress, Show) | Text label-value pairs, `SegmentedControl` (Show) |
| Details Panel (Award, Internal Notes, Public Results) | `ToolbarButton` "Details"; Panel stand-in with `SegmentedControl` + `Legend` (Award Type), text (Award date), `Alert` (attention, type change), `Field` + `Field.Textarea`, `Checkbox` |
| Public notes | `Field` + `Field.Textarea` |
| Bid tabulation, Winning Vendors | `Table` (Wrapper, Head, Row, Cell), `Checkbox`, Lowest bid marker: `Icon` `arrow-down` (`Icon/Primary`, no circle), left in the cell, hidden when that vendor is awarded the line; awarded cell tint `Background/Positive Subtlest` (replaced the "Lowest" Badge, Kenyon 11/24/2026; composed, logged for review), `ButtonIcon` (section collapse), `Button` (Choose Winners) |
| Stage changes, Public Results, Award Selected | `ToolbarButton` via the shared Tool Bar |
| Confirmations | `Modal` |
| Info / Attention messages | `Alert` |

### ⚠ gap

| Element | Stand-in today | Build |
|---|---|---|
| Summary: "On this page" outline (anchor navigation, scroll-spy) | Composed nav + list | Gravity anchor-navigation component |
| Summary: label-value pairs | Composed `dl` grid | Gravity description-list component |
| Summary: print stylesheet | Page-level `@media print` rules | Gravity print pattern |
| Activity card (Overview) | Composed in the Requests Activity card pattern: `Card` + `ButtonChip` filters + list + `ButtonIcon` expand | Gravity Activity / timeline component (shared by Requests and Solicitations) |
| Awards: Columns icon for Awarded only (frame + header + check mark) | Inline SVG to the Gravity icon spec | Add to the Gravity icon library with "table-columns" |
| Tool Bar Columns icon (table columns: header row over three columns) | Inline SVG drawn to the Gravity icon spec (24px, 1.5 stroke, round caps, currentColor), based on Gravity `layout` | Add a "table-columns" icon to the Gravity icon library (Figma + React) |
| Proposal to Gravity: Tool Bar table controls | Trial pattern on Solicitation Details (left group: search, Filter by, Columns; compact sizes) | If the trial holds, update the Header, Title Bar and Tool Bar Standards page (§3.5 control order, table controls) |
| Awards: page footer (Award total, Items awarded) | Composed bar (Surface L3, top border) below the table | Gravity page or table summary footer pattern |
| Awards: bidder details popover | Gravity Dropdown (non-modal, anchored) with Total bid, Rank, Responsive | Gravity Popover component |
| Awards: lowest-bid cell marker | Cell tint + arrow-down icon (composed) | Gravity table cell "highlight" state with a leading status icon |
| Awards: Award summary strip | Composed row (Gravity controls) between the Tool Bar and the table | Gravity pattern for a page summary strip above a table |
| Awards: Award Selected, Award Line Item, Details Panels | Panel stand-in | Gravity `Panel` in React |
| Awards: Award as a positive action in the Tool Bar | `ToolbarButton` (tertiary) with an award icon; the Tool Bar has no Specialty/positive variant | Positive Toolbar Button or guidance |
| Submissions: Public Results, Request Documents, Send Email Panels | Panel stand-in (same as other pages) | Gravity `Panel` in the React bundle |
| Side Nav count adornment "(n)" | Plain text in the item label | Gravity spec for a count adornment on `Menu/Item` SideNav Item |
| Date-time with seconds (h:mm:ss) | Rendered as MM/DD/YYYY h:mm:ss AM/PM TZ | Add to Gravity Data Formatting standards |
| Table selected row hover (library defect) | Page CSS override again (Kenyon 11/20/2026: a selected row never shows hover) | Web component library: a selected `Table.Row` shows no hover effect (selected rule must outrank the hover rule). Confirm the expected behavior in the Gravity Figma Table row states |
| AE: Tool Bar search cell | Raw `<input>` in the Tool Bar cell (Vault Documents pattern), styled with Gravity tokens: no border, no radius, Background/Primary, 16px Ubuntu | Gravity Tool Bar filter input (the `SearchInput` toolbar variant carries a border/radius in this cell) |
| AE: Search match highlight | `<mark>` with Background/Attention Subtle | Highlight token and pattern |
| PB: Prospective bidder status | `Chip` Minimal with prototype values | Status list and Chip mapping |
| PB: Date added | `Input` (MM/DD/YYYY) | `DatePicker` usage confirmed for this field |
| DOC: Add from Library and Add a Document panels | Panel stand-in (`dc-` CSS; same as Distribution & Admin and Line Items) | Gravity `Panel` in the React bundle |
| DOC: Download cost | `Input` with "($)" in the label, value formatted to two decimals on blur | React `Input - Numeric` / currency |
| DOC: Document status | `Chip` Minimal with prototype values | Document status list and Chip mapping |
| LI: Columns / Formulas Panel | Distribution & Admin Panel stand-in (`li-` CSS): modal, right edge, 50% max 600px, 90% below 1024px, 72/56px header, scrim, focus trap | Gravity `Panel` in the React bundle |
| LI: Section rows (Figma Row Group Header) | `Table.Row` + one `Table.Cell` spanning all columns, Background/Subtlest, Heading XS | Grouped-row / section-header part for `Table` |
| LI: Tool Bar Delete Rows (Figma: negative outline) | `ToolbarButton` `tertiary` | Destructive `ToolbarButton` variant |
| LI: Formula expression builder | `Field.Textarea` + `ButtonChip`s that append tokens | Formula builder / token input component |
| D&A: Vendor Search Panel | Hand-built stand-in to the Panel Standards (tokens, 72px header, scrim, focus trap, inert background). Gravity `Panel` exists in Storybook (`blocking`, `width`, `footer`) but is **not in this prototype's bundle**. Approved by Kenyon 10/28/2026 | Refresh the prototype's Gravity bundle; swap to `Panel` `blocking`, `width` 50%/600 |
| D&A: Results empty state | `EmptyState` exists in Gravity but not in this bundle; built from `Icon` + tokens (reuses the EmptyState gap) | `EmptyState` (bundle refresh) |
| D&A: Multi-select (Category, Vendor type) | No multi-select in Gravity (`Select` is single-select); Categories chooser pattern used (Kenyon 10/28/2026) | Multi-select component |
| D&A: Read-only echo with "Edit in [page]" link | Text link in the section heading row + plain label/value rows (tokens) | Echo / label-value pattern (`Stat` in Storybook may cover the value part) |
| Scheduler icon | Gravity icon set (Feather-based) has no calendar-plus-time, calendar-search or schedule icon; `calendar` and `clock` are already used by the date and time fields. `grid` stands in for the Scheduler's heatmap and slot grid. | A dedicated Scheduler / availability icon in the Gravity icon set |
| Time fields (Publish time, Due time, Meeting time) | `Input` with `transformers` mask hh:mm xm zzz + clock `Icon` in `suffixSlot` | `TimePicker` (Figma Time Picker + Time Dropdown Row) |
| Scheduler month grid with load heatmap | Native buttons in a CSS grid, Gravity tokens only (accepted with the Scheduler layout, 10/26/2026) | `Calendar` (inline month grid with per-day state / heat levels) |
| Business hours divider in time slot list | 1px dashed `Border/Subtle` line | Dashed style for `Divider` |
| Amounts (bonds, Target bid amount) | `Input`, unit in the label; bonds use `transformers` masks (% 2 decimals; $ whole dollars with separators) | Numeric / currency input (Figma `Input - Numeric`). **Required dependency for the Jira tickets** (see 0k) |
| Q&A due on value | Plain label + value text with read-only Input metrics (tokens only), no Input: the value is not editable on this page (Kenyon, 10/26/2026). Same treatment as Overview's Solicitation administrator | Read-only display / label-value component |
| "Edit in Q&A", "Go to Line Items" | Native `<a>` with `Text-Link` tokens + `Icon` | Link component |
| Empty values ("None" for Preferences, General Attachments) | Plain text, tokens | `EmptyState` (or a ruling that plain "None" is correct) |
| Internal Only treatment | Section heading + lock `Icon` + "(Internal Only)" card title | Ratified internal-only pattern |
| Dashed placeholder boxes | Prototype-only annotations | None: remove when the open items close |

### Open questions (technical)

- Which token is "Background/Alert Subtlest"? Not in Gravity; Warning Subtlest stands in.
- Map the other Solicitation Details screens (Overview and the shared shell) into this section.


### Table controls trial (Kenyon 11/25/2026)
- Search, Filter by and Columns on every table page, together in the Tool Bar left group (see the override row). Added to **Documents** (search title or file name; filters Status, Public, Uploaded By) and **Prospective Bidders** (search vendor, contact or email; filters Status, Type, Pre-Bid Meeting). Filter counts are faceted (each group respects the other groups and the search); empty result text: "No documents match the search or filters." / "No prospective bidders match the search or filters."
- Addenda & Emails and Acknowledgments keep search and Filter by and take the new Filter by style; Columns not added in this pass.

### Remembered view, no saved views (Kenyon 11/25/2026)
- Solicitation Details pages have **no Saved views** (the View Manager placeholder in the Columns menu is removed).
- Each table page remembers the user's **last Filter by selections and Columns settings** in the browser's localStorage (key `pb-sol-view:<userId>:<page>`: Submissions, Awards, Documents, Prospective Bidders, Addenda & Emails incl. Acknowledgments) and restores them on return. Nothing else is persisted: not search text, sort, the Awards Show switch, selection or panels.
- Privacy: stored values are filter option keys and column keys only (no vendor names or other PII, no financial values). Stored per browser and per device; clearing site data resets them. **Scope (Kenyon 11/25/2026): tied to the signed-in user and the screen; common to all solicitations; not shared across users or machines** (local to that browser on that machine). Signing in as another user on the same machine shows that user's own settings. The prototype has no sign-in, so the key uses a `[userId]` placeholder.

### Awards: Bid columns in the Columns menu (Kenyon 11/25/2026)
- The Tool Bar Show switch (All Bids / Awarded Only) is removed. Its replacement is a **"Bid columns"** single-choice group at the top of the Columns menu: **All** (bidder columns, no Award column; label shortened from "All bids") or **Awarded only** (Award column; bidder columns listed but unchecked and disabled). Lump Sum keeps the Included column in both.
- Remembered with the other column settings (per user and screen).
- **Empty states:** in Read Only, Awarded only with nothing awarded yet shows "No line items are awarded yet. To see and compare every bid, open Columns and choose All under Bid columns." The **Columns button icon shows the mode**: the table-columns icon for All, an awarded-only icon (same frame and header, a check mark in place of the columns) for Awarded only; the accessible name and tooltip include it ("Columns, bid columns: Awarded only, 5 of 8 shown"). A search or filters with no matches shows "No line items match the search or filters." In Edit Mode, Awarded only keeps the rows (Choose Winners).


## Activity (replaces Comments & History, Kenyon 11/27/2026)
- **No Comments & History page.** Removed from the Side Nav. The log is an **Activity card on Overview, after Special Notices**, following the Requests module Activity card, plus a **full-screen "View All Activity"** view. From View All Activity, Back to Overview or selecting **Overview** in the Side Nav returns to the Overview page (Kenyon 12/04/2026). References elsewhere now read "recorded in Activity".
- **Card:** title "Activity"; **+ (Add Comment)** in the card header; **Show: All / Comments / History** (Gravity `ButtonChip`, `aria-pressed`); newest first; each entry has a type icon (comment: message-square; history: settings), the summary in bold, date and time (local time zone; stored UTC), and a chevron to expand details when there are any; scrolls inside the card (420px); "View All Activity" link at the bottom.
- **Full screen:** opened from the card; Tool Bar "← Back to Overview", search (activity, details, user), Filter by (**Type**, **User**, **Date**: last 7 days / last 30 days / older), Columns (Date & Time, User, Type, Activity (fixed), Details). Table page, zero margin, newest first; the Activity column is the row identifier. **Export Activity** is a Title Bar output. Filters and columns are remembered per user (`pb-sol-view:<userId>:activity`).
- **Who can comment (Kenyon):** users with **Edit or Comment** permission, in **Read Only and Edit Mode** (Comment is a separate permission from Edit). The + button and the Tool Bar "Add Comment" show only for them. ◐ Exception to the Tool Bar visibility rule (permission-gated actions only in Edit Mode): Add Comment is allowed in Read Only by decision.
- **Card updates (Kenyon 11/27/2026):** "View All Activity" sits in the card header (left of +). **Comments are added in the card**: + opens an inline comment box at the top of the card ("Add a comment.", + disabled while open) with **Cancel / Save** at the bottom of the card (Save disabled until text). Clicking anywhere on an entry's header expands or collapses it (entries with details; pointer cursor and hover), not only the chevron. Full screen keeps the Add Comment modal. Full-screen Title Bar subtitle: **"RFQ-00-000 • Activity"** (record ID, then the sub-detail name, Gravity " • " separator). [CONFIRM: @mention to notify, as in Requests.]
- **Full-screen rows open a Panel (Kenyon 11/27/2026):** rows have the row hover and pointer; clicking a row opens the **activity item in a Panel** (header: Comment or History, subtitle "date time • user"; Date & Time, User, Type, Activity, Details; Close). **Add Comment is a Panel** too (subtitle "Internal only"; Comment textarea; Cancel + Add Comment); closing it with text opens the Dirty Navigation Modal (Discard Changes / Keep Editing). Both are modal Panels (Esc, scrim, x close; focus trapped; focus returns to Add Comment).
- **Add Comment (full screen, superseded by the Panel above):** Gravity Modal "Add Comment" (subtitle "Internal only"), Field "Comment" (textarea), Cancel + Add Comment (disabled until text). Posts **immediately** (not held for Save) with the user and time; a Toast confirms. Comments are **internal only**: never shown to vendors or the public.
- **Audit and compliance:** the log is append-only in the UI (no edit or delete of entries or comments). Each entry records who, what and when; history entries carry before/after values where relevant (e.g. bid amount). Supports NIST SP 800-53 AU-2, AU-3, AU-9, AU-12 and SOC 2 CC7.2. **Export** includes internal comments, so it is an internal record. [CONFIRM: export format (CSV/PDF), whether exports are themselves logged, and legal review for releasing exports under public-records requests.]
- Sample entries use neutral placeholders (Sample User A/B/C, [Request title], [Current user]).


## Summary (Kenyon 11/27/2026)
- **Purpose:** one long, read-only rendering of all solicitation data (it can run to hundreds of line items and hundreds of vendors). No cards: document style in main content, on **Surface/L3** (◐ deviation from the Read Only Surface/L0, Kenyon 11/27/2026: a document page with no cards). No Edit Mode (Tool Bar has no Edit / Save: shared Tool Bar `noEdit`).
- **Navigation:** sticky **"On this page"** outline on the right (240px; sections with counts, Solicitation Details sub-groups indented; scroll-spy highlights the current section, `aria-current`). When main content is narrower than about 1100px (Desktop with the Side Nav open, Tablet, Phone) it becomes a sticky **"Jump to section"** select at the top. **Back to top** button after one screen of scrolling.
- **Sections** (outline and print use the same order): Solicitation Details (Identification, Dates, Bidding Requirements, Award Terms, Categories, Department and Contact, Restrictions and Special Notices, Scope of Services), Line Items, Notified Vendors, Prospective Bidders, Addenda, Submissions, Email History. **Activity is not included** (Kenyon).
- **Type and dividers:** section heading Heading M with count, sticky while its section scrolls, 2px Border/Primary top rule and 48px space between sections; sub-groups Heading XS with 1px Border/Subtle between; label-value pairs in two columns (labels Text/Secondary, 220px; stacked on Phone); empty values "Not set" (Text/Tertiary). Every section collapses from its heading (whole heading row toggles; chevron is the keyboard control); Tool Bar **Collapse All / Expand All**.
  - Previous (11/27/2026): **Large tables:** read-only Gravity tables (zebra, sticky header under the section heading), row identifier bold. **First 25 rows**, then "Showing 25 of n. **Show all n**" (and "Show first 25" to shrink back).
- **Print preview (v3, 12/03/2026, Kenyon):** "The main content of this screen is a print preview of the user's selections. All data must be shown in readable report output format, not using scrollable tables." Every row is shown (no 25-row limit, no Show all); lists use label-value pairs, static report tables that wrap (header repeats on each printed page; rows never split) and record blocks.
- **Section On/Off:** each section heading has a right-aligned On/Off Toggle (small size), synced with the toggle on its row in On this page and with the narrow-screen Print dialog. **Off:** the section stays on the page, collapsed (its chevron is disabled), heading in disabled text, with a neutral Badge (subtle, default) "Will not print"; it is left out of print. Turning it back on expands it. The Notified Vendors and Submissions headings also show their sub-option toggles ("Compact", "Exclude line items"; labeled, On/Off) before the section toggle, separated by a divider, synced with On this page and disabled while the section is off (12/03/2026). On this page lists sections only (Solicitation Details sub-groups removed 12/03/2026); off items use disabled text and still scroll to their section.
- **Sections and their report format** (order): Solicitation Details (label-value groups) · Line Items (report table: #, Section, Description, UOM, Qty) · Notified Vendors · Prospective Bidders (report table) · Addenda (report table) · Submissions · **Q&A** (added 12/03/2026, above Email History) · Email History (report table).
- **Notified Vendors:** notification summary first ([Agency] Vendor List with "n vendors notified"; each notification date and time with "n vendors notified"; "Using criteria" with the criteria, e.g. Category codes). **Full (default):** one block per vendor: name (Vendor ID), address, city/state/zip, country | Contact, Phone, Fax, Email | **Vendor types** codes (all contact information). **Compact:** summarizes instead of listing details: the summary plus "Vendors" with each Name (Vendor ID) only (legacy compact print). Compact applies on the page and in print.
- **Submissions:** one record per submission: vendor and submission ID, then Amount, Rank, Format, Submitted, Responsive, then its **line items** (#, Description, UOM, Qty, Unit price, Extended) with a Total that equals the submission amount. **Exclude line items** hides the line items (page and print).
- **Q&A:** every question with its answer: number and question, "Submitted by [vendor] on [date]", Answer, and where it was released (Addendum and date). Prototype uses neutral placeholders ([Question n] / [Answer n]).
- **Find in summary (Tool Bar search):** highlights every match (CSS Custom Highlight API, no DOM change) with **Previous / Next** and "n of m"; while searching, every section is expanded and all rows are shown so nothing is missed.
- **Print** (Tool Bar button, every user; moved from the Title Bar 12/03/2026, Kenyon): sections to print are chosen with an on/off toggle on each row of the **On this page** outline (all on by default), plus nested option toggles Notified Vendors > Compact and Submissions > Exclude line items (off by default; disabled while their section is off), from the legacy print options. Section toggles show or hide the section on the page and in print (12/03/2026 v2, Kenyon: "the main page content visibility should follow the toggles"); Compact and Exclude line items affect print only. Toggles show On/Off text labels and use the small size. Outline items use primary text; off items use disabled text and do not scroll. Off sections drop out of the "Jump to section" select. With every section off the page says "All sections are off. Turn a section on in On this page to show it." The outline is 300px wide (was 240px) to fit the toggles. Print is disabled when every section is off. When the outline is hidden (main content under ~1100px, Tablet, Phone), Print opens the Choose Sections dialog (same selections). Printing shows all rows and starts each section on a new page.
  - Previous behavior (11/27/2026): **Print Summary** (Title Bar output, every user): Modal "Print Summary / Choose sections to print": a checkbox per section in outline order, nested options (Notified Vendors > Compact; Submissions > Exclude line items; disabled when the section is off); Select All / Select None (left), Cancel + **Preview** (right). Preview opens the browser print preview of the print stylesheet: chosen sections only, all rows, no shell, outline or controls, a page break before each section, and a line "Printed by [user] on [date time]". [CONFIRM: running header/footer and page numbers in the production print service.]
- **Compliance:** printed summaries include vendor contact details and bid amounts. Production should record each print in Activity (user, time, sections). Releasing a printed summary outside the agency (e.g. public-records requests) may need legal review.
  - Superseded by v3 (12/03/2026): **Notified Vendors in print** (12/03/2026, Kenyon, from the legacy Vendor Notification print): the on-screen table is replaced by (1) a notification summary: the agency vendor list with "n vendors notified", then each notification date and time with "n vendors notified" and "using criteria" (for example Category codes); (2) the vendor list. **Compact on:** "Vendor name (Vendor ID)" only, in 3 columns. **Compact off (default, full):** one block per vendor: name (Vendor ID), address, city/state/zip, country | Contact, Phone, Fax, Email | certification codes. Rows never split across pages.
  - Compliance: the full version prints vendor contact details (PII); the Activity print log should record whether Compact was on.
- Exclude line items (Submissions): hides each submission's line items (12/03/2026).
- **Collapse All / Expand All** (fix 12/03/2026): acts on sections that are on (off sections stay collapsed and do not count toward the label); disabled while Find in summary has text (every section is expanded so nothing is missed) and when every section is off.
- Compliance: the preview and the print show bid amounts and vendor contact details (PII) to anyone who can open Summary; confirm Summary access is limited to users allowed to see submissions before Bid opening/Release (NIST AC-3, SOC 2 CC6.1). Q&A shows the submitting vendor; the public Q&A should stay anonymous.
- **Performance:** the preview renders every row (hundreds of vendors, line items per submission); production needs incremental rendering for long sections without changing the report output.

## Reports (11/27/2026)

**Layout.** Overview with full-screen details (decision: Kenyon). Body Surface/L0.
- Solicitation Reports cards: Participation (funnel Notified > Prospective bidders > Downloaded files > Submitted > Awarded), Ethnicity and Gender (top 5 / all), Classification (top 8 with full names in tooltips), Cost Savings (Target bid amount, Award total, Savings, Lowest / Median / Mean / Highest bid).
- Saved Reports: user-generated reports as cards in their own sub-header section, visually distinct (Brand left rule + "Saved report" tag). Create Report opens the existing builder (unchanged, implemented 1:1).
- Every card has only View Report, which opens the report full screen (subtitle "RFQ-00-000 • [Report name]", Back to Reports).

**Full-screen views.**
- Participation: funnel steps act as stage filters (aria-pressed); table Vendor, Prospective Bidder, Downloaded Files, Submitted, Format, Submission Amount, Awarded, Local, Certifications; sticky totals row; search, Filter (Location, Submission), Columns.
- Ethnicity and Gender / Classification: Group menu (Notified Vendors, Prospective Bidders, Submitted Bids, Awarded), Include unspecified toggle (off by default), Chart / Table switch per chart.
- Cost Savings: key figures, bid range strip, submissions table (difference from lowest, responsive). When no target bid amount exists, Savings shows "Not available" with the reason and where to add it.
- Settings are kept per report (per user and screen, same rule as Remembered table view).

**Business rules.**
- No small-count suppression (decision: Kenyon).
- Percentages use the selected group's count as the denominator; Classification can exceed 100% in total because vendors hold several classifications.
- Withdrawn submissions are excluded from bid statistics.
- Export and Print create an Activity entry (user, time, report, settings).

**Compliance and legal.**
- Ethnicity and gender are self-reported vendor demographic data. Showing them without small-count suppression can make individual vendors identifiable when a group is small (e.g. Awarded = 2). Flag for legal/privacy review before release, and confirm agency-side role permissions (who can open the Ethnicity and Gender report and export it).
- Exports of submission amounts before award may be restricted by agency policy or public records rules; confirm with legal. Exports and prints must be audit logged (SOC 2 CC7, NIST SP 800-53 AU-2/AU-3, TX-RAMP).
- All counts and amounts in the prototype are sample data and labeled "Sample data".

**Gaps.** Gravity has no chart, bar, funnel, KPI or range components (drawn with tokens); no Toast provider usable in canvas (drawn per Toast spec).

**Tile style (11/27/2026, Kenyon).** Funnel and key-figure tiles use outlined containers (Surface/L3 fill, 1px Border/Subtle; no shadow when on a card, Shadow/L2 only directly on the page) instead of tinted backgrounds; the selected funnel step shows a 2px Brand border.

**Chart cards (11/27/2026, Kenyon).** In the Ethnicity and Gender and Classification full-screen views, each chart is in its own card; the basis line ("Based on n [group]. Data as of ...") is the card description.

**Bid range labels (11/27/2026, Kenyon).** Labels on the bid range strip are set at 45 degrees so close values (e.g. median and mean) stay readable.

**Participation cards (11/27/2026, Kenyon).** The Participation full screen groups the funnel and the vendor table into two cards ("Participation Funnel", "Vendors (n)"); the table scrolls inside its card with the totals row sticky at the bottom.

**Cost Savings cards (11/27/2026, Kenyon).** In the Cost Savings full screen, Bid range and Submissions are each in their own card.

**Key Figures card (11/27/2026, Kenyon).** Cost Savings full-screen key figures are tiles on a "Key Figures" card (with the target-amount alert); tiles on cards have no shadow.

**Chart contrast (11/27/2026, Kenyon).** On cards, the bid range line uses Border/Primary and bar tracks use Border/Very Subtle so they stay visible against Surface/L3.

**Tables in cards (11/27/2026, Kenyon).** Tables inside cards get a 1px Border/Subtle container with rounded corners, inset from the card edges.

**Group order (11/27/2026, Kenyon).** Saved Reports come first on the Reports overview; built-in Solicitation Reports follow.

**Saved Reports empty state (11/27/2026, Kenyon).** When no saved reports exist, the group shows "No saved reports" with guidance to use Create Report; the count reads (0).

**Loading states (11/27/2026, Kenyon).** Reports can be slow to load, so each card has its own loading state (skeleton) and loads independently; the card title and View Report stay available. Opening a report full screen shows skeleton cards until its data arrives. Screen readers hear "Loading [report]"; the live region announces when the opened report has loaded. Prototype load times are illustrative. Production: define a timeout and an error state per card (e.g. "This report couldn't load. Try again.") and keep the rest of the page usable. Gravity gap: no Skeleton component (Spinner exists).

**Create Report placement (11/27/2026, Kenyon).** Create Report is right-aligned in the Saved Reports group header.

**Lowest bid marker (11/30/2026, Kenyon).** The lowest bid on each line is marked with a neutral feather (quill) icon (the feather suggests "lightest", i.e. lowest cost, without implying best) ("Lowest bid" tooltip and screen-reader name) instead of the down arrow, which other tables use for "lower than average". The marker is neutral, not positive, so the UI does not suggest the lowest price is the best choice. The awarded cell hides the marker. Gap: the `feather` glyph is drawn as inline SVG (Feather icon set) because it is not confirmed in the Gravity Icon set; add it to Gravity or confirm the name.

**Lowest bid marker position (11/30/2026, Kenyon, option A).** The feather sits right after its own amount (4px gap, 14px, upright) instead of at the cell's left edge, where it looked as close to the previous column's value as to its own and appeared to point at it. Bid columns are about 18px wider to keep amounts right-aligned across rows.

**Tool Bar Save fill (11/30/2026, Kenyon).** Save (and Edit / Cancel) fill their Tool Bar cell with no surrounding margin or padding, at the full 48px bar height, including the Split Button form used on narrow bars. Save plus its dropdown segment together are the same width as Edit and Cancel (148px); in this form Save / Edit shows no icon, the dropdown chevron takes its place. Gap: the Gravity SplitButton cannot be sized to a fixed width or take an icon, so the prototype composes it from a ToolbarButton and a Dropdown; Gravity should support a fixed-width Toolbar split button.

**Post Addendum warning copy (11/30/2026, Kenyon).** The "Releasing an addendum has consequences" alert ends with: "Click Apply to queue the addendum for release. When you save the Solicitation, the addendum will be released."

## Module Edit Mode (11/30/2026, Kenyon)

**Rule.** Read Only / Edit Mode is a single state for the whole Solicitation Details module (all Side Nav pages together). Navigating between pages never changes it. Only Edit, Save and Cancel change it, and the change applies to every page at once.
- Edit (any page): the whole module enters Edit Mode.
- Save (any page): saves the changes on every page and returns the module to Read Only.
- Cancel (any page): if any page has unsaved changes, one modal ("Discard unsaved changes?") lists those pages; Keep Editing stays in Edit Mode, Discard Changes discards every page's changes and returns to Read Only. With no unsaved changes, Cancel exits at once.
- Summary and Reports have no editable content; while the module is in Edit Mode their Tool Bar still shows Cancel and Save so the user can finish from any page.
- Actions that take effect immediately (Send Reminder, Send Email, Q&A Release) stay Read Only actions and are not part of the module save.

**Prototype.** Implemented once in the shared Tool Bar. Unsaved-change tracking is a stand-in (any input on a page in Edit Mode marks that page). In the canvas, Edit / Save / Cancel on one artboard updates every open artboard; state artboards pinned in Edit Mode keep their mode.

**Production / compliance (flag for engineering and security review).**
- The module edit session spans pages, so staged changes must be held server-side (or in a client draft) per user and solicitation until Save; define what happens on session timeout, browser close and sign-out (unsaved changes lost, with warning).
- Concurrency: decide between a solicitation-level edit lock or field-level conflict detection when two users edit the same solicitation (BiddingRequirements already shows a conflict state).
- Save must be atomic across pages or report per-page failures clearly; partial saves need an explicit rule.
- Audit: each Save records user, time and the changed fields per page (SOC 2 CC8, NIST SP 800-53 AU-2/AU-3/AU-12, TX-RAMP).

**Documents Tool Bar rework (11/30/2026, Kenyon).**
- "Add Document" (Edit Mode only) is one dropdown button with three options: Create New, Pick from Library, Upload a file. It replaces the Add from Library split button and its Create Document / Upload Files items.
- "Settings" (was "Document Settings") is a Tool Bar button that always opens the Settings modal (Require terms and conditions, Download cost); the settings no longer appear inline on the bar at any width. The modal title is "Settings".
- Narrowing order: Filter by and Columns collapse first (all screens), then Settings moves into the Save / Edit dropdown, then Add Document (its three options under an "Add Document" label). Right-side group buttons are always the last to collapse.

**Documents Secondary Tool Bar (11/30/2026, Kenyon).** Document settings (Require terms and conditions, Download cost) are always visible in the Secondary Tool Bar above the table, in both modes, and are edited there in Edit Mode. The row is the same height as the table header row in both modes (the cost input is compacted to fit). The Settings Tool Bar button and the Settings modal are removed. Values are staged with the page and saved with the module Save; Download cost is formatted to 2 decimals when the field loses focus. If more document settings are added (beyond 3–4), move them to a "Document Settings" card rather than back to a modal.

**Secondary Tool Bar controls (11/30/2026, Kenyon).** The Secondary Tool Bar uses the same controls in both modes (Toggle, money Input); in Read Only they are disabled, in Edit Mode enabled.

**Prospective Bidders Secondary Tool Bar (11/30/2026, Kenyon).** "Show list on public site" moves from the Tool Bar to the Secondary Tool Bar above the bidders table (same pattern as Documents): a Yes/No Toggle, disabled in Read Only, enabled in Edit Mode, saved with Save. The Tool Bar setting, the "Bidder Settings" overflow button and the Bidder Settings modal are removed. Module rule: page-level settings of a table page always sit in the Secondary Tool Bar above the table. Note: this setting publishes the list of prospective bidders (vendor names) on the public site, so it stays visible at all times; confirm with legal/privacy which vendor fields the public list exposes.

**Addenda & Emails Secondary Tool Bar (11/30/2026, Kenyon).** A Segmented Control under the Tool Bar switches between "Addenda & Emails" and "Acknowledgments". The Acknowledgments option shows how many bidders are missing acknowledgments ("Acknowledgments (2 missing)"; no count when none are missing). It replaces the Acknowledgments Tool Bar button, the Acknowledgments sub-page Back button ("Back to Addenda & Emails"). Each view keeps its own Tool Bar: list view (search, Filter by, Send Reminder; Post Addendum in Edit Mode), Acknowledgments view (vendor search, Filter by, Export Acknowledgments, Send Reminder). The page reopens on the last view used (remembered with the filters, per user and screen). The addendum detail's "Acknowledgments" button still switches to the Acknowledgments view.

**Secondary Tool Bar (11/30/2026, Kenyon: name).** The bar under the Tool Bar is called the **Secondary Tool Bar** (previously "settings row" / "view row"). Left: view switch; right: page settings; content-scoped controls only, no actions. Used on Documents, Prospective Bidders and Addenda & Emails. Gravity gap: no Secondary Tool Bar component; the Segmented Control also needs a way to fit longer labels (track max-width 320px, segments fixed at 156px).

## Awards: Secondary Tool Bar (11/30/2026, Kenyon)

**Problems solved.** (1) Tool Bar buttons appeared and disappeared as the user worked in the table; (2) Solicitation-level and Award-level actions were mixed together; (3) Details moved around.

**Layout.**
- Tool Bar: navigation, stage, Filter by, Columns, Details, Edit / Cancel + Save. (Details still shifts slightly when Cancel appears in Edit Mode; accepted.)
- Secondary Tool Bar, Edit Mode only: slides down from under the Tool Bar when Edit Mode starts and back up on Save or Cancel (300ms ease-in-out; instant with reduced motion). Read Only has no Secondary Tool Bar.
  - Left, "Solicitation": Cancel Solicitation, Reject (when the stage allows them).
  - Right, "Award" (under Save): Clear Selections, Award Selected (n), Award. Clear Selections and Award Selected are Split only (hidden for Lump Sum). Award Selected shows the number of selected line items and is disabled until at least one is selected; Clear Selections clears every award selection and line item selection and is disabled when there is nothing to clear; Award stays disabled until the award is complete.
  - Narrow widths: the Solicitation group collapses first into a "Solicitation" menu, then Clear Selections and Award Selected into a "Selection" menu; Award is always the last control.
- Split, Edit Mode: each vendor column header has a checkbox that awards every line item to that vendor, or removes the vendor from all line items; it shows a partial state when only some line items are awarded to the vendor.

**Rules.** Module rule amended: when a page's actions apply to different targets, they go in the Secondary Tool Bar, grouped and labelled by target; buttons keep fixed slots (disabled with a reason, not added or removed during table interaction). An all-Edit-Mode Secondary Tool Bar animates in and out with the mode.

**Gaps.** Gravity has no motion / duration tokens (300ms ease-in-out reused from the Side Nav); no Secondary Tool Bar component; Checkbox indeterminate (partial) state to confirm in the Gravity React Checkbox.

**Audit.** Clear Selections and the vendor header checkbox change many award selections at once; they are staged and saved with Save like every other award change, and recorded in Activity with the user and time.

## Submissions: Secondary Tool Bar and Tabulation (12/01/2026, Kenyon)

**Tool Bar (both modes):** Tabulation · Request Documents · Send Email · Public Results, left of Edit / Cancel + Save. Request Documents and Send Email are now available in Edit Mode too (as in the legacy app); they are immediate and do not touch staged changes. This is a documented exception to the "immediate actions are Read Only" rule.

**Secondary Tool Bar (Edit Mode only):** slides down from under the Tool Bar on Edit and back up on Save / Cancel (300ms ease-in-out; instant with reduced motion). Group "Submissions", right-aligned under Save: Tabulation, Release Cost Files, Add Submission. Fixed slots: Release Cost Files is disabled when there is nothing to release (tooltip "All cost files released"). Update Selected removed 12/01/2026. Narrow widths: Release Cost Files and Add Submission collapse into a "Submissions" menu.

**Public Results:** stays a Tool Bar button opening the Public Results panel (Show on public site, Public notes, Line item detail, Show status, Vendor detail, Show ranking); too many settings for the Secondary Tool Bar.

**Tabulation:** the Gravitized Tabulation screen (Line Items 2.0) taken as is, as a full-width view of Submissions: Title Bar subtitle "Tabulation" and Export; its own bar with Back to Submissions, Sort by Price (Lowest to Highest, Highest to Lowest, Submission order), Highlight Mode (None, Lowest unit cost, Highest unit cost), Vendors (show / hide), Columns (UOM, Quantity, Unit Cost, Extended Total), Discard and Save. Table: line item selection, Description, UOM, Quantity, and per vendor Unit Cost and Extended Total; Grand Total; sections with Subtotal. Withdrawn submissions are not shown. Prototype prices are sample data scaled to each vendor's submission amount.
- OPEN: what Tabulation Save stores (line selections are kept in the prototype); whether Tabulation Export needs its own audit entry (pricing data, sensitive output: log user and time, SOC 2 / NIST AU-2).
- OPEN: Highlight Mode options from the Line Items 2.0 spec (prototype uses None / Lowest / Highest unit cost).

**Responsive reduction: icon-only before overflow (12/01/2026, Kenyon; all pages, all tool bars).** As a tool bar narrows, right-group buttons first reduce to icon only (one at a time, lowest priority first) and only then move into the Save / Edit dropdown (or the group menu on a Secondary Tool Bar). Icon-only buttons keep their full name as aria-label and tooltip. Destructive actions, buttons without an icon, a group's primary action and Edit / Cancel / Save never reduce to icon only. Gravity gap / deviation: the Gravity guideline prefers overflow before icon-only; this module reverses the order by decision.

## Title Bar subtitle breadcrumb (12/01/2026, Kenyon; cross-module standard)

**Problem.** With the Side Nav collapsed, users lose track of which page they are on.

**Standard.** The Title Bar subtitle shows the location as a breadcrumb: `Record ID • Page`, plus `• Sub-page` on full-screen sub-pages; child-record pages show `Record ID • Page • Child ID`. The Page segment is a link back to the page only when a sub-page or child record is shown; the Record ID is never a link; the last location is plain text (aria-current="page"). Views switched in the Secondary Tool Bar (e.g. Addenda & Emails / Acknowledgments) add no segment. The browser tab title mirrors the breadcrumb.

**Applied in this module.** Every Side Nav page (`RFQ-00-000 • <page>`); Overview › Activity; Reports › each full-screen report; Submissions › Tabulation, New Submission, Vendor Submission Details (`RFQ-00-000 • Submissions • Bid 10001`).

**Accessibility.** `nav` named "Breadcrumb" with an ordered list; separators are decorative (not read); link targets at least 24px (WCAG 2.2 AA 2.5.8); a breadcrumb link behaves like Back (unsaved panel input triggers the Dirty Navigation Modal).

**Gravity gaps.** No Breadcrumb in the Gravity React bundle (prototype uses a native stand-in styled with tokens); the Breadcrumb in the Title Bar subtitle slot is a new placement for the design system team to confirm.

## Submissions: Add Submission panel (12/01/2026, Kenyon)

Edit Mode. Add Submission opens a modal Panel with three steps (Gravity Panel, sequential screens):
1. **Vendor**: search by name and select a vendor (vendors that already submitted are shown disabled, "Already submitted"), or **Add a New Vendor**: Company name*, Doing business as, FEI/SSN* (masked; sensitive PII: never shown in tables, encrypted at rest, restricted access), Vendor type, Address*, Address 2, City*, State, Zip*. Same fields and rules as Add Bidder on Prospective Bidders.
2. **Respondee**: Respondee name*, Title, Email*, Phone, Ext.
3. **Submission**: Submission date and time*, Bid amount*, Submission format* (Paper, Electronic; default Paper), Delivery method / time, Responsive (No decision, Yes, No, Withdrawn), Comment (from the vendor), Buyer comment (internal), Attachments (upload, multiple).

Footer: Back (steps 2–3; "Back to Search" while adding a new vendor) on the left; Cancel and Next (Add Submission on step 3) on the right. Required fields are checked on Next with an error summary. Add Submission adds the submission to the list as a staged change, saved with the page Save; closing the panel with input triggers the Dirty Navigation Modal. The former New Submission page is replaced.

OPEN: line item prices for manual submissions (legacy "Line Items" tab; left out for now); whether a new vendor created here also becomes a Prospective Bidder; whether Buyer comment is visible to vendors; attachment types and size limit; manual entries must be audit logged (who entered the submission, when, and on whose behalf).
Gravity gap: no Stepper component (numbered step list stand-in).

## Input formatting and validation (12/01/2026, Kenyon; module standard)

All input fields use appropriate validation, constraints, input masking and formatting (rules in CLAUDE.md "Input formatting and validation"). First applied to Submissions › Add Submission: company / address / city / ZIP / FEI-SSN (new vendor), respondee name / email / phone / ext, submission date (DatePicker) and time (local, stored UTC), bid amount (currency), delivery, comments (1,000 characters with a count). Errors use Gravity Field status + help text with specific messages; a summary and focus move on Next.

**Still to bring in line (OPEN):** Prospective Bidders (Add Bidder / bidder detail form, Send Email), Distribution & Admin (internal notification emails), Documents (Download cost), Awards (award time), Bidding Requirements (dates, times, amounts), Addenda & Emails (Post Addendum), Overview (Activity comment), Submissions (Vendor Submission Details, Public Results notes).

**Security / compliance.** Client-side masks and checks are for usability only; the server must re-validate every field (type, length, format) and reject invalid input (NIST SP 800-53 SI-10). FEI/SSN is PII: masked on entry, never displayed, encrypted at rest, access-restricted and logged.

**Examples in placeholders (12/01/2026, Kenyon).** Format examples appear as placeholder text in the input (name@example.com, (555) 555-5555, 12345, 12-3456789, 0.00, 9:30 AM), not as help text below it. Help text is reserved for guidance; error messages name the problem without examples.

**Date and time pickers (12/01/2026, Kenyon).** Date fields open the Gravity DatePicker calendar when focused or clicked; time fields open a list of times in 15-minute steps (typing a specific time still works). Gravity gap: the React bundle has no Time Picker (Figma has one); the prototype uses a listbox stand-in styled like Dropdown content.

**Date, time and amount entry (12/01/2026, Kenyon).** Date and time are typed from the keyboard with masks (date digits fill MM/DD/YYYY; time digits fill h:mm, A or P adds AM / PM); the calendar and the time list open only from their icon buttons. Bid amount shows thousands separators live as the user types. The Submission format label has more space above the radio buttons. Gravity gap: the Gravity DatePicker calendar does not open inside panels in the canvas (its menu always portals to the page body); the prototype uses an in-panel calendar stand-in. Production should use the Gravity DatePicker once it supports rendering inside a Panel.

**Breadcrumb order (12/01/2026, Kenyon).** Always parent record ID first, then the page, then any deeper level: Vendor Submission Details reads `RFQ-00-000 • [Submissions] • Bid 10001` (Submissions links back; Bid 10001 is current).

## Submissions: Send Email (12/01/2026, Kenyon)

Send Email (Tool Bar, both modes) opens a panel: **Recipients** (the user selects which submitting vendors to email; "Select all"; no vendors preselected; at least one required), **Subject** (required), **Message** (required, up to 5,000 characters), **Attachments** (optional, multiple). No preset email types. Sending is immediate (not part of Edit Mode); the email goes to each vendor's respondee email.

OPEN: whether withdrawn submissions can be emailed; whether the email also appears on the Vendor Portal (Prospective Bidders' Custom Email does); how it is logged in Addenda & Emails (proposed type "Submission Email") and Activity (sender, time, recipients, attachments); attachment types and size limit.

**Tabulation access (12/01/2026, Kenyon).** Tabulation is available in Edit Mode only, from the Secondary Tool Bar (first button in the Submissions group); it is no longer on the Tool Bar in Read Only.

## Submissions: Request Documents (12/01/2026, Kenyon)

A reminder ("poke") to vendors who submitted, asking for business documents they have not provided. Request Documents (Tool Bar, both modes) opens a panel with two screens:
1. **Choose documents.** Select vendors (same picker as Send Email; none preselected). For each selected vendor, its document categories load (about 5 seconds; skeleton rows) and show status: categories not fully provided are requestable and pre-checked; complete categories show "On file", the date and **View**. "Select all missing" per vendor. Next is enabled when every selected vendor has loaded and at least one document is checked.
2. **Review email.** To (each vendor receives its own email listing its documents), Subject "Business Documents Requested by [Agency Name]", optional Additional message (added to the end; shown live), and a preview per vendor ("Preview for"). Send Request sends immediately.

Replaces the legacy separate Email Preview modal (preview is the second screen of the panel; the legacy "Save" becomes "Send Request").
OPEN: the agency's document category list and required counts (sample: W-9, Agency Forms, Insurance Certificate, Other; 2 each); whether View opens the Gravity DocumentViewer or a new tab; logging (proposed: Addenda & Emails type "Business Document Request" + Activity with sender, time, vendors, documents). W-9 files contain TINs (PII): View must be permission-gated and access-logged.

**Request Documents steps (12/01/2026, Kenyon).** Three steps: 1 Vendors, 2 Documents, 3 Review email (step list at the top of the panel; Back on steps 2 and 3).


## Panel surfaces (12/01/2026)
- Elevation follows the Figma Panel component: page Surface/L0; panel body Surface/L2; panel header and footer Surface/L3; cards and sections in the panel body Surface/L3 (e.g. Request Documents vendor groups, Send Email recipient list).
- Applied to all panels in the module. Technical: set via design tokens `--Surface-L2` / `--Surface-L3`; no hard-coded colors. Contrast of text and borders on Surface/L2 must still meet WCAG 2.2 AA (1.4.3, 1.4.11) - verify in both themes.


## Submissions: Public Results (12/02/2026)
**Business rules**
- Submissions page exists only after the solicitation is published (hidden from the Side Nav in Planning).
- Read Only: every Public Results setting is disabled (panel footer Close); emails, reports and exports stay available. Settings become editable only in Edit Mode, which needs edit access.
- "Show on public site" (Yes/No) starts from the agency default set in HQ. It replaces "Make submissions public" and, on Line Items 2.0 solicitations, "Pricing Results [Released / Release]". The Tool Bar button and panel apply to Line Items 2.0 solicitations too.
- Off to on: allowed in Edit Mode at any stage after publishing, before or after close. If on before close, results are posted automatically (with the chosen detail) when bidding closes. Confirmation modal on Save ("Show Submissions on Public Site?").
- On to off: allowed in Edit Mode at any stage; no one-time lock. When results are already public, an Attention alert says they are removed from the public site when the user saves.
- Turning it on enables Show ranking, Show status, Vendor detail, Line item detail and Public notes, shown in that order (disabled, not hidden, while off). Public notes is last and auto-grows with its content (min 3 rows).
- Canceled and Rejected hide bid results and awards from the public regardless of this setting (Info alert in the panel; settings stay editable).
- OPEN (deferred): save-time validation that can block turning it on (reported: closed bid whose line items have only a quantity). Rule and message to be defined.
- Each display setting has an agency default (HQ). In the Line item detail, Show status and Vendor detail dropdowns, the agency default option shows "Default" in small secondary text (Kenyon 12/02/2026). Technical: Gravity Select option description (`optionDescriptionKey`), no custom styling.
- OPEN: real defaults for Line item detail, Show status, Vendor detail and Show ranking (prototype: All line items and totals, Yes no comment, Complete vendor info, Yes).
- Public notes: maximum 2,000 characters (Kenyon 12/02/2026); live "n / 2,000" count; enforce server-side. Technical: Textarea auto-grows (CSS `field-sizing: content`, fallback rows from content length); Gravity Textarea has no auto-resize prop (gap).

**Compliance**
- Audit log every change (user, time, old/new value, stage) - NIST AU-2/AU-3, SOC 2 CC7.2. Publishing bid pricing and vendor data is a public disclosure: legal review recommended for the defaults and for auto-posting at close. Enforce the rules and validation server-side (NIST SI-10) and check edit permission server-side (AC-3).

**Technical**
- Visibility and Show ranking: SettingToggle (Gravity Label + Toggle, Yes/No). Line item detail: Gravity Select (`usePortal` false inside the panel stand-in). Show status, Vendor detail: Gravity Select (`usePortal` false), not Radio Group (Kenyon 12/02/2026 override of the 3-or-fewer rule). Section: composed card, Surface/L3, 1px Border/Subtle.
- Shell Tool Bar `canEdit` (false hides Edit). Shell Side Nav `stage` ("planning" hides Submissions).
- Prototype tweaks: stage (adds Canceled, Rejected), agencyDefaultPublic, resultsPublic, noEditAccess.


## Date and time pickers: error state and unavailable dates (12/02/2026)
- Add Submission step 3 (and any field with a trailing picker button): in the error state the Gravity status icon stays at the far right and the calendar / clock button moves left of it (input right padding grows to fit both).
- Calendar pop-up: dates that cannot be chosen (future submission dates) are clearly disabled: Text/Disabled color, strikethrough, no hover, not-allowed cursor, `disabled` + `aria-disabled`, accessible name ends "unavailable (future)". WCAG 1.4.1: meaning is not carried by color alone (strikethrough + name).
- Technical: Gravity DatePicker has no disabled-date styling we can use inside the panel stand-in (gap); Gravity Input has one suffix slot, so the picker button is positioned beside it in CSS.


## Overview: Description tab bar responsive behavior (12/02/2026)
- Equal-width tabs when all five labels fit (Widescreen; Desktop at 1280px+ with the Side Nav shown). Below that, tabs keep natural width and scroll horizontally; Gravity chevron buttons appear at the edge(s) that have more tabs. Labels are never truncated. Phone: smaller tab size (Gravity `sm`).
- Technical: Gravity `Tabs` `showChevronIcons` (built-in scroll container); the fit check estimates label widths against the available card width (production should measure the tab list instead). Keyboard: arrow keys move between tabs (Radix); the selected tab should scroll into view (verify in the Gravity component).


## Awards: Award type always visible (12/02/2026)
- Award type is shown in the Tool Bar left group, after the Stage chip: "Award type: Split" (Read Only: text; Edit Mode: dropdown with Split and Lump Sum). Tablet/Phone show the value only. It no longer appears in the Details panel.
- Changing the type in Edit Mode clears the current award choices (Split: awarded line items; Lump Sum: winning vendors). If there are any, a confirmation modal names what is cleared: "Change Award Type?" with Keep [current type] / Change Award Type. With no choices it changes at once. The change is saved with Save and can be discarded with Cancel.
- Compliance: record the award type change in Activity with user, time, old and new value (NIST AU-2/AU-3, SOC 2 CC7.2).
- Technical: Shell Tool Bar `leftSetting` { key, label, value, options, onChange, disabled }; Gravity Dropdown + Dropdown.RadioGroup / RadioItem. Prototype tweak: confirm = "type".


## Awards Details: Public Results toggles (12/02/2026)
- "Show awards on public site" and "Show award amounts" are Yes/No settings (SettingToggle: label left, Toggle right), replacing checkboxes; disabled in Read Only. Label changed from "Vendor Portal" to "public site" (wording rule).


## Target card highlight for cross-page edit links (12/02/2026)
- Distribution & Admin "Edit in Overview →" (Categories) opens Overview and highlights the Categories card. "Edit in Bidding Requirements →" (Preferences and Restrictions) opens Bidding Requirements and highlights the Eligibility (preferences) and Restrictions cards. Edit Mode carries over (module-wide).
- (12/04/2026) The Overview → Distribution & Admin "Solicitation administrator" link was removed: the Administration card moved to Overview.
- Overview card layout (≥1680px content width, or the "Show as separate cards" layout): Related Records matches the height of the other cards in its row; its list scrolls inside the card (12/03/2026, Kenyon).
- On arrival the first target card scrolls to the center, the card (a named region) receives keyboard focus without a visible focus ring (v2, 12/02/2026: focusing the title showed an awkward ring), and screen readers hear "[Card name], edit here". Tab continues inside the card. The highlight: 2px Border/Brand outline outside the card plus a soft brand glow, 3 pulses of 800ms and a 1s hold; then the glow fades and the outline stays until keyboard focus moves into the card (Tab to a control inside it) or the user clicks in the card (Kenyon 12/02/2026).
- Accessibility: about 1.25 pulses per second (under the WCAG 2.3.1 three-flashes limit); ends on its own in under 5s (2.2.2); reduced motion shows outline + glow for 2s without pulsing, then the outline stays; meaning also carried by focus and the announcement (1.4.1).
- Technical: target via URL hash `#hl=<id>[,<id>]` with sessionStorage `pb-sol-hl` { page, target, at } fallback (read once, expires after 20s). Cards opt in with `data-hl` and `data-hl-name` on the card wrapper; the highlight is drawn on the wrapper from component state (v2: DOM-set attributes on the card were dropped on re-render, so nothing showed). Prototype tweak "highlight" on Overview and Bidding Requirements replays it.
- Gravity gap: no "target highlight" pattern and no glow/elevation-highlight token; propose both to the design system.


## Distribution & Admin: Vendor Notifications and PlanetBids networks (12/02/2026)
Legacy parity rebuild. Replaces the Notification Settings, Previously Notified Vendors and Categories cards and the Find Vendors panel.

**Vendor Notifications card (full width)**
- By invitation only (Yes/No): Edit Mode only; locked once the solicitation is Closed. When on: hides the PlanetBids Vendor Network card; adds a "Search results (n) / Invited (n)" view switch and an Invited checkbox column (header checkbox invites every vendor in the current list); the Users button opens the vendor's users so the user chooses who receives the invitation email (default: all users).
- Criteria summary: Categories (from Overview, or customized with the count), Vendor type, Local only (based on the agency's configured zip codes), Location (Country, State/Province, City, Zip), Inactive vendor records (shown/hidden).
- Vendors table: #, Name (Inactive tag), Status (Notified), Email(s) (first email + "and n more"), Invited (By invitation only), Users. Search by name or email. Table scrolls with a fixed header.
- Actions (both modes): Export (vendor data, sensitive; audit-log exports) and Send Email (existing flow).

**PlanetBids Vendor Network card**
- "Send notifications to the PlanetBids Vendor Network" toggle and "Notifications remaining" are always visible. At 0 remaining the toggle is blocked (Kenyon 12/02/2026).
- When on: criteria summary (Categories, Vendor type, Local only, Agencies, Location), Edit Criteria, Check Reach (estimated number of matching network vendors, notified when the solicitation is published).
- Extended Vendor Network (nested; only available while the Vendor Network is on; turning the Vendor Network off turns it off): toggle + "Extended notifications remaining" (blocked at 0). When on: keywords (removable chips; Add field, Enter adds, duplicates rejected, max 60 characters), Check Reach, "How we match vendors" (modal; content pending from Product).
- Hidden while By invitation only is on.

**Notification Criteria panel (replaces Find Vendors)**
- Opened by Edit Criteria on either card (Edit Mode). Fields: Categories to notify (chooser; starts from the Overview categories, "From Overview (n)"; any change = "Customized (n)" with "Reset to Overview categories"), Vendor type, Agencies (Vendor Network only), Local vendors only, Show inactive vendor records (Vendor Notifications only), Country, State/Province, City, Zip.
- Footer: Clear Search (left), live match count, Cancel and Apply (right). Apply is held until the page Save. Closing with changes opens the Dirty Navigation Modal.
- Network criteria start from the Overview categories and criteria (Kenyon 12/02/2026). Criteria not customized follow later Overview category changes.

**Out of scope / open**
- Notification sending rules: unchanged from the current product (Kenyon 12/02/2026).
- Does By invitation only also stop network notifications that were already configured? (The card is hidden; confirm the back-end rule.)
- "How we match vendors" copy, agency zip codes and agency state come from the agency's configuration (placeholders in the prototype).
- Reach numbers in the prototype are sample estimates.

**Compliance**
- Vendor emails and user lists are personal data: permission-check the table, Users modal and Export; audit-log exports and every notification send (who, when, criteria, recipient counts) - NIST AU-2/AU-3, SOC 2 CC7.2.
- Extended Vendor Network emails vendors not registered with the agency: legal review recommended (CAN-SPAM, state privacy laws).
- Remaining notification counts are tied to the agency's plan: confirm the behavior at 0 with billing.

**Technical**
- Gravity: SettingToggle (Label + Toggle), SegmentedControl (width override, Gravity caps 156px per segment), Table, Checkbox, ButtonIcon, CardSelector choosers, Select (usePortal false in the panel), Input, Modal. Keyword chips are composed (Chip has no remove action in the bundle: gap).
- Prototype tweaks: stage (adds Closed), panel (vn / net), byInvitation, networkQuota (15 / 0), extendedOn.


## Distribution & Admin: Vendor Notifications rework (12/03/2026)
Supersedes the 12/02/2026 Vendor Notifications card (criteria summary + panel), which the review rejected.
- Page sections with headings: Administration; Vendor Notifications; PlanetBids Vendor Network. The Vendor Network section is hidden while By invitation only is on (the network is not supported in that mode).
- Vendor Notifications criteria are set directly on the cards in Edit Mode (no panel):
  - Notification Options: Show inactive vendor records, By invitation only (locked when Closed; "Select users to email for each vendor"), Local only (based on the agency's zip codes), Country, State/Province, City, Zip/Postal code.
  - Categories to Notify: Categories card pattern (Read Only: sort by Number / Description + list; Edit Mode: search, sort/show tools, checkbox chooser). Defaults to the Overview categories; any change makes it customized; "Reset to Overview" returns to the Overview set.
  - Vendor Types: same pattern; none selected = every vendor type.
- Vendors (table card, full width): search by name or email (both modes). By invitation only adds the Search results (n) / Invited (n) view, an Invited checkbox column (header checkbox selects all in the current list; indeterminate when some), Status "Invited", and Select Users (Edit Mode; disabled until at least one vendor is invited). Footer: Export (sensitive) and Send Email.
- Select Users panel: one expander per invited vendor (expanded by default) with name, vendor #, "n/m" users, a select-all checkbox for that vendor and a chevron; each user row shows name, email and a checkbox. Default: all users selected. Footer: selection count, Cancel, Confirm (kept with the page Save). Closing with changes opens the Dirty Navigation Modal.
- Removed: the per-row Users column and Users modal (replaced by the Select Users panel).
- Technical: Gravity Checkbox `indeterminate`; panel stand-in (Surface/L2 body, L3 header/footer); prototype tweak panel = users opens Select Users with 4 invited vendors.

- Vendors card layout (Kenyon 12/03/2026): fills the full content width, max 1600px. The card header holds the title plus a compact search (40px high; placeholder + accessible name instead of a floating label), Export and Send Email; they wrap under the title on narrow screens. The Search results / Invited switch and Select Users stay above the table (By invitation only). Gap: Gravity Input/SearchInput has no compact size; the prototype overrides the height.


## Related Records moved to Overview (12/03/2026)
- The Related Records card (Requests, Solicitations, Contracts, Documents) moved from Distribution & Admin to Overview, after the Activity card. Behavior unchanged; shown from the Bidding stage on.
- Distribution & Admin: the Administration cards (Administration, Preferences and Restrictions) sit first without a section heading; Vendor Notifications and PlanetBids Vendor Network keep their section headings.

- Categories to Notify (Kenyon 12/03/2026): a separate list, only seeded from the Overview categories; the user can change it freely and later Overview changes do not alter a changed list. "Restore from Overview" in the card header (Edit Mode) replaces it with the Overview list; it shows only when the list differs from the Overview set (going back to the same set by hand hides it). No subtitle text under the card title (removed, Kenyon 12/03/2026).
- Categories to Notify and Vendor Types rows are compact (8px top/bottom in the chooser, 4px between rows) to show more items at once.

- Scale (Kenyon 12/03/2026): in the live system the Category and Vendor Type collections each hold thousands of items. Technical requirements for both choosers (Categories to Notify, Vendor Types; also the Overview Categories card and the Vendor Network criteria): server-side search (debounced, minimum characters before querying), paged or virtualized result lists (never render the full collection), "Selected Only" served from the saved selection, sort applied server-side, no "select all results" control, and the read-only list paged or virtualized when the selection is large. The prototype uses small samples (30 categories, 6 vendor types).
- Vendor Types sort and show (Kenyon 12/03/2026): same progressive disclosure as Categories to Notify (search + sliders toggle revealing Sort and Show). Vendor types sort by Name only in the prototype (no codes in the sample).

- Vendors card header in By invitation only (Kenyon 12/03/2026): the Search results (n) / Invited (n) switch and Select Users move into the card header (title, search, switch, Select Users, Export, Send Email on one line). Responsive without wrapping: Export then Select Users go icon only; then they move into a Send Email split button menu; the switch labels shorten to "Results (n)"; the search shrinks, then becomes a search icon; at the narrowest widths the switch moves into the split menu as a "View" radio group. Technical: the prototype estimates widths from the page width; production should measure the header.


## PlanetBids Vendor Network: card structure and rules (12/03/2026)
Structure (Kenyon 12/03/2026): no section heading. Cards: PlanetBids Vendor Network (criteria), Categories to Notify, Vendor Types, Agencies, PlanetBids Extended Vendor Network. Criteria are set on the cards in Edit Mode (the Notification Criteria panel is retired). The chooser cards and the Extended card show only while "Send notifications to the PlanetBids Vendor Network" is on.

Business rules (sources: PlanetBids Knowledge Base "PlanetBids Vendor Network (formerly Bid Broadcast)", https://training.planetbids.com/bid-broadcast; Confluence PBSys2 "Bid Broadcast" spec, 2020):
- Reaches vendors registered with other agencies; matching vendors get a separate email and can register with the agency to become prospective bidders.
- Available when the solicitation is in the Planning or Bidding stage (Draft must move to Planning/Bidding first). Not available for invitation-only solicitations.
- At least one category is required (global code list; selecting codes from several code systems such as NAICS, NIGP, UNSPSC widens reach). Other criteria narrow the results.
- Search returns only the number of matching vendors; vendor names are never shown.
- The agency maximum is an HQ agency setting (typically 250), shown as "Notifications remaining". If the search finds more vendors than remain, PlanetBids randomly selects up to that number. If fewer, all are notified. The agency can use it again later until the maximum is reached. The maximum does not limit the agency's own registered vendors (all matching agency vendors are notified).
- Notifications are sent when the solicitation is published (KB: "when the bid is saved"; PBSys2: on Publish). OPEN: confirm the exact trigger.
- The Summary page lists how many agency vendors and how many network vendors were notified; the notified network vendors can be listed from the timestamp (Edit Mode).
- Prototype: remaining 0 blocks the toggle (Kenyon 12/02/2026); an Info Alert explains random selection when matches exceed the remaining count; Clear resets the criteria and restores the Overview categories.
- Extended Vendor Network: keyword search against all vendors active in the agency's state; separate remaining count (sample 300); "How we match vendors" copy taken from the current product UI. OPEN: no public documentation found for the Extended Vendor Network limits; confirm with Product.

Compliance: network outreach emails vendors not registered with the agency (vendors can ask PlanetBids to opt out); keep opt-out honored, audit-log searches and sends (who, when, criteria, counts), and get legal review for unsolicited outreach (CAN-SPAM, state privacy laws).


## Overview default layout (Kenyon 12/07/2026)
- Overview defaults to the original **cards** layout (half-width cards in one wrapping row, in card order), not the two-column layout. The columns layout stays available through the "layout" tweak for comparison.

## Distribution reorganization (Kenyon 12/04/2026)
Goal: Distribution is where users deliberately shape reach (who is notified and who may bid). Greater reach is not always the goal.
- **Overview:** the Categories card is removed. The Special Notices conflict alert now refers to Eligibility or Restrictions settings on Distribution.
- **Bidding Requirements:** the Eligibility and Restrictions cards moved to Distribution. The column structure stays as is for now (the side column holds Internal Only); its layout is revisited later.
- **Distribution:** the read-only Preferences and Restrictions card is removed (the settings now live here).
- **Layout (12/07/2026: normal cards layout):** top section, no heading: Notification Options, Categories, Vendor Types, Eligibility, Restrictions wrap together at the uniform card width (two per row from 824px, one per row below). (Earlier 12/04/2026: a 2/3 | 1/3 column layout.) Then **Vendors to Notify (n)**, full width, with the reach count in its title. Then the **PlanetBids Network** section (heading): PlanetBids Vendor Network, Categories to Notify, Vendor Types, Agencies, PlanetBids Extended Vendor Network.
- **Categories:** the Categories card is the solicitation's **master category list** (classification and notification; no separate Categories to Notify and no Restore from Overview). The PlanetBids Network Categories to Notify list stays separate, seeded from Categories ("Restore from Categories").
- **Eligibility and Restrictions:** same fields and behavior as on Bidding Requirements (Prefer Local, Preferences, Inclusive, License requirements; Restriction None / Downloads & eBids / eBids Only, Restrict to Local, Classifications, Groups). After publishing, changes follow the same addendum flow as before.
- **Chooser Done button (12/07/2026):** the Done button that closes the Preferences, Classifications and Groups choosers is a **primary** button (it commits the selection).
- **Restriction limits notification:** Restriction classifications use the same catalog as Vendor Types. When the Restriction is not None and classifications are selected, only vendors of those types are notified; the Vendor Types card shows "Limited by Restrictions: only [types] vendors are notified. Vendor Types can narrow this further."
- **Card alerts (12/07/2026):** alert conditions no longer take card space. The card header shows a right-aligned icon button (warning or info); selecting it opens a popover with the heading and message: Vendor Types "Limited by Restrictions", Eligibility "Eligibility conflict", PlanetBids Vendor Network "More matches than notifications remaining".
- **By invitation only (12/07/2026):** the **PlanetBids Network** section header still shows, with the notice "The PlanetBids Network can't be used when the solicitation is by invitation only."; its cards are hidden.
- **Send Email split button (12/07/2026):** the menu segment uses the same colors as the Send Email segment (Gravity secondary Button: Background/Brand Subtlest, hover Brand Subtle Hover, pressed Brand Subtle Pressed), so it no longer looks disabled.
- **Vendors to Notify height (12/07/2026):** the card has a **fixed height of 520px** (the previous full height). The table area fills what the header leaves and scrolls; empty views (for example Invited = 0, or no matches) keep the same size, and a wrapped header shortens the table area instead of growing the card.
- **Vendors to Notify table:** new **Business Classifications** column: the first two codes and "+n", full list in the tooltip and accessible name, "None" when empty. OPEN: a Business Classification filter.
- Compliance: Distribution now edits who may bid. Permissions should match who edits eligibility today; changes are recorded in Activity as before.

## Page renamed: Distribution (Kenyon 12/04/2026)
- The Side Nav item and the Title Bar section name change from "Distribution & Admin" to **Distribution** (Administration moved to Overview). Page layout rework follows separately.

## Overview: Administration card and Internal Notifications (Kenyon 12/04/2026)
Decision: the Administration card moves from Distribution & Admin to Overview; the Identification "Administration" group moves into it. The Distribution page layout is reworked separately afterwards (read-only references to Administration and Preferences and Restrictions there are undecided).
- **Identification:** Title, Invitation #, Solicitation type, Department, Link to solicitation, Owner's agent. Department and Link to solicitation are each on their own full-width row (12/04/2026).
- **Administration card:** Solicitation administrator (Select, required; editable in Edit Mode), Submissions to, **Internal Notifications (n)** (label renamed from "Internal Notification Emails").
- **Internal Notifications list (up to 5):** compact add row (Edit Mode), Enter or Add commits a valid, new address; read-only rows with a trash button in Edit Mode; shows 5 rows without scrolling (data: 89.5% of solicitations have 5 or fewer, 24 months).
- **6 or more:** in Edit Mode, adding the 6th address shows a tertiary **Move to Own Card** button in the Internal Notifications header (announced). Until it is used the list scrolls after 5 rows. Moving puts the list in its own **Internal Notifications (n)** card (add field in Edit Mode only, then the list; scrolls after 10 rows), highlights that card and moves focus to its add field. The Administration card then shows a summary row "Internal Notifications (n)" with **Manage list ↓** (highlights the card).
- **On load:** a solicitation with 6 or more addresses opens with the separate card (both modes). If removals bring it to 5 or fewer, the list returns to the Administration card on the next load, never mid-edit.
- **Placement:** Administration is the second card (Kenyon 12/04/2026): primary column right after Identification; cards layout order: Identification, Administration, Internal Notifications, Contact, Categories, Special Notices, Activity, Related Records.
- Tweak "manyNotifications" shows the 12-address state.
- Compliance: addresses are staff/third-party PII; 2.3% of lists include personal email domains (24 months). A soft "not on your agency's domain" warning is a candidate (not built).

## Administration: Internal Notification Emails (12/03/2026)
- One compact input with Add (Edit Mode) beside the "Internal Notification Emails (n)" label. Enter or Add commits the address; it appears in the list below as read-only text with a trash button (Edit Mode). The input clears after a successful add.
- Validation: trimmed; basic email format ("Enter a valid email address, for example name@agency.gov."); duplicates rejected case-insensitively ("[email] is already in the list."); max 254 characters. Errors show under the row and set the input to the error state. Server re-validates (NIST SI-10).
- The list shows 3 rows; more rows scroll inside the list only. Read Only: list only, no input or trash buttons.
- Internal staff addresses only (contact data, PII). Changes are saved with the page Save; log adds and removals.


## D&A notification cards: layout and help (12/03/2026)
- Location fields (Notification Options and PlanetBids Vendor Network): Country | State/Province on the first row, City (wider) | Zip Code on the second; they stack on narrow screens. Vendor Network: Clear and Search right-justified below the fields (Search primary, disabled until at least one category).
- Supporting text moved behind an i-icon button next to each setting label (click opens a popover; Esc, outside click or the button closes it): By invitation only, Local only (both cards), Send Notifications (Vendor Network), Send Notifications (Extended Vendor Network, includes the "How we match vendors" copy). Blocking status stays visible: "Locked: the solicitation is closed." and "Available only in the Planning and Bidding stages."
- Toggle labels: "Send Notifications" on both network cards (card titles name the network).
- Extended Vendor Network layout: toggle; Keywords (label, compact input + Add, chips); result text left and Search right on one row; "Notifications remaining" at the bottom above a divider (same on the Vendor Network card).
- Accessibility: the i-icon button has an accessible name ("About [setting]"), aria-expanded and aria-controls; the popover is a non-modal dialog; Esc returns focus to the page. Technical: SettingToggle `info` prop; Gravity has no Popover component (gap).


## Overview: two-column layout (12/03/2026)
- Primary column (2/3 width): Identification, Categories, Special Notices, then the Description fields (one tabbed card, or separate cards with the existing "Show as separate cards" toggle).
- Secondary column (1/3 width): Contact, Activity, Related Records (Related Records shown from the Bidding stage on).
- Responsive: below a 960px content width the two columns stack into one (primary cards first, then secondary). Reading and keyboard order follow the same sequence.
- Description (Kenyon 12/03/2026): the "Show as separate cards" toggle and the description card(s) sit in a full-width container below both columns (not inside the primary column).


## Bidding Requirements: two-column layout (12/03/2026)
- Primary column (2/3): Key Dates, Response Requirements, Award Terms. Secondary column (1/3): Eligibility, Restrictions, Internal Only. Below a 960px content width the columns stack (primary first). Prototype tweak "layout" switches back to the original half-width card layout for comparison.


## Bidding Requirements: internal columns in wide cards (12/03/2026)
Applies when a primary-column card is at least 640px wide; narrower cards keep the stacked layout.
- Key Dates: dates first, two per row: Scheduled for publish on (Planning only) | Submissions due on, then Q&A Due (when Online Q&A is on; read-only echo). When Publish is hidden, Submissions due on | Q&A Due share the row. Pre-bid meeting always starts a new row (half width). When on: Attendance Required | Meeting date and time; Location (On-site / Remote / Hybrid) | Meeting address and/or Meeting link (Hybrid shows both, stacked in the right column); Additional details full width. Q&A Due now follows the other dates (also in the stacked layout).
- Response Requirements: Response format half width; Response types as a 2 x 2 grid (Line item | Cost file, Response file | Subcontractors); Bid bond toggle left with its details (format, amount, common values, warning) right when on; General attachments toggle left; attachment rows full width.
- Award Terms: Award Type | Estimated award value, Offer valid | Start/delivery date, Project duration | Liquidated damages, Payment bond | Performance bond.
- Reading and keyboard order: left then right, row by row.
- Fixes (Kenyon 12/03/2026): Key Dates uses a true 2-column grid so conditional items (Publish, Q&A Due, the Pre-bid details, Hybrid address + link) fill cells in order. Right-column items in toggle grids (Cost file, Subcontractors, Bid bond details, Meeting date and time, Meeting address/link) carry a vertical rule. Response format spans up to 560px so "Electronic & Paper" never clips.
- Rebuilt with explicit rows (Kenyon 12/03/2026): each row is [left][vertical rule][right]; the rule runs unbroken through all rows of a card. Key Dates rows: Publish | Due, Q&A Due | (blank) in Planning; Due | Q&A Due once published; Pre-bid meeting | (blank); Attendance Required | Meeting date and time; Location | Meeting address/link; then Additional details full width. Response types rows: Line item | Cost file; Response file | Subcontractors; Bid bond | Bid bond details; General attachments | (blank); attachments full width. Award Terms rows: Award Type | Estimated award value; Offer valid | Start/delivery date; Project duration | Liquidated damages; Payment bond | Performance bond.
- Key Dates update (Kenyon 12/03/2026): "Scheduled for publish on" and "Submissions due on" labels are bold. The ruled rows end after the dates; the Pre-bid meeting section sits below without the rule: [Pre-bid meeting | Attendance Required] (Attendance shown when Pre-bid = Yes), then left column Meeting date and time, Location, Meeting address/link and right column Additional details (textarea fills the height and width of its column). Narrow cards: one column in the same order.
- Key Dates (Kenyon 12/04/2026): a 1px Border/Subtle horizontal rule separates the Pre-bid meeting section from the date rows above it.
- Bid bond and bond rows, layout A (Kenyon 12/04/2026; replaces the wrapping row): row 1 = Format toggle + Amount (Amount sized to its content, 12/04/2026); row 2 (Edit Mode only) = Common Values as one thin row of 4 equal-width chips spanning the width of row 1 (24px tall, 1px subtle borders, small regular text in secondary color; selected value highlighted). Nothing wraps down to about 300px of cell width; Read Only is a single row. Applies to Bid bond details and every Award Terms bond.
- Response types, single column (card narrower than 640px; Kenyon 12/04/2026): the two stacks merge into one list and General attachments is always last, directly above its attachment list. Two columns at 640px+ are unchanged.
- **Date/time entry (Kenyon 12/04/2026, option 1 of 3; replaces the Schedule button + inline "Possible conflict" chip):** in Edit Mode, Scheduled for publish on, Submissions due on and Meeting date and time each have two typed inputs side by side: **Date** (MM/DD/YYYY; slashes insert as you type) and **Time (PST)** (digits fill h:mm; typing A or P adds AM/PM). Tab in, type, tab out: the value commits on blur or Enter. The **calendar button** inside the Date field opens the Scheduler (event load per day, then time slots); the **clock button** opens the Scheduler directly on step 2 (time slots) for the day in the Date field (12/04/2026, Kenyon; replaced a 30-minute time list); with no valid date it opens on step 1 (calendar). The conflict warning (12/04/2026, v3) shows only the warning icon and "Possible conflict"; it is a link-style button whose tooltip and accessible name give the detail ("[time] on [date] already has n events from other solicitations."). Selecting it opens the Scheduler on the time slots for that day with the conflicting slot selected and scrolled into view. The Scheduler always pre-selects the field's current time (typed or saved, rounded down to the 30-minute slot) when the day shown is the field's date. In Edit Mode there is 8px (Space-S) between each field label and its Date/Time inputs. Opened from the clock button, the Scheduler is the same size as when opened from the calendar button (step 1 is measured hidden first).
  - Messages sit on one line under the pair, linked with aria-describedby: errors (red): "Enter a real date as MM/DD/YYYY.", "Add AM or PM (type A or P).", "Enter a time as h:mm AM or PM.", "Enter the date and time." (required fields), "Must be after Scheduled for publish on." (Submissions due on), "Must be before Submissions due on." (Pre-bid meeting); otherwise the warning "Possible conflict. [time] on [date] already has n events from other solicitations ... Double booking is allowed." Scheduled for publish on can be cleared (empty = not scheduled).
  - Read Only shows the formatted value (MM/DD/YYYY h:mm AM TZ) or "Not scheduled".
  - Gravity gap: Input has only negative/positive status, so the conflict warning is message-only (Icon/Warning).
  - Prototype: order rules show errors but do not block Save; production should block Save on errors.
- Key Dates rev 2 (Kenyon 12/03/2026): Pre-bid meeting left column = toggle, Meeting date and time, Attendance Required, Location, Meeting address/link; right column = Additional details (top-aligned with the Pre-bid toggle, fills the column; shown when Pre-bid = Yes). Labels for Scheduled for publish on, Submissions due on and Meeting date and time use the same style as the other field labels (Gravity Legend, Label L Semi Bold, Text/Secondary).
- Key Dates rev 3 (Kenyon 12/03/2026): left column order is Pre-bid meeting, Attendance Required, Meeting date and time, Location, Meeting address/link.
- Response types rev (Kenyon 12/03/2026): two stacked columns with the vertical rule between. Left: Line item, Bid bond, Bid bond details (when Yes), General attachments. Right: Response file, Cost file, Subcontractors. Attachments list full width below. Narrow cards: one column, left list then right list.


## Columns layout: wide breakpoint (12/03/2026, trial)
- Overview and Bidding Requirements use the two-column layout between a 960px and 1,560px content width. At 1,560px and wider the page switches to the cards layout (half-width cards in the original order), because the 2/3 column becomes too wide while half-width cards (~770px) still fit internal columns. Below 960px the columns stack. The breakpoint uses the content-area width, so the Side Nav state affects it.
- Breakpoint changed to 1,680px content width (Kenyon 12/03/2026). 1,920px screens: columns with the Side Nav open, cards with it closed.
