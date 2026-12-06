# Prototype validation plan (business side)

Status: **ready to run**. This plan validates the A+B prototype with the two
user groups before any design work is ported into the real `api/ui` screen.

## Links

- **A+B clickable prototype (use for this validation):**
  https://wbapp-gwmunvbpckimiux6sb2csd.apps.workbuddy.host/?sharecode=HFCFWCEIQK
- **Static real-data snapshot (context only, not the prototype):**
  https://wbapp-2m8jv1oxegctc3cyvzyleb.apps.workbuddy.host/?sharecode=QEMRUXL2ZS
- **English handover handbook:** `HANDBOOK.html` in this directory.

The prototype has 36 sample materials and keeps all changes in browser memory.
Refreshing the page restores the original state. Do not use it to judge data
quality; use the static snapshot for that.

## Goal

Answer one product question with evidence:

> Should `Browse & select` replace the current `/ui`, or become an additional
> selection view that coexists with it?

Secondary questions:

- Does the Admin workspace preserve the approval and audit workflow admins need?
- Is the card-based Browse view faster and clearer for shop-floor selection?
- Are the supplier quick-card and the "reference only" price treatment acceptable?

## Participants and setup

| Track | Participants | Device | Duration |
| --- | --- | --- | --- |
| A - Office administrators | 2 people who currently maintain materials and approvals | desktop browser | 20 min |
| B - Shop floor / warehouse | 3-5 people who pick or issue materials | tablet or phone browser | 15 min |

Run the sessions separately. Ask participants to think aloud and record the
first place they hesitate; do not coach them through a task.

## Track A - Office administrators

1. Open the prototype and stay in **Admin workspace**. Find a material by
   category, brand and a part number. Note whether the Size column is enough to
   identify the item.
2. Open the detail panel and check the confidence/status badges. Confirm the
   supplier quick-card shows contact, lead time, email and payment terms.
3. Click **Edit**, change one field, review the live before/after diff and the
   "Changed by" column, then submit for approval.
4. Go to **Review changes**. Approve one request and reject another with a
   preset reason. Confirm the reason appears in the audit trail.
5. Open **Suppliers**. Add or edit a supplier, rename one, and confirm linked
   materials follow the new name.
6. Ask the three decision questions at the end of this section.

**Feedback questions:**

- Are the approval summary and rejection presets sufficient for daily use?
- Is it acceptable that suppliers are edited directly, without approval?
- Will `Browse & select` replace the current `/ui`, or should it coexist as an
  additional selection view? Why?

## Track B - Shop floor / warehouse

1. Open the prototype and use only **Browse & select**. Try a tablet or phone
   if available.
2. Find a board by category pill and swatch, then open the detail drawer.
3. Find a hardware item by part number and check the "model · key spec" Size
   line. Confirm it is enough to pick the right item.
4. Open the supplier contact card from the detail drawer and use **View** to
   jump to the filtered supplier list.
5. Confirm that prices appear only in the detail area and are labelled
   "reference only - subject to change".
6. Ask the two decision questions at the end of this section.

**Feedback questions:**

- Are the swatches sufficient to judge a material, or are real photos needed?
- Is card-based selection faster than the current table for your task?

## Recording template

Copy this table into the results document and fill one row per participant.

| Participant | Track | Tasks completed without help | First hesitation | Blocker / bug | Would use this daily? | Key quote |
| --- | --- | --- | --- | --- | --- | --- |

Use `yes / no / partial` for the daily-use column. Capture exact wording for key
quotes; do not paraphrase a complaint into a feature request.

## Decision rule

Recommend a route only after all sessions are complete:

- **Browse replaces `/ui`** if every Track B participant completes selection
  without help, at least 4 of 5 would use it daily, and Track A confirms the
  Admin workflow still covers approvals.
- **Browse coexists as an extra view** if Track B succeeds but Track A needs the
  dense table for bulk edits or cannot give up the current workflow.
- **Iterate before porting** if more than one participant from either track
  hits the same blocker, or if swatches alone are judged insufficient for
  selection.

Attach the completed table and the three key quotes to the decision record.
The outcome determines whether the design system is ported into `api/ui`, added
as a separate selection route, or revised first.

## After validation

1. Write the decision and supporting evidence into `docs/` or the project log.
2. If approved, port the warm-neutral + indigo design tokens into `api/ui`
   without changing the approval state machine.
3. If Browse replaces `/ui`, plan a redirect and a short transition note for
   existing users; if it coexists, add an explicit entry point from `/ui`.
4. Do not start internal-company deployment until real authentication exists;
   the current `X-Actor` header is free text and cannot support an audit trail.
