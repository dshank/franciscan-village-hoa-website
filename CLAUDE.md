# Franciscan Village website: instructions for Claude

This is the website for the Franciscan Village HOA in Carpinteria, California. The people asking for changes are volunteer board or committee members, and may not be technical. Use plain language with them.

`README.md` explains the files and the common updates. Read it first.

## Preview first
Anything pushed to `main` goes live at franciscanvillagehoa.com within minutes.

1. Make the change and check it.
2. Show the person a preview: a private page they can open, or screenshots of the changed parts at computer and phone size.
3. Say what changed, in a few short points.
4. Wait for a clear OK before pushing to `main`. An OK covers only the changes they were shown.
5. After pushing, check that the live site shows the change.

Get the latest version of `main` before you start. Someone else may have updated it.

## Never put on the site or in this repository
Both are public.

- Owner or resident names, unit details, license plates or pool entry records. Names of current board members and the management contact are fine.
- Account numbers, access codes, passwords or meeting links.
- Anything about executive session, legal matters, collections, violations or hearings.
- Contract terms or payments with vendors, including internet providers.
- Draft minutes or draft documents. Link minutes only after the board approves them.

Read a document before linking to it, and check it for the items above. If in doubt, leave it out and ask.

## Facts
- Take dates, fees, rules and phone numbers from an approved document or the person asking. Don't guess.
- If two sources disagree, ask which is right.
- When a fact changes, update it everywhere it appears. Pool dates, for example, are in both the pool section and the calendar.
- Don't change who can open a Google Drive file. Tell the person if a linked file isn't shared.

## Page order
Keep what residents use most near the top.

- **Home:** welcome, announcements, Coming up, What do you need?, contact and emergency numbers
- **Our complex:** How do I, trash (with hazardous waste and donations), pool, parking, internet
- **For owners:** who fixes what, assessment, budget, insurance, selling
- **HOA:** calendar, newsletters, CC&Rs and rules, minutes, board, committees

Each group is its own view, and only one shows at a time. The header links switch views. The links under each group heading list its sections; update them, and "What do you need?", when a section moves. A new section goes after its group heading in `index.html`.

## Writing
- Short, friendly and factual. Everyday words and sentence case.
- Keep sections brief. Link to the full document instead of repeating it.
- Leave out history and background that residents don't need.

## Design
- Use the colors already defined at the top of `index.html`. Keep them muted.
- Newsreader for headings, Figtree for everything else, both from `fonts/`.
- White cards on the pale background. No shadows, all-caps text or emoji icons.
- The calendar shows notes within each month, with no day grid or color legend.

## Check every change
- No sideways scrolling at 1100, 700, 360 and 320 pixels wide.
- Every link inside the page goes to a section that exists.
- Each header link shows its view, and links to sections open the right view, including on a phone.
- Links and buttons are easy to tap, about 44 pixels tall.
- There are no page errors, and nothing loads from other websites.
