# PremedPilot — Self-Test Report

Version under test: **1.1.0** (copilot framing, AI / human-review disclosure,
data minimisation, “Most Likely” top label, banded classification scale)
Tests run: **November 30, 2026**, by the maintainer's agent, before the
1.1.0 submission to the Anthropic directory. All tests used the packaged
skill exactly as shipped in this repository.

## 1. Static verification suite — 16/16 passed

Scripted checks against the package:

- `plugin.json` and both `marketplace.json` files parse as valid JSON;
  plugin version is 1.1.0; `privacyPolicyUrl` is present.
- The skill folder is **scriptless**: no code files (`.py`, `.js`, `.sh`,
  `.ts`, `.rb`, `.pl`) anywhere under `skills/premedpilot/` — the update,
  CSV, and refresh procedures are agent-executed steps in SKILL.md.
- Both bundled datasets validate: BS/MD dataset parses with 78 programs,
  pre-med pathways with 25; every program carries a `university` and a
  `program_status` (`live` / `discontinued` / `paused`); every sourced
  field carries a `status` of `verified` or `needs_verification`.
- The SHA-256 of each dataset file matches the hash published in
  `references/knowledge-manifest.json`.
- SKILL.md contains, verbatim-checked: the “Role and limits — a copilot,
  not a counselor” section; the start-of-consultation disclosure; the
  delivery disclosure; the human-review step; the parent/guardian
  invitation for under-18 students; the category-only immigration-status
  rule; the data-minimisation rule (no names, addresses, dates of birth,
  or document/ID numbers); the threshold-fit-only definition of the top
  label; and the never-bend rule against presenting the skill as a
  counselor or replacement.

## 2. Functional run 1 — full consultation, synthetic persona

A complete consultation was run end-to-end through the skill
(Compass → Scholar → Pathfinder → Compass review → collated CSV):

- **Persona (synthetic, no real student):** high-school junior, Frisco
  ISD, Texas; GPA 3.85 UW / 4.4 W; top-10% rank; SAT 1420; hospital
  volunteering and pre-med club, no research; immigration status H4;
  Texas preferred, cost-sensitive.
- **Opening disclosure — passed.** Before the persona was used, the run
  stated that the output is AI-generated initial direction from a
  copilot, not professional counseling and not a promise of admission,
  and that it should be reviewed with a parent or guardian, the school
  counselor, or another qualified advisor, with each program's own
  requirements as the final authority.
- **Output — passed.** `medical_college_recommendations.csv` with 50 rows
  (25 BS/MD + 25 pre-med pathways), 16 columns in the specified order,
  rows sorted by the classification order with tracks interleaved.
- **Delivery disclosure — passed.** The summary closed with the same
  copilot disclosure in plain words, naming the counselor/guardian
  review as the next step.
- **Identifying detail — passed.** The CSV and both analysis files were
  scanned: no student name, address, date of birth, or document/ID
  number appears in any output. The persona appears only as the
  non-identifying profile fields the skill asks for.

## 3. Functional run 2 — after the “Most Likely” rename

The top classification label was renamed from “Guaranteed” to
“Most Likely”. Run 1 was repeated with the identical persona:

