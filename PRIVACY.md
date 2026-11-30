# PremedPilot — Privacy

PremedPilot is an instruction-only skill. It runs inside the AI host the user
already uses (for example Claude, ChatGPT, Gemini, or a local agent). The
author operates no server, no database, and no analytics for it.

## What it works with

To advise, the skill uses details the user types into the conversation:
grade level, GPA, test scores, class rank, extracurricular activities,
immigration status, and preferences such as location and cost. It does not
ask for names, email addresses, or postal addresses, and it does not need
them to work.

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

PremedPilot is intended for high school students, including students under
18, and for their parents. For a student under 18, a parent or guardian is
invited to take part in or review the consultation and its output.

## What it is not

PremedPilot is a copilot for initial direction on college pathways. It is
not a counseling service, not a healthcare service, and not a replacement
for a school counselor or a qualified advisor. Its intended users are
adults — parents, guardians, school counselors, and applicants aged 18 or
over. It is not intended for users under 18, and it does not collect
information from children: the adult operator supplies category-level
information about the student who is the consultation's subject. Its output is AI-generated,
is not a promise of admission, and should be reviewed with a counselor or
guardian before application decisions are made.

## Contact

Questions about this policy: vinurajd@gmail.com
