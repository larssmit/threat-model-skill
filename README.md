# threat-model skill

Derives a threat model from source code, git history, and optionally past vulnerability reports. Writes a structured `THREAT_MODEL.md` to the target directory.

**Static analysis only** — the skill reads code, never builds or executes it.

## What it produces

`THREAT_MODEL.md` with eight sections:

1. System context
2. Assets (sensitivity-rated)
3. Entry points & trust boundaries
4. Threats table (actor, surface, asset, impact, likelihood, status, controls, evidence)
5. Deprioritised threats and why
6. Open questions
7. Provenance
8. Recommended class-level mitigations

The threats table is the output that matters. Each row survives a patch: "Code execution via untrusted input parsing" stays in the model after the specific CVE is fixed.

---

## Installation

### Claude Code

Copy the three skill files into a `threat-model` directory under your Claude Code skills folder.

**Global (available in every project):**

```bash
mkdir -p ~/.claude/skills/threat-model
cp SKILL.md schema.md bootstrap.md ~/.claude/skills/threat-model/
```

**Project-level (checked into the repo):**

```bash
mkdir -p .claude/skills/threat-model
cp SKILL.md schema.md bootstrap.md .claude/skills/threat-model/
```

Restart Claude Code (or open a new session) after adding the files.

### Codex CLI

Codex CLI picks up custom agent instructions from a markdown file in `~/.codex/agents/`. Create the file and paste in the skill content:

```bash
mkdir -p ~/.codex/agents
cat SKILL.md bootstrap.md schema.md > ~/.codex/agents/threat-model.md
```

Then invoke it in a Codex session:

```
/agent threat-model <target-dir>
```

If your version of Codex does not support the `/agent` command, copy the contents of `SKILL.md` and `bootstrap.md` into your session as a user message before describing the target.

### OpenCode

OpenCode loads agent definitions from `~/.config/opencode/agents/`. Create the directory and copy the files:

```bash
mkdir -p ~/.config/opencode/agents/threat-model
cp SKILL.md schema.md bootstrap.md ~/.config/opencode/agents/threat-model/
```

Select the agent from the OpenCode agent picker, or invoke it by name:

```
/threat-model <target-dir>
```

If your version of OpenCode does not discover skills automatically, append the contents of `SKILL.md` and `bootstrap.md` to your `~/.config/opencode/instructions.md` file instead.

---

## Usage

### Basic

```
/threat-model <target-dir>
```

Point at any local checkout. The skill reads the source tree, git log, and project docs, then writes `<target-dir>/THREAT_MODEL.md`.

### With a vulnerability file

```
/threat-model <target-dir> --vulns <path>
```

`--vulns` accepts any of:

- Newline-separated CVE IDs
- CSV with columns `id,title,component,description`
- Markdown pentest report
- JSON array with at least `id` and `description` keys

Known vulnerabilities are used as evidence to raise likelihood scores and seed the threat clusters. The skill still runs without them.

### Examples

```
/threat-model ~/src/my-api
/threat-model ./backend --vulns ./pentest-report.md
/threat-model /repos/parser-lib --vulns cves.csv
```

---

## Output location

The file is always written to `<target-dir>/THREAT_MODEL.md`. After writing, the skill reports:

- Path to the file
- Top 5 threats by impact × likelihood
- Count of threats with evidence vs without (confirms gap-fill ran)
- Candidate sibling locations for further investigation
- Top 3 recommended mitigations
- Open questions the code could not answer

---

## Skill files

| file | purpose |
|---|---|
| `SKILL.md` | Skill metadata, safety preamble, and output contract |
| `bootstrap.md` | Five-stage analysis method (research → synthesise → generalise → gap-fill → emit) |
| `schema.md` | `THREAT_MODEL.md` format contract and scoring guide |