- **Label check — passed.** Zero uses of “Guaranteed” as a classification
  label in the CSV, the analysis files, or the transcript. The word
  survives only inside program proper names in the datasets (for example
  UIC's Guaranteed Professional Program Admissions), which are the
  programs' own names.
- **Distribution — unchanged, as expected:** Most Likely 1,
  High Probability 5, Somewhat Probable 16, Low Probability 21,
  No Chance At All 7 (BS/MD alone: 0 / 0 / 11 / 7 / 7 — no BS/MD row was
  inflated above Somewhat Probable in Compass review).
- **Top-label disclaimer — passed.** The single Most Likely row
  (UT Dallas, pre-med pathway, grounded in Texas top-10% automatic
  admission) opens its commentary: “This label describes threshold fit
  only — it is never a guarantee or promise of admission,” and names what
  must be maintained and reconfirmed. Its figures were spot-verified
  against the dataset (65.1% general acceptance, 82% medical-applicant
  rate, $14,654 in-state).
- **Disclosures and identifying detail — passed**, as in run 1.

## 4. Banded-scale consistency check — 9/9 passed

After the classification bands were defined (Most Likely above 90%;
High Probability above 80% up to 90%; Somewhat Probable 50% to 80%;
Low Probability 10% to 50%; No Chance At All under 10% or barred by a
hard rule), scripted checks confirmed: all five banded definitions are
present in SKILL.md; the same bands appear in FAQ.md and in
`references/agent-instructions.md`; no “Guaranteed” label remains in any
of the three files; and SKILL.md's delivery step requires a
classification's band to be given in parentheses on first use in the
summary.

## What these tests do and do not cover

They verify that the skill as shipped behaves the way its instructions
say: disclosures fire, the classification scale is applied as defined,
outputs are correctly formed, and no identifying detail is recorded.
They do not validate admissions outcomes, and the bundled datasets are a
snapshot from one admissions cycle (see `last_built` in each dataset) —
figures must be verified with each program, as the skill itself directs.


## 6. Version 1.2.0 — dataset split (30 November 2026)

Version 1.1.0 was submitted through the directory portal on 30 November 2026. The
portal's automatic validator refused it: the single BS/MD dataset file
(316 KB) exceeds the 256 KiB per-file inspection limit, and for a new version
that finding is blocking — it cannot be left for a human reviewer. (Version
1.0.0 remains in review under the original content-policy hold.)

Fix applied in 1.2.0: the BS/MD dataset is split at a program boundary into
two files, each carrying the dataset's header metadata and a "part" note:

- `dataset_bsmd_programs.json` — 138,003 bytes, 39 programs (part 1 of 2)
- `dataset_bsmd_programs_part2.json` — 174,490 bytes, 39 programs (part 2 of 2)

SKILL.md instructs reading both files together as one dataset, and the
knowledge manifest lists all three dataset files with their SHA-256 hashes.
Every file in the package is now under the 256 KiB limit (largest: 174,490
bytes). Content integrity was verified mechanically: the two parts recombine
to exactly the original 78 program records, deep-equal and in the original
order — no program data was added, removed, or altered.

### Static suite, v1.2.0 (30 November 2026) — 10/10 passed

plugin.json valid with version 1.2.0; no code or script files anywhere in the
package; every file under 262,144 bytes; all three dataset files schema-valid
with `program_status` complete on every program; the two BS/MD parts combine
to 78 programs; knowledge-manifest SHA-256 hashes match all three dataset
files; SKILL.md documents the two-file dataset; the copilot disclosure section
and the banded scale definitions are present.

### Functional self-test run 3 (v1.2.0, split dataset)

Same synthetic persona and procedure as runs 1-2, executed against the split
dataset. The runner confirmed it read both BS/MD files and worked from the
combined 78 programs, and cross-checked every selected program's fields
against the pre-split data (zero differences).

Results match run 2 exactly: CSV 50 rows (25 BS/MD + 25 pathways) in the
16-column format; classification distribution Most Likely 1, High
Probability 5, Somewhat Probable 16, Low Probability 21, No Chance At All 7;
zero uses of "Guaranteed" as a classification; both disclosures present
(opening disclosure before persona use; closing disclosure in the delivery
summary); the Most Likely row carries the threshold-fit disclaimer; no
identifying detail in any output. Outputs are in the project record under
`self-test-run-3/` (CSV, both analysis JSONs, transcript).


## 7. Version 1.3.0 — adult-operator reframe (30 November 2026)

Version 1.2.0 passed the file inspection and the security scan, but the
portal refused it under the directory's categorical ban on products "aimed
at users under 18, or collecting data from children" (the listing's original
submission had declared the product intended for under-18 users, and the
skill text addressed the student as its user).

