# PremedPilot

[Download the latest skill zip](https://github.com/vinurajd/premedpilot/releases/latest) · MIT licensed · free

An AI-powered **BS/MD & pre-med pathway advisor** for the staff of an organisation — school counseling departments, school districts, college-counseling practices, and nonprofit college-access organisations — packaged as a portable agent skill. Staff use it in their professional capacity on the organisation's own advisee caseload records, describing a case from those records in category form in conversation; that context is used only within that conversation. The student is the subject of each consultation, never its user, and neither are parents or guardians — PremedPilot has no individual users of any kind. It collects no data from children and nothing at all: it has no server, database, or analytics, stores and transmits nothing, and never asks for a student's name, school, address, date of birth, or any document or ID number.

PremedPilot is a copilot for initial direction, not a school counselor or admissions consultant and not a replacement for one. It gives a staff professional a sourced, structured starting list and a realistic read on competitiveness, to be reviewed within the organisation's advising process before any application decision. No classification is a promise of admission, and each program's own published requirements are the final authority.

A three-role advising system (Compass → Scholar + Pathfinder) builds a student persona, matches it against bundled datasets of BS/MD combined programs and strong undergraduate pre-med pathways, classifies every recommendation on a calibrated five-level scale (Most Likely / High Probability / Somewhat Probable / Low Probability / No Chance At All) with commentary on what would move it up one level, and delivers one collated CSV with a counselor's summary.

The skill is a single `SKILL.md` folder, the open Agent Skills standard, so the same package installs in Claude Code, Gemini CLI, Muse, and other compatible hosts. The skill began as an opencode three-agent build; its full three-agent instructions are preserved in `skills/premedpilot/references/agent-instructions.md`.

## Install

### Claude Code

```
/plugin marketplace add vinurajd/premedpilot
/plugin install premedpilot@vinurajd-skills
```

### Muse

Ask your Muse: "Install the PremedPilot skill from the latest release of vinurajd/premedpilot on GitHub." Your Muse downloads the skill zip from the repository's Releases page and places the `premedpilot` folder in your custom skills. After that, dataset updates arrive automatically through the skill's built-in update check.

### Gemini CLI

```bash
gemini skills install https://github.com/vinurajd/premedpilot.git --path skills/premedpilot --consent
```

Or copy `skills/premedpilot/` into `~/.gemini/skills/` or `~/.agents/skills/`.

### Muse (manual)

Copy `skills/premedpilot/` into `~/workspace/custom-skills/`.

### Any other SKILL.md host

Copy `skills/premedpilot/` into the host's skills directory (for example `~/.claude/skills/` for direct Claude Code use without the plugin).

## Use

Start with a full consultation:

> Follow the instructions and help me find the right medical college for a student persona

Then ask direct questions once the persona is built:

> I'm a counselor with a junior advisee in Ohio — 3.9 UW GPA, a 1460 SAT, and two years of hospital volunteering. What are their best BS/MD options?

> Their SAT is 1520. How does that change their chances at Brown PLME and Case Western PPSP?

> Compare this advisee's fit at UT Austin vs Texas A&M for pre-med

Questions about how it works, what the classifications mean, or how current the data is? See the [FAQ](skills/premedpilot/FAQ.md), which also ships inside the skill folder itself.

## What's inside

```
├── .claude-plugin/
│   ├── marketplace.json   # makes this repo a Claude Code marketplace
│   └── plugin.json        # the plugin manifest
├── marketplace.json       # same catalog, at the root for hosts that read it there
└── skills/
    └── premedpilot/
        ├── SKILL.md                          # the skill (all hosts)
        ├── FAQ.md                            # usage help, also presented on PremedPilot --help
        └── references/
            ├── dataset_bsmd_programs.json    # BS/MD programs, part 1 (39 of 78; split for the 256 KiB directory inspection limit)
            ├── dataset_bsmd_programs_part2.json  # BS/MD programs, part 2 (39 of 78)
            ├── dataset_premed_pathways.json  # pre-med pathways (25 in this snapshot)
            ├── knowledge-manifest.json       # published dataset versions and SHA-256 hashes
            └── agent-instructions.md         # original three-agent instructions, verbatim
```

## Knowledge updates

The two datasets are maintained in this repository, and installed copies of the skill pull updates from here. Each refresh is also published as a GitHub Release carrying a downloadable skill zip; those release downloads are the counted install channel, so please take the zip from Releases rather than cloning when you only want the skill. At most once a week, the skill checks `references/knowledge-manifest.json` here, verifies each changed dataset against its published SHA-256 hash and the schema, and swaps it in, keeping the previous file as a backup. The skill ships no code: the agent performs the check from the procedure written in the SKILL.md, and a host that cannot fetch or write files simply works from the bundled data. Offline, the bundled data is used and its date is stated to the operator. Maintainers refresh the data once per admissions cycle under the protocol in the SKILL.md, and regenerate the manifest after every change.

## Data

- **BS/MD programs**: AAMC 2025–2026 Official Guide to BS/MD Programs, Bridge2MD, Archimedes Advising, official program websites.
- **Pre-med pathways**: institutional data, College Scorecard, IPEDS, university Common Data Sets.
- **Tuition and residency**: Texas Higher Education Coordinating Board (SB 1528), individual university bursar pages.

The bundled datasets are a snapshot from one admissions cycle. Figures change yearly; the skill verifies a stale or missing figure against the program's official page before relying on it, labels estimates as estimates, and never fabricates a number.

## Testing

The 1.1.0 self-tests — static package verification and two full functional consultation runs on a synthetic persona, covering the copilot disclosures, the classification scale, and data minimisation — are documented in [SELF-TEST-REPORT.md](SELF-TEST-REPORT.md).

## License

MIT — see `LICENSE`.
