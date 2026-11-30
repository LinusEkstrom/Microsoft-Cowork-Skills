# Find Available Time Slots

A Microsoft 365 Copilot Cowork skill that finds the time slots when **everyone** on a list of people is free,
based on their Outlook/Exchange calendars, and lists them in a fixed, easy-to-read format.

## What it does
- Checks everyone's calendar over the period you ask for, in 30-minute steps.
- Keeps only slots that are free for all, inside a **09:00–17:00** working day.
- Respects lunch: **11:30–12:00** for people in Norway, **12:00–13:00** for people in Sweden and elsewhere.
- Handles **several time zones** – a slot must fit everyone's working day.
- Skips weekends unless you ask for them.
- **Read-only:** it never books, sends or changes meetings.

## Example output
```
Days with availability:
- Monday 29th of April: 10-12, 13:30-15
- Tuesday 30th of April: 9-11

Days without availability:
- Thursday 2nd of May is fully booked

All times are in W. Europe Standard Time
```

## Requirements
- Microsoft 365 Copilot with Cowork
- Permission to see the other people's free/busy information in Outlook (people outside your organisation
  are listed as "availability unknown")

## Install
1. Download [`SKILL.md`](SKILL.md) and upload it to a Copilot Cowork chat.
2. Type: *"Install the uploaded skill as my personal skill find-available-time-slots."*
3. Approve the save. Copilot saves it as `find-available-time-slots/SKILL.md` among your personal skills.

## Run it
- *"Find available time slots for Anna, Erik and Kari next week."*
- *"When are these four people all free between 4 and 8 May?"*

To change the working hours or lunch rules, edit the "Apply the rules" step in the skill file.
