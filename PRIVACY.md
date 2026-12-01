# PremedPilot — Privacy

PremedPilot is an instruction-only skill. It runs inside the AI host the user
already uses (for example Claude, ChatGPT, Gemini, or a local agent). The
author operates no server, no database, and no analytics for it.

## What it works with

To advise, the skill uses details a parent or guardian shares in
conversation about their child, in category and range form: grade level,
GPA, test scores, class rank, extracurricular activities, immigration
status category, and preferences such as location and cost. PremedPilot
does not collect information about children: no child is a user of the
skill, nothing about a child is stored, retained, or transmitted, the
conversation context is used only to produce that conversation's output,
and the skill never asks for a child's name, school name, address, date
of birth, or any document or ID number.

Everything shared in the conversation is treated as conversation-specific
context, used only to produce the advising output in that conversation.

## Storage and retention

The skill stores nothing and sends nothing to the author. Its outputs (the
analysis files and the recommendations CSV) are created in the user's own
environment, under the user's control, and the user decides what to keep or
delete. No data received through the skill is retained by the author, for
any length of time.

## Network access

The skill's only network behaviour is in the other direction: it may fetch
updated program datasets from this public GitHub repository, checking the
published SHA-256 hash before using a download. That request carries none
of the user's data.

## Bundled data

The datasets bundled with the skill describe colleges and BS/MD programs
from public sources. They contain no personal data.

## What it does not ask for

It never needs a name, an email or postal address, a date of birth, or any
document or ID number. Immigration status is used only as a category (for
example citizen, permanent resident, or a visa type) because some programs
restrict eligibility by status; no document or number is requested, and a
user may decline to share the category. Identifying detail volunteered
beyond the profile fields is not recorded in the skill's outputs.

## Who it is for

PremedPilot is for parents and guardians — adults interacting on behalf
of their child — and for school counselors advising them. It is not
intended for students or for anyone under 18: a student is the subject
of a consultation, never its user.

## What it is not

PremedPilot is a copilot for initial direction on college pathways. It is
not a counseling service, not a healthcare service, and not a replacement
for a school counselor or a qualified advisor. Its intended users are
parents and guardians, and the counselors advising them. It is not
intended for students or for users under 18, and it does not collect
information about children: a parent supplies category-level information
in conversation about the student who is the consultation's subject, and
nothing is stored, retained, or transmitted. Its output is AI-generated,
is not a promise of admission, and should be reviewed with the student's
school counselor or another qualified advisor before application
decisions are made.

## Contact

Questions about this policy: vinurajd@gmail.com