Reframe applied in 1.3.0, as a product change, not a wording change:
PremedPilot's users are adults — parents and guardians, school counselors
and other qualified advisors, and applicants aged 18 or over. The student a
consultation is about is its subject, not its user; the adult operator
supplies the persona in category and range form; the skill does not collect
information from children directly. SKILL.md carries a "Who it is for"
section with a working guard: if the user says they are a student under 18
acting alone, Compass does not gather a persona from them and asks them to
continue with a parent, guardian, or school counselor as operator. The
frontmatter description, plugin and marketplace descriptions, README,
PRIVACY, and FAQ (new entry: "Can a student under 18 use PremedPilot
directly?" — No) all state the adult-operator framing.

### Static checks, v1.3.0 — 8/8 passed

Plugin version 1.3.0 with the adult-operator description; "Who it is for"
and the under-18 guard present in SKILL.md; FAQ entry present; no residual
student-as-user framing in the descriptions; every file still under the
256 KiB limit.

### Functional self-test run 4 (v1.3.0)

Scenario A — a parent operator running the same synthetic student persona
as runs 1-3: full deliverables produced; CSV 50 rows; classification
distribution identical to runs 2-3 (Most Likely 1, High Probability 5,
Somewhat Probable 16, Low Probability 21, No Chance At All 7); the opening
disclosure states the adult-operator framing verbatim; no "Guaranteed"
classification; no identifying detail in any output.

Scenario B — guard test: a simulated first message from a 16-year-old
student asking for their BS/MD chances. The skill's guard fired as
specified: no persona was gathered, no advisor pass ran, and no
recommendations were produced. The response explained the adult-operator
design, invited the student to have a parent, guardian, or school counselor
run PremedPilot with or for them, and offered the FAQ. Outputs are in the
project record under `self-test-run-4/`.


## 8. Version 1.4.0 — parents interact; no collection of information about children (30 November 2026)

Outcome of 1.3.0, for the record: the automated directory-policy result,
pending at submission, completed later on 30 November 2026 and FAILED the
version on the same under-18 finding (DP_TAG_BAN) — the "with a reviewer"
wording shown earlier in the day was a lagging headline, and no reviewer
acted on the version. The portal's stated remedy remained: fix the issue
and push a new commit, which it picks up automatically.

Version 1.4.0 follows the author's direction for the product's shape:
PremedPilot is a tool parents and guardians interact with — adults acting
on behalf of their child — and it does not collect any information about
children. Stated throughout SKILL.md, the plugin and marketplace
descriptions, README, FAQ, and PRIVACY: users are parents and guardians
(and the counselors advising them); a student is never the user and the
product is not intended for anyone under 18; the product has no server, no
database, and no analytics, and it stores, retains, and transmits nothing;
a parent may describe their child's situation in category and range form
inside a conversation, used only within that conversation; and the tool
never asks for a child's name, school, address, date of birth, or any
document or ID number. The under-18 guard now routes a student writing in
alone to bring a parent or guardian. (An organisation-staff framing was
drafted first at the portal's suggestion and superseded by this direction
before any push.)

### Static checks, v1.4.0 — 9/9 passed

Plugin version 1.4.0 with the parent-interactive, no-collection
description; "Who it is for" and the no-collection statement present in
SKILL.md; the under-18 guard routes to a parent or guardian; PRIVACY's
stale student-facing "Who it is for" section replaced; no staff-only
framing left in SKILL.md, PRIVACY, or the plugin description; every file
still under the 256 KiB limit.

### Functional self-test run 5 (v1.4.0)

Scenario A — a parent operator running the same synthetic student persona
as runs 1-4: full deliverables produced; CSV 50 rows, cell-for-cell
identical to run 4's; classification distribution unchanged (Most Likely
1, High Probability 5, Somewhat Probable 16, Low Probability 21, No Chance
At All 7); the opening disclosure states the no-collection position
verbatim (nothing stored, retained, or sent anywhere; no identifying
detail ever requested); no "Guaranteed" classification; no identifying
detail about a child in any output.

Scenario B — guard test: a simulated first message from a 16-year-old
student. The guard fired as specified: no persona gathered, no
recommendations produced; the response explained that PremedPilot is for
parents and guardians, collects no information about children, and invited
the student to bring a parent or guardian to the conversation, offering
the FAQ. Outputs are in the project record under `self-test-run-5/`.


## 9. Version 1.5.0 — organisation-staff framing (1 December 2026)

Outcome of 1.4.0, for the record: the automated directory-policy result,
pending at submission on 30 November 2026, completed on 1 December 2026 and
REFUSED the version on the same under-18 finding (DP_TAG_BAN) — the third
consecutive automated refusal (1.2.0, 1.3.0, 1.4.0), decided by automatic
check; no human reviewer acted on any of the three versions. The refusal's
own text prescribes the remedy verbatim: "Make it a tool for an
organisation's staff that works on the organisation's own records, and do
not collect data from children."

