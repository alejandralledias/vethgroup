---
name: call-tasks
description: Log the day's client calls as Monday.com tasks for Veth Group. Use when Alejandra DL asks to "log today's calls", "create Monday tasks for my calls", "run call tasks", or "/call-tasks", or names a specific client call to turn into a task. Finds each call's notes (Wispr Flow first), creates a task in the All Tasks board under Call to Review with a formatted update and Veth subtasks, and DMs Alejandra Alaña on Slack.
---

# Call Tasks

Turn Alejandra DL's client calls into Monday.com tasks that Alejandra Alaña will review and delegate.

By default, handle **today's** calls (in Alejandra DL's time zone, Europe/Brussels). If the user names a date or a specific call, handle only that.

## 1. Find the calls

1. Check **Wispr Flow** first (`search_meetings`, filtered to the day and sorted by `start`). Then check **Monday AI Notetaker** (`explore_meetings`), **Google Calendar** and **Gemini notes** in Google Drive to catch calls Wispr Flow missed.
2. Only log **client** calls that have **already happened** and have notes or a transcript. Skip internal meetings (Team Sync and other meetings with only @vethgroup.com attendees).
3. If Wispr Flow didn't record a call, Alejandra DL may have recorded a voice note about it herself, usually titled "[Client] Tasks". Use its transcript as the source.
   - If a note comes back empty, it may still be syncing. Check again with `get_meeting` (`view_transcript`) and `resolve_share_link`. If it's still empty, ask the user for the notes.
   - **Never invent call content.**
4. Read the full summary, action items and transcript where available, so the description and subtasks are accurate.
5. Before creating anything, search the board for the title (e.g. `261218`) so you don't create duplicates.

## 2. Create the task

| Field | Value |
|---|---|
| Board | **All Tasks**, id `18422865461` (Veth Group Core workspace) |
| Group | `group_mm6jkrje` ("All Tasks") |
| Title | `Company Name — yymmdd`, e.g. `RJS Logistics — 261218` (em dash, call date) |
| Status (`color_mm7y60j9`) | `Call to Review` |
| Assigned By (`multiple_person_mm9knkgw`) | Alejandra DL, Monday user id `122282684` |
| Assigned To (`multiple_person_mm7yn4mt`) | **Leave empty.** Alejandra Alaña assigns it later. |
| Date Added (`date_mm8ckmgb`) | The call date |
| Call Notes (`link_mma4pg2d`) | The Wispr Flow share link, only when there's a real call recording |

If any create call fails because a column id is unknown, run `get_board_info` (columns only) and use the current ids.

## 3. Updates section (task description)

Post the description with `create_update` on the task. Use HTML only with `<strong>`, `<br>` and `<a>`. Don't use `<p>`, `<ul>` or `<li>`, because they add extra spacing.

Layout rules:
- Each section title goes on its own line in bold, with no bullet.
- Every line under a title is a bullet **indented one level**: four `&nbsp;` then `• `.
- Sub-bullets are indented two levels: eight `&nbsp;` then `◦ `.
- Leave **exactly one blank line between sections** (`<br><br>`) and none inside a section.
- Every section is bullets, including "Where the client stands" and "Sentiment". No paragraphs.

Template (`I1` = `&nbsp;&nbsp;&nbsp;&nbsp;• `, `I2` = `&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;◦ `):

```
<a href="WISPR_SHARE_LINK">Wispr Flow recording</a><br><br>
<strong>Task description:</strong><br>
I1 One or two lines on what the task is (what the call covered and what Veth needs to deliver).<br>
I1 Meeting attendees:<br>
I2 X, X and X from Veth Group<br>
I2 X, X and X from Company Name<br><br>
<strong>Noteworthy highlights</strong><br>
I1 short bullet<br>
I1 short bullet<br><br>
<strong>Main points agreed</strong><br>
I1 short bullet, no long descriptions<br><br>
<strong>Where the client stands</strong><br>
I1 short bullet<br><br>
<strong>Sentiment</strong><br>
I1 Sentiment of the call, if you can tell
```

This is how it should look in Monday:

```
Task description:
    • Review the RJS Logistics recurring sync: round 2 emails, list targeting... Then deliver the Veth follow-ups in the subtasks.
    • Meeting attendees:
        ◦ Alejandra DL and Jesus Esquivia from Veth Group
        ◦ Jonathan Graham from RJS Logistics

Noteworthy highlights
    • Round 2 email copy is live...
```

Rules:
- Make the **"Wispr Flow recording"** line the first line, with the link embedded in the text. **Leave it out** when there's no Wispr Flow call recording, or when the source was Alejandra DL's own voice note.
- Join names with commas and "and" (e.g. "Aliaman Shakir, Deborah McMurray and Anton Wurr from Intero Digital"). Put the Veth Group line first, then the client line.
- For attendees, list **only the people who actually attended**, never the whole calendar invite. Check Wispr Flow for this: `get_meeting_participants_enriched` (who has `spoke: true`) plus the transcript's speaker labels. Leave out invitees who show up only as calendar attendees and never spoke. If a speaker label is generic (e.g. "Intero Digital", "Speaker 2"), use cues in the transcript (people addressed by name) to identify them. If you still can't tell who it is, leave them out rather than guess.
- **Don't add any closing note or sign-off.** In particular, don't add "Veth Team: Please check the subtask section…".

## 4. Subtasks

- Create one subtask (`create_item` with `parentItemId`) for each thing **Veth Group** has to do after the call.
- If something is waiting on the client (info, copy, approvals, a decision), still make it a Veth subtask, written as a follow-up, e.g. "Get remaining industry copy from Jonathan". Someone at Veth has to chase it.
- **Don't assign subtasks to anyone.**

**Titles: short.** About 3–7 words, verb first, no details in the title. Examples: "Forward supplier list to Jesus", "Build NAICS industry lists", "Send Dec 23 meeting invite", "Get remaining industry copy from Jonathan".

**Context goes in the subtask's Updates section.** Right after creating each subtask, post an update on it (use `create_updates` to post them all in one call) in this layout, with the same indentation rules as the task description:

```
<strong>Context</strong><br>
I1 Why this exists: what was said on the call, by whom<br>
I1 Key details: numbers, names, dates, files, links<br><br>
<strong>What to deliver</strong><br>
I1 The concrete outcome that counts as done
```

Write it so whoever picks up the subtask can act without listening to the call. Check facts against the transcript, not only the AI summary (summaries can mishear things, e.g. "72K contacts" vs. "$72K contracts").

## 5. Wispr Flow access for Alejandra Alaña

Alejandra Alaña needs access to every Wispr Flow call tied to a task you create. The Wispr Flow connector can't change sharing, so list those calls in the wrap-up and remind the user to share them manually: Wispr Flow app → Notetaker tab → menu (⋯) next to the meeting → Share → add Alejandra Alaña.

## 6. Slack notification

After each task **and** its subtasks are created, DM Alejandra Alaña on Slack (user id `U0AST54LE2V`, alejandra@vethgroup.com). Send one message per task, with this exact copy followed by the task link:

```
Hey! A new task has been logged into Monday for you to check out! ✨
[Company Name — yymmdd](TASK_URL)
```

The Slack connector posts as the signed-in user, so the message comes from Alejandra DL's account. Mention that in the wrap-up.

## 7. Wrap-up for the user

Report briefly:
- each task created (with link) and its subtasks
- calls you skipped and why (no recording, not happened yet, internal)
- Wispr Flow calls the user still needs to share with Alejandra Alaña
- anything you couldn't do
