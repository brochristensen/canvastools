# Canvas course rollover: cross-list sections, then copy content

## 1. Start the rollover

When this file referenced or uploaded by itself, start the Canvas rollover. Ask the following questions in your first reply, skipping any the professor already answered. Do not ask what to do with the file or summarize it.

> 1. Do you want to merge (cross-list) any sections for next semester?
> 2. What is the name or code of the course you are copying from, and what is its Canvas link?

After the professor answers:

- **If you can use Canvas:** Follow the steps below. Use the secure browser sign-in if needed, and confirm the exact plan before changing Canvas when it has not already been approved.
- **If you can't use Canvas:** Have the professor sign in to Canvas in a separate tab. Look up the official term dates and guide the professor one click at a time. Under **Courses → All Courses**, ask them to read out the matching unpublished course names and section numbers so you can identify the destination together. The professor makes the changes in Canvas and reports the import status. Do not request an extension, credentials, student information, or a destination URL. Do not claim to have made or verified changes you could not see.

This file is a reusable prompt and manual checklist. It does not authorize publishing a course.

The **source** is the course you copy **from**. The **destination** is the next-semester course you copy **into**. Ask for the **source URL only**. Find the destination in Canvas using the steps below. Never ask for credentials in chat.

### Identify the institution from the source Canvas link

- If the link's hostname is exactly `byui.instructure.com`, the institution is **Brigham Young University–Idaho (BYU–Idaho), in Rexburg**. Use [BYU–Idaho’s official Upcoming Dates & Deadlines index](https://www.byui.edu/academic-calendar/upcoming-dates-deadlines) on `byui.edu`. Open the current PDF linked there for the exact term and check the correct column (Full Semester, First Block, or Second Block). Use the PDF linked from the index rather than a saved copy or an older search result. Do not use BYU's calendar on `byu.edu` (Provo) or BYU–Hawaii's calendar. Apply this check to both the source and destination date ranges.
- For any other hostname, verify the institution through its official Canvas sign-in page or university website. If it is unclear, ask the professor which institution it is before choosing a calendar. Do not infer the institution from the course name or the letters “BYU.” If it is not BYU–Idaho, confirm the target term and use that institution’s official calendar and term sequence instead.

### Find the next semester and destination

1. For BYU–Idaho, use today's date in Rexburg (Mountain Time) and the [official term calendar linked from Upcoming Dates & Deadlines](https://www.byui.edu/academic-calendar/upcoming-dates-deadlines). The regular sequence is **Winter → Spring → Fall → Winter of the following year**. Unless the professor names a different term, choose the next regular semester whose full-semester classes have not started. If today's date is the first day of a semester, ask whether the professor means the one starting today or the following one. During a break, use the next regular semester on the calendar. For example, in December 2026, look for **Winter 2027**. Do not choose a summer session or a new block just because it starts sooner.
2. In Canvas, open **Courses → All Courses**. Check **Future Enrollments** and the rest of the list for courses that match the requested course name or code, the exact semester and year, and an **unpublished** status. Verify the course code, term, and actual section number in **Settings → Course Details** and **Sections** as needed. Exclude Campus Masters, sandboxes, and shells from other terms. Check whether each selected shell is full semester, first block, or second block; ask if that is unclear.
3. If the professor wants to merge, show the matching section numbers and course links. If they said to merge all matching sections and the matches are unambiguous, propose them all; otherwise ask which ones to include. If no merge is requested and exactly one shell matches, select it automatically. If more than one matches, show the options and ask which section to use. If none match, report the term and course you searched for and ask the professor to confirm the course code, term, or whether the shell is available. Do not ask for a destination URL or change any shell while the selection is unresolved.
4. Verify that the source and destination are distinct and on the intended Canvas instance. If they are on different instances, stop and discuss a course export/import. Before any cross-list or import, show the professor the source, proposed destination, semester, and any sections to move. Get confirmation if the professor has not already approved that exact plan.

## 2. Cross-list sections first, only if requested

Cross-listing moves **section enrollments** into one Canvas course. It does not merge the old shells' content, submissions, or grades. Do it before courses are published or students start submitting work. If any section is live, has student work or grades, belongs to a different term, or the control is unavailable, stop and contact your Canvas administrator. Do not unpublish or de-cross-list anything to get around a restriction.

