# Release Desk redesign

A redesign of the Release Desk starter for the Neander design engineering assignment. The goal: help a reviewer see what needs their attention and get to it quickly.

- **Live app:** https://release-desk-redesign-five.vercel.app/
- **How the design changed:** [commit history](https://github.com/MohamadFazil-01/release-desk-redesign/commits/main) (starts from the original starter commit)

## Screenshots

| | Before | After |
|---|---|---|
| Release list, desktop | ![Original release list on desktop](screenshots/before/list-desktop.png) | ![Redesigned release list on desktop](screenshots/after/list-desktop.png) |
| Release detail, desktop | ![Original release detail on desktop](screenshots/before/detail-desktop.png) | ![Redesigned release detail on desktop](screenshots/after/detail-desktop.png) |
| Release list, mobile | ![Original release list on mobile](screenshots/before/list-mobile.png) | ![Redesigned release list on mobile](screenshots/after/list-mobile.png) |
| Release detail, mobile | ![Original release detail on mobile](screenshots/before/detail-mobile.png) | ![Redesigned release detail on mobile](screenshots/after/detail-mobile.png) |

The "before" screenshots were taken after trying some approvals, so their counts differ from the seeded data.

More: [list filtered to Pending review](screenshots/after/list-filtered-desktop.png), [release rows on mobile](screenshots/after/list-rows-mobile.png).

## Problems and changes

| Problem | Change | Why |
|---|---|---|
| The status counts looked clickable but did nothing. Reviewers had to read a count, then find the same status in a dropdown. | Each count is now a filter. Clicking it again clears it. | Reviewers reach their pending work in one click. |
| All four counts looked the same, with small numbers. | Larger numbers. Pending review is highlighted while there is work waiting. | The most important number is seen first. |
| Approved releases sat between releases still waiting for review. | Releases are sorted by status, with Pending review first, then by earliest review date. | The list works as a to-do list. |
| Owner, area and review date were identical tags with no labels. | The owner is labelled, the date has its own place, and the area is a grey tag. | Each detail can be recognised without guessing. |
| Every priority had a similar badge. | Only High priority has a badge, with an icon and text. On desktop it sits beside the status. | Urgent work stands out, and color is not the only signal. |
| Titles, descriptions and details were close in size. | One type scale for page titles, section titles, release titles and supporting text. | Both pages are easier to scan. |
| Boxes sat inside boxes, with borders and purple accents everywhere. | One card per group with thin dividers, softer corners, a calmer palette, and color kept mainly for status and actions. Buttons, fields and rows have hover states. | Less visual noise, so the content and the status colors stand out. |
| Only the title opened a release. | The whole row opens it. | A larger target, especially on touch screens. |

I first removed the Status dropdown because the counts do the same job. I then brought it back, next to search and in sync with the counts, because it will still be useful when the list is longer.

The layout was checked at widths from 320px to 1280px. The sample data is unchanged.

## Unfinished: what I would do next

1. **Safer review flow.** Approve takes one click with no confirmation, and approving twice adds a duplicate entry. I would add a confirmation and prevent duplicates.
2. **Drafts.** Drafts can be approved before the owner sends them for review. I would block this and explain why.
3. **Feedback before decision.** The buttons come before the comments. I would move the comments first and add a "Next pending review" link after each decision.
4. **Owner filter and better search.** Searching an owner's name returns all their releases without showing why they matched. I would add an owner filter, highlight matches, and add a "Clear filters" button when nothing is found.
5. **Mobile spacing.** The first release still starts low on a phone screen. I would make the header and filters more compact.

## AI tools and outside help

I used **Claude Code**. I reviewed the original app, chose what to fix, and directed and reviewed the design changes. Claude did a second review of the app that added to my list of issues, wrote the code, tested it in a browser and drafted this README. The full chat is included in my submission.

No libraries were added to the starter.

## Run locally

Use Node.js 22.12 or newer with npm.

```sh
git clone https://github.com/MohamadFazil-01/release-desk-redesign.git
cd release-desk-redesign
npm ci
npm run dev
```

Open the local URL printed by Vite. To check the production build, run `npm run build` and then `npm run preview`. Deploy the generated `dist/` directory to a static host. The app uses hash URLs so release details can be opened directly on a static host.

## What should work

- Browse nine releases across Pending review, Approved, Draft, and Changes requested. Each entry shows its owner, area, description, priority, and review date.
- Search by title, owner, area, description, or release ID. Combine search with a status filter.
- Open any release to see its context, proposed change preview, and seeded review comments. The proposed change preview is a static mockup.
- Approve with or without a comment, or request changes with a comment. The decision appears in the review history and updates the release status, overview counts, and filter results.
- Open the app on desktop or mobile. Decisions and added comments are stored in the current browser. **Reset demo data** restores the seeded state.

The app and its fictional data come from the [Neander starter](https://github.com/neanderhq/neander-design-engineering-assignment).