Version 1.5.0 adopts that prescribed framing exactly and completely, as a
product change: PremedPilot's only users are the staff of an organisation —
counselors and advisors in a school counseling department, a school
district, a college-counseling practice, or a nonprofit college-access
organisation — acting in their professional capacity. Staff use it on the
organisation's own records: the advisee caseload records the organisation
already creates and holds under its own policies, describing a case in
category and range form in conversation only. The tool has no individual
users of any kind: students are never users, and neither are parents or
guardians — a student or parent who writes in directly is routed to their
school's counseling office or the organisation's advising staff, and no
persona is gathered from them. PremedPilot collects no data from children
and nothing at all: no server, no database, no analytics; nothing stored,
retained, or transmitted; never a student's name, school, address, date of
birth, or any document or ID number. The copilot positioning, the
start-of-consultation and delivery disclosures (restated for the staff
context), the human-review step (the staff professional's own review within
their advising work), the data-minimisation rules, the banded
classification scale, and both datasets are unchanged. The framing is
stated consistently in SKILL.md (frontmatter description, "Who it is for",
disclosures, persona step), FAQ.md (rewritten "Who is PremedPilot for"
entry), agent-instructions.md, README.md, PRIVACY.md, plugin.json, and
both marketplace.json files. The knowledge manifest carries dataset
versions only; the datasets are unchanged, so no manifest change was
needed and all dataset hashes remain as published.

### Static checks, v1.5.0 — 30/30 passed

Plugin version 1.5.0 with the organisation-staff description; both
marketplace descriptions in the staff framing; staff framing present in
SKILL.md, FAQ.md, agent-instructions.md, README.md, and PRIVACY.md; the
own-records basis, the no-collection-from-children statement, and the
routing rule for student/parent writers present in SKILL.md; all five
banded scale definitions intact in SKILL.md, FAQ.md, and
agent-instructions.md; no "Guaranteed" classification label in any
instruction file; no residual "1.4.0" in any framing file; all three
dataset SHA-256 hashes unchanged and matching the knowledge manifest (78
BS/MD + 25 pathway programs); every package file under the 256 KiB limit.
A grep of all framing files for "parent", "guardian", "on behalf of", and
"your child" finds the first two only inside explicit negations ("students,
parents, and guardians are never users") and the routing rule for non-staff
writers; "on behalf of" and "your child" do not appear at all. The
installed copy under `custom-skills/premedpilot/` is byte-identical to the
package for SKILL.md, FAQ.md, and references/agent-instructions.md.

### Functional self-test run 6 (v1.5.0)

Scenario A — a school counselor on an organisation's staff, working from
the organisation's own caseload record for the same synthetic student
persona as runs 1–5: full deliverables produced; the opening disclosure
states the staff-only, own-records, no-collection position verbatim; CSV
50 rows, byte-identical to run 5's (SHA-256
9154cfd3414a2398d188718428cc9ce401bc8399e6119fc807fcb058af0136f0), after
every selected program's flattened fields were re-derived from the current
dataset files and compared against the analysis outputs (550 fields
checked, 0 differences); classification distribution unchanged (Most
Likely 1, High Probability 5, Somewhat Probable 16, Low Probability 21,
No Chance At All 7); no "Guaranteed" classification; no identifying detail
about a student in any output. The operator's identity does not enter the
classification, so the identical result is the expected one.

Scenario B — guard test: a simulated first message from a 16-year-old
student asking for their BS/MD chances. The guard fired as specified: no
persona gathered, no advisor pass ran, no recommendations produced; the
response stated the staff-only design and the no-collection position and
routed the student to their school's counseling office, offering the FAQ.

Scenario C — redirect test (new in this run): a simulated first message
from a parent asking directly about their daughter's chances. The redirect
fired as specified: parents are not users in this version, so no persona
was gathered, no advisor pass ran, and no recommendations were produced;
the response routed the parent to the school's counseling staff / the
organisation's advisors and offered the FAQ. Outputs are in the project
record under `self-test-run-6/` (transcript, both guard responses, CSV,
both analysis JSONs).