1. In each destination section's course, open **Settings → Sections**. Verify the course code, term, actual section label, and Canvas course ID. The actual section label is not the number in the URL.
2. Unless the professor specifies a different parent, keep the shell with the **lowest actual section number**. Do not pick the parent by sorting Canvas IDs. Read the parent course ID from its course URL, the number after `/courses/`. Do not use the section ID from a section detail URL.
3. Before moving enrollments, make sure the professor has confirmed the exact moves and the final copy destination. Show the selected parent course by section number and Canvas link.
4. Starting in the **higher-numbered section's course**, open **Settings → Sections → [higher section name] → Cross-List this Section**. Enter the **parent course ID** in the Course ID field. Verify the displayed course and select **Cross-List This Section**. Repeat only for other confirmed child sections.
5. Open the parent course's **Settings → Sections** and verify that every intended section appears exactly once. If a section is already in the correct parent, do not move it again. Use the verified parent course as the destination for the import, not the former child shell.

### Example

| Actual section label | Canvas course ID | Role |
|---|---:|---|
| Section 4 | 108024 | Keep as the parent |
| Section 5 | 108032 | Move into Section 4's course |

In course **108032**, go to **Settings → Sections → Section 5 → Cross-List this Section**, enter **108024**, verify the match, and confirm. Section 4 is the parent because **4 is lower than 5**, not because its Canvas course ID happens to be smaller. Next, import the source content into course **108024**.

## 3. Copy all content and shift dates

1. Verify the target is the intended unpublished shell. Check its import history. If the same copy is already running, monitor it instead of repeating it. If there is already imported or instructor-created content that could be overwritten or duplicated, tell the professor and confirm how to proceed. Do not delete existing content to make room.
2. Look up the target term's start, end, and no-class dates on the institution's **official academic calendar**. Use the exact full-term or block dates. Use the source course's actual dates when set. If a master has no dates, check which term its existing due dates were built for and use that term's official boundaries. Ask if the intended calendar or date range is unclear. Do not infer the source range from the first and last assignment alone.
3. In the verified destination, open **Home → Import Existing Content** (or **Settings → Import Course Content**). Choose **Copy a Canvas Course**, search by the **source course ID**, and verify the match. Select **All content**.
4. Check **Adjust events and due dates → Shift dates**. In **Beginning date**, enter the old start and the new start; in **Ending date**, enter the old end and the new end. Verify all four values and their years. Do not remove dates, convert quiz types, or add weekday substitutions unless requested. Leave publication unchanged.
5. Select **Add to Import Queue** once. Wait for Canvas to show the result. If it is still running, record which job is pending and check back; do not queue a duplicate. If Canvas shows **Partially Completed**, open **View Issues** and record what did not transfer. Do not reimport or overwrite course content just to clear a warning.

## 4. Verify and report

- Confirm the copy went into the correct destination and its publication status is unchanged. If sections were cross-listed, verify them in **Settings → Sections**.
- Check that modules, the syllabus, and key assignments are present. Spot-check early-, middle-, and late-term due dates. Flag due dates on no-class days, stale dates written in page text, missing links, and external tools that need reconnection. Report issues without silently changing them.
- Report the destination URL, verified date range, sections moved (if any), Canvas's exact import status, and any warnings with links. Do not say everything copied successfully if Canvas reports an issue. Do not include student names, grades, or submissions in the report.

## 5. Audit the course dates

Audit the schedule before calling the rollover complete. Canvas can carry source-date conflicts into the new semester even when the import succeeds.

1. In the destination, check **Modules** and the **Syllabus** course summary. Make a table with one row per numbered module: module name, intended teaching week, actual due and to-do dates, and any conflict or proposed date. Include attendance, assignments, quizzes, and dated preparation pages.
2. Compare the dates with the institution's current official calendar for the correct term or block. Check holidays, substitute class days, and final exam dates. Flag consecutive modules that share a teaching week, unexpected gaps, attendance on no-class days, deadlines outside the term, and items due outside their intended module week.
3. Show the professor the table, any conflicts, and specific proposed dates before changing the schedule. Some overlaps are intentional. If a change would move later modules, show the affected dates too. Apply only the approved changes in the destination; leave the source unchanged.
4. Reopen the destination after saving and verify the dates in Canvas. Leave the course unpublished. If you cannot access Canvas, guide the professor through the same checks and say which dates you could not verify.

### Canvas references

- [Cross-list a section in Canvas](https://community.instructure.com/en/kb/articles/660764-how-do-i-cross-list-a-section-in-a-course-as-an-instructor)
- [Adjust events and due dates during an import](https://community.instructure.com/en/instructure/kb/articles/660737-how-do-i-adjust-events-and-due-dates-in-a-course-import)
