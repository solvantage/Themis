# Themis — guardrails as code for work done by AI agents

> Design 0.2 — 2026-11-19. Status: **built**: the engine, the core, both packs and the Node
> wrapper. What was designed and is not built is listed in section 18. `themis describe` lists
> every rule that exists, and whether it is proven. What is released is in [RELEASES.md](RELEASES.md); how a
> release is made is in [docs/publishing.md](docs/publishing.md).

**In one line:** Themis makes a repository checkable by a machine. Every number has a receipt,
every piece of work follows one sealed path, and every guard is proven able to say no.

Themis is a generic core. A field, such as trading research or marketing content, plugs in as a
**pack**. A project plugs in as a **manifest**: configuration, never code inside Themis.

Themis is the Greek Titaness of law and good order. She holds the scales: the evidence decides,
not the speaker.

| Document | Holds |
| --- | --- |
| This file | The core: laws, primitives, core rules, proofs, interfaces, adoption |
| [docs/extending.md](docs/extending.md) | How to write a pack, wrap an existing check, and set parameters |
| [docs/packs/trading.md](docs/packs/trading.md) | The trading pack |
| [docs/packs/marketing.md](docs/packs/marketing.md) | The marketing content pack |
| [docs/publishing.md](docs/publishing.md) | How a release is made and installed |
| [RELEASES.md](RELEASES.md) | The releases so far. Written by the pipeline from its receipts |

## 1. Why this exists

Two lessons, learned in different projects, are the whole reason.

**A rule written only in a prompt gets broken.** Each row is a real incident from a project that
used AI agents. Each was fixed the same way: the rule became code.

| Field | What went wrong | The fix that worked |
| --- | --- | --- |
| Trading research | A gate reported a strong pass. Nearly half its simulated fills were at prices that never traded. | A check on every fill |
| Trading research | Three agents looked at sealed data. Their prompts never mentioned the seal. | The seal moved from prose into code |
| Trading research | A study stopped reproducing its own numbers. A day was lost and the cause is still unproven. | A fingerprint beside every result |
| Strategy tuning | Two settings passed both test windows, then lost on unseen data. | A replay on every untouched year |
| Marketing content | An approval button pressed by mistake started a paid job. | A confirm step before any spend |
| Marketing content | A generated clip showed a result the advertising rules forbid. | A frame check on every shot |

Every one of those projects built its fix alone. The next project starts from zero, and its
agents start with no guard at all.

**A green check and a blind check look the same.** A check that has only ever passed has not
shown it can fail. The answer is to plant a controlled violation, run the same check, and require
the *named* rule to catch it. The vocabulary for this is small: a Gate groups Rules, a Check
evaluates them, a Proof plants the violation, and there are three verdicts: PASS, FAIL and
REFUSE.

Themis packages both lessons. The method becomes a set of rules. The proof model makes the rules
trustworthy. Any project installs it and is held to the same standard as every other project in
its field.

### Goal

- One standard for each field, enforced by code, identical in every project of that field.
- An agent cannot state a number, a decision or a "tests pass" that a machine cannot check.
- A project adopts by writing a manifest. No project needs a change to Themis.

### Not a goal

- Themis is not a backtest engine, a data pipeline, a content tool or an agent framework.
- Themis does not say the work is good. Section 18 states this limit in full.

## 2. Decisions

| Decision | Chosen | Why | The road not taken |
| --- | --- | --- | --- |
| Name | **Themis** | Law, order and the scales. Fits "one standard" and "evidence decides". | Horkos (oath), Aletheia (truth), Ananke (necessity) |
| Language | **Python, standard library only**; a thin Node wrapper | The rules read files and git, so they work on a repository in any language. The packs' statistics are written out by hand, so installing Themis pulls in nothing else. | npm-first would shell out to Python for every statistic |
| Format of truth | **Small structured record files; markdown pages are generated views** | Hand-numbered tables collide and drift | Keep hand-written tables, parse them strictly |
| Distribution | **`themis-guardrails`, published to a local index** | `themis` is taken on PyPI and npm; `themis-guardrails` was free on both on 2026-11-16. A local package that shares a public name can be installed from the public index by mistake. The import and the command stay `themis`. | A private git URL; a public release later |
| Shape | **Core, packs, manifest** (section 4) | The laws are about claims and evidence, not about any field | One package per field |

## 3. The eight laws

Every rule in Themis, in the core or in a pack, is an instance of one of these.

| # | Law | In practice |
| --- | --- | --- |
| 1 | A rule is code, or it is not a rule. | Each rule has an id, a check and a proof. Prose is a generated view of the rules. |
| 2 | No number without a receipt. | A quoted number resolves to a record written by a tool, or it is flagged. |
| 3 | The numbers issue the decision, never the agent. | A decision record is written by a gate function. A hand-written one fails. |
| 4 | Three verdicts. Unknown is never a pass. | PASS, FAIL, REFUSE. Too little evidence returns "defer", not "no". |
| 5 | Order is evidence. | Log before doing. Seal before results. Grant before the action. Checked from git history. |
| 6 | Every guard is proven able to say no. | Each rule ships a planted violation. The named rule must be the one that fails. |
| 7 | One home per fact. | One record per fact. Every other mention is a pointer or a generated view. |
| 8 | Written for a newcomer. | Reports explain themselves. Terms are expanded where they first appear. |

## 4. Three layers

```text
 project    themis.toml          paths, parameters, rule levels, existing checks
            ─────────────────────────────────────────────────────────────────────
 pack       trading, marketing   kinds of work, records, field rules, gates, adapters, reports
            ─────────────────────────────────────────────────────────────────────
 core       themis               primitives, rule engine, proofs, reporters, agent hooks
```

Two rules keep the layers honest:

- **The core names no field and no project.**
- **A pack names no project.**

The second half of each rule is enforced. `tests/test_neutral.py` fails when any file in this
repository names an outside project. It holds those names only as hashes, so the test does not
name them either.

Where does a thing belong? One table decides.

| If it is… | It lives in | Example |
| --- | --- | --- |
| True in every field | The core | A quoted number must cite a receipt |
| True in one field | A pack | A simulated fill must be a price that traded |
| True in one project | That project's manifest | The test command; a freshness window; a budget; a path |
| A check the project already has | The manifest, as an **external check** | A validator script; a test file; a linter |
| New logic only one project needs | A **local pack** inside that project | A rule about that project's own data |

Nothing in the last three rows ever requires a change to Themis. Section 14 and
[docs/extending.md](docs/extending.md) describe how each is done.

Themis keeps two kinds of verdict apart:

| Kind | Question | Who answers |
| --- | --- | --- |
| **Check verdict** | Did this repository follow the standard? | Themis rules |
| **Work verdict** | Does the evidence support this claim about the work? | A gate function supplied by the pack, from the work's own records |

## 5. The primitives

The core is thirteen ideas. A pack gives them a vocabulary; a project gives them parameters.

| Primitive | What the core does | What a pack or project supplies |
| --- | --- | --- |
| Record | Validates small structured files against a schema; gives each a collision-free id | The schemas and where the files live |
| View | Regenerates a markdown page from records and fails on a difference | Which pages are views |
| Order | Checks from git history that one thing reached the main line before another | Which thing is the seal and which is the result |
| Ledger | Checks every unit of work has a record made before its result | What counts as a unit of work |
| Receipt | Stores a tool's proof that something ran, on which exact tree, with what outcome | Which commands write receipts |
| Claim | Checks a quoted number or fact against the record it cites | Which documents are governed |
| Decision | Calls a gate function on the work's records; checks the stored decision equals its answer | The gate function and its thresholds |
| Grant | Holds the owner's yes to one irreversible action as a single-use file | Which actions are irreversible |
| Attestation | Records who judged a thing that needs eyes, and the hash of what they judged | Which checks need eyes, and who the judge is |
| Scope | Checks each role changed only what it may | The roles, their paths and their denied tools |
| Proof | Plants a fault in a copy and requires the named rule to fail | The plants |
| External check | Runs any command as a rule and maps its exit code to a verdict | The command |
| Config | Validates the manifest, locks its hash, and refuses a change that weakens it without the owner's grant | The values |

## 6. Records — one home per fact

A record is a small file with a fixed schema. Its id comes from the date and a slug, never from a
hand-typed running number, so two parallel branches cannot take the same id.

The core defines six record kinds. Packs add their own on the same engine.

| Core record | Holds |
| --- | --- |
| Receipt | Proof that a command ran on an exact tree, with its counts and outcome |
| Grant | The owner's yes to one named action, used once; for money, a ceiling |
| Attestation | Who judged a thing, when, and the hash of what they judged |
| Decision | A gate's answer, its level, the gate's id and version, and the date |
| Issue | A known trap, and the test that now enforces it |
| Finding | An audit finding, its status, the decision taken and what would reopen it |

**Views.** A page people read, such as a ledger table or a verdict matrix, is written by
`themis render`. A rule regenerates it and fails on any difference. People read markdown;
machines read records; the two cannot drift.

**A decision is dated.** A decision travels with its number, the version of the method that
produced it, and its date. When the method later changes in a way that could flip it, every
citation of the old decision must be marked provisional.

**History is never rewritten.** A rule can bind from a date, set with `since`. Work older than
that date is left as it was written. Every rule that inspects units of work reads the date the
same way (`Context.predates`, `Context.bound`): a unit, a seal or a record that reached the main
line in a commit dated before `since` is not held to the rule; one begun on or after it is.

## 7. The lifecycle — one shape, named by the pack

Every piece of work follows the same seven steps. The pack gives the steps their names and says
what each must produce.

```text
 1 log ─► 2 seal ─► 3 do ─► 4 check ─► 5 decide ─► 6 report ─► 7 hand off
```

| Step | Core command | The core refuses when | Trading calls it | Marketing calls it |
| --- | --- | --- | --- | --- |
| 1 Log | `themis new` | A ledger record of that name already exists | A trial | An item |
| 2 Seal | None: the plan is merged on its own | The plan lacks a field its kind requires (a pack rule) | Pre-registration | The brief |
| 3 Do | `themis run <unit> -- <command>` | The seal is not on the main line; the tree is dirty | A study run; in a forward run, each week's run, which writes its weekly record | Making pictures and clips |
| 4 Check | `themis attest`, `themis check` | A row is ticked by someone who is not its judge | An independent audit; a forward run has none | A frame check; a second reader |
| 5 Decide | `themis decide` | The evidence is too little to decide | A verdict; in a forward run, one each week: pass, stop, look-closer or defer | Lead, keep or retire |
| 6 Report | `themis report` | A required part of the report was not produced | A scorecard; a forward run has none | A loop report |
| 7 Hand off | `themis checkpoint` | A stated fact has no receipt | The checkpoint | The checkpoint |

The commands are a convenience. **The rules are the law.** `themis check` reads git history and
the files, so work that skipped the commands is still caught.

Inside the work, a pack's own library guards what the commands cannot. The trading pack's
`data.window` hands over a sealed window's dates only with an unused grant, and writes the look
down first. There is no general library for the inside of a run: what a run writes is held by the
rules afterwards.

## 8. The core rule catalogue

Fifty-seven rules in eighteen gates. Every rule returns PASS, FAIL or REFUSE. **REFUSE is the
answer whenever the evidence is missing, unreadable or empty.** A gate that inspected nothing
never passes.

Each rule can be `off`, `warn` or `enforce`, and can bind from a date. Every rule starts at
`warn`: it runs and is shown, and cannot fail the run. A rule that lacks a setting it needs says
**not configured** and does not run. `themis describe` counts every rule that is off, not
configured or unproven, so silence is never mistaken for a pass. It runs each rule to learn that,
since a rule may need a table only its run reads, so `describe` and `describe --status` count
the same.

A pack adds its own gates beside these. Packs never weaken a core rule. The full catalogue, the
core's rules and every pack's in one place, with each rule's gate, promise, level and proof
count, is written from the rules themselves by `themis describe --markdown`, so it is never out
of date. The pages written by hand are held to the code by `tests/test_docs.py`: each rule's row
and promise here and on its pack's page, the counts here, in the README and at the top of each
pack page, each pack's kinds, gate functions and parameters, the fields each kind's seal must
state, the keys of the trading pack's weekly record, each trading rule's incident, the rules its
standard holds, each gate's calibration row and its `--gate` name, and every command `themis
--help` lists in section 15.

### Gate: order — things happen in the declared order

| Rule | The promise | Supplied by the pack or project |
| --- | --- | --- |
| `order/logged-first` | A unit of work has its ledger record before its first result. | What a unit of work is |
| `order/sealed-first` | A seal reaches the main line in an earlier merge than any result that rests on it. | Which file is the seal, which files are results |
| `order/unchanged` | A sealed file changes only through an amendment record. | Which changes loosen the plan |

### Gate: ledger — every attempt is counted

| Rule | The promise | Supplied by the pack or project |
| --- | --- | --- |
| `ledger/complete` | No result exists without a ledger record, and every ledger record ends with a result or a stated reason. | Where results live |
| `ledger/count-used` | A decision that depends on how many attempts were made uses the ledger's own count. | Which decisions depend on the count |

### Gate: decision — the numbers decide

| Rule | The promise | Supplied by the pack or project |
| --- | --- | --- |
| `decision/issued-by-gate` | The stored decision equals what the gate returns on the work's records. | The gate function |
| `decision/enough-evidence` | A negative decision states that the evidence was enough, and is otherwise recorded as a refusal. | What "enough" means |
| `decision/calibrated` | The gate holds a receipt showing it says no to noise and yes to a planted effect. | The noise and the planted case |

### Gate: claims — no number without a receipt

| Rule | The promise | Supplied by the pack or project |
| --- | --- | --- |
| `claims/receipt` | Each number in a governed document cites a record, and matches it. | Which documents and sections are governed |
| `claims/fresh` | The cited record still verifies against its fingerprint. | — |
| `claims/dated` | A cited decision carries its date and method version, and one that a later method change could flip is marked provisional. | Which method changes can flip which decisions |
| `claims/links` | Every link and every cited record resolves. | — |

### Gate: suite — "tests pass" is a receipt, not a sentence

| Rule | The promise | Supplied by the pack or project |
| --- | --- | --- |
| `suite/receipt-for-tree` | The exact tree holds a receipt of a full, passing test run. | The suite command |
| `suite/declared-skips` | Every skipped test is declared with a reason and an end condition. | The declared skips |
| `suite/attack-files` | Each guarded module has an attack file that plants faults in it. | Which modules are guarded |

### Gate: grant — the owner's yes is a file

| Rule | The promise | Supplied by the pack or project |
| --- | --- | --- |
| `grant/required` | An action declared irreversible runs only with a grant that names it and its target. | Which actions are irreversible |
| `grant/single-use` | A grant is spent by one action and cannot be used again. | — |
| `grant/ceiling` | An action that spends stays under the ceiling its grant names. | The unit: money, credits, looks |

### Gate: attest — a check that needs eyes names who looked

| Rule | The promise | Supplied by the pack or project |
| --- | --- | --- |
| `attest/by-judge` | A row is ticked only by the judge it names. | The judge of each row |
| `attest/bound` | An attestation names the hash of what was judged, and a file that changed since then is refused. | — |
| `attest/independent` | A second reader is not the author and was not given the author's own work. | What independence means |

### Gate: scope — each role stays in its lane

| Rule | The promise | Supplied by the pack or project |
| --- | --- | --- |
| `scope/paths` | A role's pull request changes only the paths that role may change. | The roles and their paths |
| `scope/no-self-approval` | No agent merges into the main line. | — |
| `scope/rules-current` | A run records the hash of the rules it read, and a run on a stale copy is refused. | Which files are the rules |
| `scope/capabilities` | Tools denied to agents stay denied in the host's settings. | The denied tools |

### Gate: report — a result a newcomer can read

| Rule | The promise | Supplied by the pack or project |
| --- | --- | --- |
| `report/exists` | Finished work has the report its kind requires. | What the report contains |
| `report/generated` | The report is rebuilt from the work's records and matches. | The report builder |
| `report/readable` | Each chart has a box that says how to read it, and each abbreviation is expanded where it first appears. | The glossary |

### Gate: handoff — the checkpoint is true and short

| Rule | The promise | Supplied by the pack or project |
| --- | --- | --- |
| `checkpoint/shape` | The headline and each dated entry stay within their caps. | The caps |
| `checkpoint/git-true` | The commit named in the headline exists and is on the main line. | — |
| `checkpoint/suite-receipt` | The suite count cites a receipt for that commit, or is labelled unverified. | — |
| `checkpoint/pointers` | Each standing trap and each closed decision points at its home record. | — |

### Gate: timeline — the plan's dates and states are read, not trusted

| Rule | The promise | Supplied by the pack or project |
| --- | --- | --- |
| `timeline/shape` | Each row has a start, a state from the project's list, a person and a plan, and no two rows share a number. | The page, its heading and the states |
| `timeline/state-cited` | A row whose state claims a result cites the record that state requires, and the record is on the main line. | What each state cites |
| `timeline/not-stale` | No row is still unstarted after its start date. | Which states are unstarted; the day of grace |
| `timeline/waits-resolve` | A stopped row names what restarts it, and each row it waits on exists, is not finished and is not paused. | Which states wait, stop or are finished |
| `timeline/plans-listed` | Every open plan is linked from a row. | Where open plans live, and those closed in place |
| `timeline/plans-finished` | An open plan has at least one row that is not finished. | The same as `plans-listed` |

The timeline is one table written by hand: the first under one heading of one page whose header
names When, Task, Status, Who and Plan. `[timeline]` names the page, the heading and the
project's states; `themis.timeline` reads it. Only the head of a cell is read. When holds a day
with its year (a weekday, when written, is that day's), a month, a span of months, or `After 1,
2`; `~` reads a day as its month. Task holds its number first; Status a state in bold, and a
started state then its day. A state is `started` (the default) or not, `finished` or not; it
`names` the `rows` a wait is on, or what restarts it, `until`; and it `cites` what its row must
cite: `pr` for a bare `#12`, or path patterns. A new `[timeline]` table is a tightening. A state
added to it later is a weakening, and so is any change inside a state but its first setting.

A bare `#12` is a pull request of this repository, merged when a commit the main line reaches is
`Merge pull request #12`, or a first-parent commit of the main line ends `(#12)`, as a squash
merge does; another repository's is written as a link and kept apart. A cited path must be in the
main line's tree, as a file or a folder that holds one. A day, a month or a span
is stale once its last day is more than `grace_days` (1) behind; `today` fixes the day for a
proof. A wait is a state's `on` rows, a stopped state's `until` rows, and an unstarted row's
`After` rows. `plans-listed` reads every link in a row, against the files its `plans` patterns
match, less its `closed` list. `plans-finished` reads the same files the other way: a plan every
row of which is finished (Done, Decided, Built) has left the open plans, so the open list keeps
saying what is open; a plan no row links is `plans-listed`'s to name.

The one timeline rule that reads a trading record is the trading pack's: `live/money-gated` holds
a row that commits money to the Gate column and to its forward run's weekly decisions
([docs/packs/trading.md](docs/packs/trading.md)).

### Gate: registry — past lessons stay findable

| Rule | The promise | Supplied by the pack or project |
| --- | --- | --- |
| `registry/indexed` | Every unit of work appears in the index. | Where work lives |
| `registry/closed-says-why` | A closed finding states its decision, and a finding left unfixed names what would reopen it. | — |
| `registry/graduated` | An issue marked enforced names a test that exists. | — |

### Gate: agents — the agent's own guards are in place

| Rule | The promise | Supplied by the pack or project |
| --- | --- | --- |
| `agents/hooks-installed` | The shipped hooks are present in the host's settings, and the git hooks run Themis when the project declares them. | The host, or the git hooks folder |
| `agents/instructions-generated` | The rules section of the agent instructions equals what the rules produce. | The instructions file |

### Gate: views — a generated page is never typed

| Rule | The promise | Supplied by the pack or project |
| --- | --- | --- |
| `views/current` | Each generated page equals what its records produce. | Which pages hold a generated block |
| `views/untouched` | A page stamped by its generator still hashes to the hash in its stamp. | Which pages may carry a stamp |

`views/untouched` is for pages a clone cannot rebuild, because their generator reads data that is
not in the repository. The generator writes a stamp on a line of its own, such as
`<!-- generated by scripts/costs.py --doc · sha256:… -->` (`themis.gates.views.stamp` writes one).
The hash is the SHA-256, in lower-case hex, of the page's UTF-8 text with each CRLF or lone CR
turned into LF and the stamp's own line taken out. A stamp inside fenced code is a quotation, not
a stamp. A page in scope with no stamp is the project's own, unless it carried one on the main
line: a stamp taken out is the hand edit the rule is for.

### Gate: layout — the repository is shaped the way the project says

| Rule | The promise | Supplied by the pack or project |
| --- | --- | --- |
| `layout/required-files` | Each folder of a declared kind holds the files its kind requires. | Each kind's folder pattern and the files it needs |
| `layout/known-folders` | Every top-level folder is one the project names. | The top-level folders, as names or patterns |
| `layout/retired-names` | No file holds a retired name, in its text or its path, but on a line allowed exactly. | The retired names, and each allowed line |
| `layout/no-ignored-citations` | No page links or cites a path git ignores, unless a tracked index the project names lists it. | The pages, and the index |

A kind is a table of `folders` (a pattern) and `files` (patterns inside each folder); a new kind,
or a new file in a kind, is a tightening. A top-level folder is one that holds a file git does not
ignore, so a cache or a build folder is never read; one more name under `folders` is a weakening,
and a name that holds no file is refused, so the list stays the project's map. Retired names are matched in any case, and the manifest
that holds them is never read; an allowance names a file and the whole text of one line, and
covers that line once. A page cites a path through a link, or a code span in prose that holds a
path with a folder in it; a path is listed when the index cites it, or a folder that holds it.

### Gate: docs — a page renders as it was written

| Rule | The promise | Supplied by the pack or project |
| --- | --- | --- |
| `docs/no-bare-dollar-pairs` | No line of Markdown prose holds two or more bare dollar signs, which a renderer pairs into math. | Which pages it reads |

Prose is told from code and HTML as CommonMark says: a fence closes only on its own character, at
least as long; indented code starts where no paragraph or list goes on; an HTML block starts under
one of the seven start conditions. Code spans, link targets, inline tags and `\$` are not bare.
The reader is `themis.markdown`, which a pack rule can build on.

### Gate: external — the project's own checks, held to the same laws

| Rule | The promise | Supplied by the pack or project |
| --- | --- | --- |
| `external/declared` | Each declared command can be started, and no exit code is both a pass and a fail. | The command and the mapping |
| `external/proven` | Each external check has a plant that makes it fail and an honest case it passes. | The plant |

### Gate: config — the configuration cannot be quietly weakened

| Rule | The promise | Supplied by the pack or project |
| --- | --- | --- |
| `config/valid` | The manifest matches its schema. An unknown key, a wrong type or an unknown rule id is refused, never defaulted. | — |
| `config/locked` | A lock file holds the hash of the effective configuration. A manifest that differs from its lock fails. | — |
| `config/no-silent-weakening` | A change that weakens the configuration reaches the main line only with the owner's grant and a written reason. | Each parameter's stricter direction |
| `config/protected` | The manifest, the lock, the local pack, the hook settings, the grants and the receipts are changed by no agent role. | Extra protected paths |
| `config/standard-floor` | A value below the declared standard's floor is listed, and fails when the project sets strict. | The standard |

## 9. Receipts and claims — how hallucination is closed off

An agent hallucinates when it can type a number or a status that nothing checks. Themis removes
the typing.

**Receipts.** A receipt is a small JSON file written by a tool, never by hand. It says what ran,
on which exact tree, and what came out.

| Receipt | Written by | Makes this sentence checkable |
| --- | --- | --- |
| Suite | The pytest plugin, at the end of every run | "The suite passes on this commit" |
| Run | `themis run` | "This work ran after its seal, on a clean tree" |
| Calibration | `themis calibrate` | "This gate says no to noise and yes to a planted effect" |
| Action | The guarded code, through `grants.record_action` | "This action ran on the owner's grant" |
| Spend | The project's own code, for each paid job | "This job cost this much" |

A rule then asks for the receipt: `suite/receipt-for-tree` for the suite, `grant/required` for an
action. Nothing re-runs a long suite to check a sentence about it.

**Claims.** In a governed document a number is followed by an invisible tag that names its
record:

```markdown
The half-size stop gave an uplift of **+3.7 pp**<!--t:open-drive#uplift_half_stop-->.
```

`claims/receipt` reads the number, looks up the metric in that work's records, and compares at
the precision shown. A number with no tag fails. A tag whose record is missing is a REFUSE.

The agent does not type the number at all. `themis cite open-drive uplift_half_stop` prints the
formatted number with its tag, ready to paste. A tag names a unit by its folder name, or by its
whole path (`<!--t:setups/a/tune#uplift-->`) when units share that folder name; only a tag that
uses a shared name fails. Whole tables are generated blocks between
`<!-- themis:begin NAME -->` and `<!-- themis:end NAME -->` markers, written by `themis render`.

Two more tags point at records: `<!--d:WORK-->` at a decision, and `<!--r:KIND/NAME-->` at a
receipt. A pack may register a tag of its own, as the marketing pack does for a cost.

**Scope.** Which documents are governed, and which of their sections, is the project's choice:
`governed` and `sections` on the claims rules. Dates, times, record ids and pull-request numbers
are exempt.

**Risk.** This is the rule most likely to raise false alarms. It ships at `warn`. It moves to
`enforce` in a project only after its false-alarm rate has been measured on that project's own
documents. Themis must be calibrated before it is trusted, like any other gate.

## 10. Grants and attestations

Some actions happen once and cannot be taken back: a look at sealed data, money spent, something
published. For these, three common ways of asking permission have each failed.

| How permission is usually given | Why it fails |
| --- | --- |
| A flag typed in code | Any value that counts as true opens it, and nothing asks the owner |
| An environment variable in the shell | An agent can type it |
| A button in a chat tool | It can be pressed by mistake |

A **grant** replaces all three.

| Step | What happens |
| --- | --- |
| 1 | The owner runs `themis grant <action> <target>`, with a ceiling when the action spends. |
| 2 | The shipped hook stops every `themis grant` command for the owner's click. An exact command name is easy to match and easy to attack-test. |
| 3 | The command writes a grant file under `grants/`. It is committed, so it is visible in review. |
| 4 | The guarded code checks that the grant is for this action and target and is unused, then writes an action receipt that names it. `themis act <action> <target> -- <command>` does this for any command: it spends the grant, writes the receipt and only then runs the command. |
| 5 | `grant/required` compares the receipts with the grants. A guarded action with no grant fails. `grant/single-use` fails a grant named by two actions. |

There is no value an agent can type to open a guarded action. It needs a file that only an
approved command creates. Which actions are guarded is a pack's or a project's choice. A project
that states its own `guarded` list replaces the pack's, so it keeps the pack's actions in it.

A delete or a spend that runs inside a script is out of a hook's sight. `themis act` gives the
command it runs a token in `THEMIS_ACT_TOKEN`; the script calls `themis act --verify <action>
<target>` first and stops on anything but exit 0. The token is good only while its act runs, for
its own action and target, and its receipt holds only its hash. A pack may write records of its
own for an action before the command starts: the trading pack writes the look a sealed window's
rules count.

An **attestation** is the grant's quieter sibling. Some checks need eyes: does the footage look
right, did a separate reader agree, did the owner sign the plan. Each such row names its judge.
The attestation, written by `themis attest`, records the judge, who judged, and the hash of
the file they judged. A row is ticked only by an attestation made as its judge, and an
attestation whose file has since changed is a REFUSE. The hook stops `themis attest --judge
owner` for the owner's click, so an agent cannot attest as the owner. Themis reads the judge an
attestation names; it cannot see who really looked.

## 11. The checkpoint

`themis checkpoint` writes the parts that are facts. The agent writes only the two parts that
are judgment.

```markdown
**Last updated:** 2026-11-16 15:20 local (08:20 UTC). `main` at `a1b2c3d4` (#42).   ← generated
**Suite:** 1,204 pass / 3 skip<!--r:suite/a1b2c3d4-->.                         ← from the receipt
**Changed:** <one line, written by the agent>
**Next:** <one line, written by the agent>
```

When the tree has no suite receipt, the second line says so: `unverified — no receipt for this
tree`. Below the headline sit dated entries, the standing traps and the closed decisions. The
handoff rules hold their length, the commit the headline names, the suite count, and that each
trap and decision points at its home record.

## 12. Proofs — every rule can fail

`themis prove` plants a fault for every rule, in a way that is aware of git.

| Proof | How it works | What it shows |
| --- | --- | --- |
| **Worlds** | Each rule ships small git repositories built from scratch in a temporary folder, with the answer worked out by hand. Honest histories must pass. Broken ones must breach the named rule. | The rule's logic can say no, with no false alarm |
| **External checks** | The project's own plant is applied in a clone (the tracked files and the untracked ones git does not ignore; staged, when the plant says `stage = true`), and the wrapped command must fail with the expected message. | The project's existing check can say no |
| **Hooks** | Each shipped hook has a table of commands that must be stopped and commands that must pass, plus planted bugs in the hook's own pattern. | The agent's guards work |
| **Configuration** | In a world, a rule is switched off with no grant, and `config/no-silent-weakening` must fail. | The guard cannot be turned off quietly |

Three rules for proofs:

- **Strict.** A proof passes only when the rule it names fails. An unrelated failure does not
  count.
- **Isolated.** Nothing is planted in the working tree. A world is built in a temporary folder;
  an external check's plant is applied to a copy of the repository.
- **Run in every project.** `themis prove` runs the proofs of every rule the project turns on,
  and of its external checks, so each project shows its own guards work.

**A pack is admitted only with proofs.** Every rule a pack ships must carry at least one plant
that fails it and one honest case that passes. The pack kit checks this, and `themis prove`
fails a project whose pack falls short.

## 13. Agent integration — guardrails outside the prompt

| Piece | What it does |
| --- | --- |
| `themis hooks install` | Writes three hooks into the host's settings, `.claude/settings.json`: before a tool call, session start, and end of turn. In a uv project they run `uv run --frozen --quiet themis`, held to the lock file. |
| Which project | A hook judges the project named by `--root`, else the host's project folder (`$CLAUDE_PROJECT_DIR`), else the nearest folder holding a `themis.toml` at or above the shell's folder. The shell's folder only places a command's relative paths, so a shell outside the project cannot slip a protected edit past it. |
| `themis hooks install --git [--path .githooks]` | Writes two git hooks, pre-commit (`themis check --changed`) and pre-push (`themis check`), and sets `core.hooksPath` to their folder. It keeps a different hook already there unless given `--force`. Declared as `git_hooks` under `[agents]`, they are checked by `agents/hooks-installed`. |
| Before a tool call | Stops deletes, work thrown away, remote commands and uploads, a forced push, `themis grant`, the owner's own `themis decide` and `themis attest`, and any write to a protected or kept file, for the owner's click. In `allow-safe` mode it also allows what it reads in full and knows is safe (below). |
| Session start | Remembers which breaches already exist, so old ones do not block new work. |
| End of turn | Runs `themis check` against the main line. A new breach keeps the turn open. The host gives it 300 seconds. |
| `--reporter=json` | One object per breach: rule id, location, why the rule exists, and the command that fixes it. |
| `themis explain <rule>` | The rule's promise, the incident behind it, and a worked fix. |
| `themis act` | Runs a guarded command only with the owner's unspent grant. A script that deletes or spends checks `themis act --verify` first, so it refuses to run where no hook can see it. |
| `themis render` | Writes the pages listed under `[views]`, and the rules section of the instructions file named under `[agents]`. |

**The hook before a tool call has two modes.** The keys sit under `[agents]`; all are optional,
and with none of them the hook answers as it always did. A list of what is dangerous can never be
complete, so `allow-safe` allows only from a list of what is known to be safe, and leaves the rest
to the host.

1. Deny: a project `deny` pattern matches a command the hook reads, or, in `allow-safe`, an entry
   of the host's deny list does.
2. Ask: a danger (below), a kept file, a project `ask` pattern, or, when it would allow, an entry
   of the host's ask list.
3. Allow, in `allow-safe` only: the hook reads every command in the call, and each is on the safe
   list.
4. Nothing: everything else. The host's own permission mode decides, as it would with no hook.

| Key | Default | What it does |
| --- | --- | --- |
| `pretool` | `"ask"` | `"ask"`: ask for a danger, say nothing about the rest. `"allow-safe"`: also allow what is known safe |
| `temp` | `/tmp/*/**`, `/private/tmp/*/**`, `$TMPDIR/**` | In `allow-safe`, a delete or a write whose every literal target lies in one of these, past every link, and neither inside nor above the project, is safe: agents clean up their scratch clones. A folder of `/tmp` itself is not: other sessions may own it |
| `keep` | none | Path patterns whose files are never deleted, moved or overwritten (any redirection, `mv`, `cp` onto, `rm`, `sed -i`, `tee`, `dd`, an edit) without the owner: data that exists only here |
| `ask`, `deny` | none | Command patterns, `*` for any text, matched against each simple command the hook reads, also inside `sh -c`, `eval` and `$()`: `"scripts/deploy.sh prod*"` asks, a deny match is answered `deny` |
| `allow` | none | In `allow-safe`, command patterns matched against a whole simple command with no variable or substitution in it, such as `"uv run --frozen pytest*"`: the only way a runner, a shell or an interpreter is ever allowed |

| On the safe list | When |
| --- | --- |
| Tools that only read | `ls`, `cat`, `head`, `tail`, `wc`, `cut`, `diff`, `cmp`, `grep`, `tr`, `nl`, `comm`, `basename`, `dirname`, `realpath`, `readlink`, `stat`, `du`, `which`, the checksum tools, `pwd`, `echo`, `true`, `false`; `cd` to one folder (never zsh's `+N` stack forms); `sort` without `-o`, `uniq` with one file, `rg` without `--pre` or `-z`, `file` without `-C`, `date` without `-s`; `sed` that only prints (no `-i`, no script file, a print or a substitution without the `w` or `e` flag); `find` without `-delete`, `-exec`, `-ok` or `-fprint` |
| Writes | `mkdir`, `touch` and every output redirection whose literal target lies in a temp folder, or in the project away from the protected and kept paths and the folders that hold them, and not under a folder made earlier in the same line; `/dev/null` and descriptor copies always. A target holding `#`, `^` or `~`, a glob under zsh's extended_glob, is never known |
| Deletes | `rm` and `rmdir` whose every literal target lies in a temp folder, with no extended-glob character in it |
| git, inside the project | Not in a repository nested in it, and not after a folder was made earlier in the line. `status`, `log`, `show`, `diff`, `rev-parse`, `rev-list`, `ls-files`, `ls-tree`, `blame`, `describe`, `shortlog`, `merge-base`, `cat-file`, `show-ref`, `grep`, `stash list` and `show`, `remote -v`; `branch` without delete, move, copy or force, and `branch -d` or `--delete` (with `-q`) of local branches whose every commit the main line holds (below); `add`, not interactive; `commit` with its message, without `--amend`, `--no-verify` or an editor; `fetch` from a remote the repository names, with plain branch names, never a URL or `host:path`; `switch NAME` and `checkout NAME` of an existing local branch, or `switch -c NEW` and `checkout -b NEW` from a plain start point, and nothing else (no path, pathspec, glob or force); `merge --ff-only`; `worktree add` and `list`; and only `push [-u] REMOTE BRANCH`, of an existing local branch named plainly that is not `main`, `master` or the project's main under any name, to a remote the repository names with no push mapping or mirror configured. Options are matched exactly, never by an abbreviation git would accept; no `-c`, `--git-dir`, `--work-tree` or `GIT_*` variable |
| `cd` | Always; where it moves the shell is followed only when proven (below) |

Never on the list: an interpreter, a shell, a runner or a wrapper (`python`, `node`, `perl`,
`ruby`, `bash`, `sh`, `awk`, `env`, `xargs`, `timeout`, `uv run`, `npx`, `make`, `rsync`, …), a
program named by a path or in quotes or built from a variable, an assignment before a command, and
anything the reader does not follow: arithmetic, `[[`, `case`, a function, an alias, `eval`,
`source`. Nor `printf`, `test` or `[`: zsh reads printf's numeric arguments, and bash reads
`test -v`'s subscripts, as arithmetic, which runs a `$(...)` written inside single quotes. A
project may still name an exact form under `allow`.

| How it reads | |
| --- | --- |
| The reader | Follows quotes, `$()` and backticks (each read in turn), here-documents, comments and every redirection form, zsh's included (`>`, `>>`, `>\|`, `>!`, `&>`, `&>>`, `&>!`, `>&!`, `>>&`, `>&FILE`, `<>`, …). It marks each word a variable, a glob, a brace list or a tilde will change, and refuses what it does not follow: a control or invisible character (a carriage return is part of a word to the shell), a redirection to a word starting with `!` or `\|`, any `${…}` but the plain `${NAME}`, zsh's `$~X` and its kin, arithmetic, `[[`, `case`, functions |
| `cd` | Followed only for a bare `cd DIR` (with `-L` or `-P`): a literal folder that exists and can be entered, joined by `&&` to the commands after it, not after `\|\|`, not in a pipe, no CDPATH, and nothing before it in the line that changes files. A `..` is followed only with `-P`, since without it the shell reads `..` against the path as written, not past its links. Otherwise the folder is unknown: relative writes and deletes are never allowed, and the danger check reads them from the root and by file name |
| Names | A value the line sets plainly, as `SP=/some/folder`, is put in for a later `${SP}`, or a `$SP` that ends there (the word's end, `/`, `.`, `-` or a quote: zsh reads `$SP:t` and `$SP[1,3]` on), in the same shell, a `$()` included: only first in the line or after `;`, a newline or `(`, never after `&&`, `\|\|` or a pipe (a newline after one goes on with the line), in the background, and only a value the shell neither splits nor globs. Code a new shell or `eval` runs (`bash -c`, a here-document, `find -exec`) is given no names and follows none it sets, since the outer shell may already have put its own values in. A prefix (`SP=x cmd`) or any other assignment makes its name unknown. A loop, a condition, a group, a builtin that sets names (`read`, `export`, `eval`, `source`, `printf -v`, …), a program named by a variable, IFS, a zsh subscript (`$NAME[…]`) or a named descriptor (`{NAME}>`) anywhere in the line turns this off. A name the shell sets, ties or reads itself is never read back, compared without case: `_`, `PATH` and zsh's `path`, `HOME`, `PWD`, `RANDOM`, every `GIT_*`, `BASH*`, `LC_*`, … An assignment is still not on the safe list: the host decides the call |
| Paths | Made absolute past every link, and compared in one Unicode form (NFC), since a Mac takes the NFD spelling of a name for the same file, and without regard to case. A protected or kept pattern also covers each folder that holds it, so `mv .claude x` asks |
| Text it cannot read | A command the reader refuses, or a shell reading a pipe, is searched as raw text for the danger words; found, it asks. In `ask` mode, a command the 0.2.0 reader could not read still asks, as it did |
| The host's lists | Read in `allow-safe` from `.claude/settings.json`, `.claude/settings.local.json`, the user's settings (`$CLAUDE_CONFIG_DIR`, else `~/.claude`) and the managed settings, with the host's meaning: `Bash(x)` is exact, `Bash(x:*)` and `Bash(x *)` are `x` alone or followed by more, `*` is any text. Each simple command is matched with its redirections left out. A file it cannot read, or an ask or deny list that is not a list of text, gives no allow, and `themis doctor` says so. A host rule for edits leaves every edit to the host |
| Guarded in `allow-safe` | Besides the protected paths: `.claude/**` and `.mcp.json` (the host's settings and the servers it starts), `.githooks/**`, `.husky/**`, `.pre-commit-config.yaml` and lefthook's files, the folder `core.hooksPath` names (with its parent, for a manager's `_` folder), `.themis/**` (the hook's own state), every `.git` file or folder at any depth, and in the user's home the host's folder and `~/.claude.json`. Also what the hook itself runs from, where a `.pth` file, a changed lock or a replaced script runs code at the next hook call: the interpreter's folders and the themis package wherever they are, `.venv/**`, `venv/**`, any `site-packages`, `pyproject.toml`, `uv.lock`, `uv.toml`, `requirements*.txt`, `.python-version`, `package.json`, `package-lock.json`, `node_modules/.bin/**` and a `sitecustomize.py` |

**What it cannot protect.** `allow-safe` is a best-effort allow list, not a sandbox. It reads a
command as text, ahead of the shell, and two readings of one line can differ; three reviews found
lines where they did, each now refused and kept as a test, and more may exist. It does not confine
what an allowed command then does: the commands on the list are chosen because what they do is
small and known. So the answer it cannot give is the safe one: whatever it does not fully
understand gets no answer, and the host's own permission mode, or its automatic check, still sees
and decides it. Known gaps: aliases and functions from the user's own shell are not seen, so a
safe name may run something else. In the cleanup after a merge, xargs splits git's own lines into
words, so with HEAD detached a word of `(HEAD detached at …)` reaches `branch -d`, where only git's
check stands. An `allow` entry for a test runner lets the agent run whatever
code it writes into the tests. A deny or ask pattern is matched only against the commands the hook
reads; one it cannot read is never allowed, and the host's own lists then apply. The mode takes
effect as soon as `themis.toml` is saved; switching to `allow-safe`, adding a `temp` folder or an
`allow` entry is a weakening (section 14), which `config/no-silent-weakening` holds to the owner's
grant.

Dangers, judged in both modes: deletes (`rm`, `rmdir`, `unlink`, `shred`, `git rm`, `git clean`,
`git worktree remove`, `find -delete`, `rsync --delete`, also behind `sudo`, `timeout`, `xargs` or
`uv run`); work thrown away (`git reset --hard`, `git stash drop` or `clear`, a checkout of paths,
of a glob or a `:` pathspec, or by force, a `git restore` of the working tree, a branch deleted by
force or of a remote (`-D`, `--force`, `-r`) or overwritten; a plain `branch -d` is not when the
main line holds every commit of each branch it names, as the hook checks itself with `git
merge-base --is-ancestor`, since git's own check trusts an upstream, which may be the branch
itself, or a detached HEAD; nor the cleanup after a merge, `git branch --merged MAIN | grep … |
xargs git branch -d`, whose names git lists from the main line as the command runs, through grep
filters alone; names a program adds from anywhere else, or a setting given with `-c`, still ask);
`--no-verify`, and
a `git -c` that runs a program or moves the hooks; remote shells and copies (`ssh`, `scp`, `sftp`,
`rsync` to a host, `rclone`, …); uploads (`curl` or `wget` sending data, or a method other than
GET, to a host that is not local) and deletes through a cloud tool; owner-only Themis commands,
however launched; writes, moves and copies onto a protected or kept path, or into a folder holding
one (every redirection, `dd of=`, `sed -i`, `perl -pi`, `cp`, `mv`, `rsync`, an archive unpacked);
code given to an interpreter on its command line that deletes or runs programs. A `cp` or `rsync`
whose every option is on its list of harmless ones (`-R`, `-a`, `-p`, `-v`, `--exclude`, `--delete`,
…, matched exactly) and comes before its files only reads what it copies, so copying a folder or a
protected file out of the project asks nothing. Any other copy has its sources judged as written,
as before: one that links to or removes them (`ln`, `cp -l` or `-s`, `rsync --remove-source-files`
or `--remove-sent-files`, which also ask as deletes, `--link-dest`), writes a backup or a log, takes
an abbreviated or unknown option, has a variable or a glob among its words, or an option after its
files; and `install`, whose BSD form writes a log (`-M`) or a backup (`-B`) elsewhere. rsync's own
places (`--log-file`, `--backup-dir`, `--temp-dir`, `--partial-dir`, a batch file, `--link-dest`)
are judged as writes; an option's value is never taken for one of its files, a `-t` after `--` is a
file, and an rsync `--delete` with one file asks, since rsync may take the folder it runs in for
the other end.

`themis hooks install` and `themis doctor` print the mode; `agents/hooks-installed` names it when
the hook before a tool call is missing.

**Deny the capability before writing the rule.** Where a tool can be taken away from an agent,
take it away; a rule is for what cannot be removed. An agent with no login to a platform cannot
post there, whatever its instructions say.

Design rules for the end-of-turn hook:

1. Silent in a folder with no `themis.toml`.
2. Runs every rule; an external check runs only when its paths changed against the main line.
3. A blocking exit always carries a reason.
4. Breaches that existed before the session are warnings, not blocks.
5. At most three blocks in one turn; then it warns and lets the turn end.
6. Never installs anything. Never reports a pass it did not establish.

A breach, as an agent receives it:

```json
{
  "rule": "order/sealed-first",
  "verdict": "fail",
  "where": "work/2026-11-20_open-drive/results/metrics.json",
  "why": "A result reached the main line in the same merge as its seal.",
  "fix": "Run again on a fresh branch cut from main after the seal pull request merges."
}
```

## 14. Extending Themis

Four extension points. None of them changes Themis.

| Extension | What it is | Who writes it | Where it lives |
| --- | --- | --- | --- |
| **Pack** | A plug-in for one field: kinds, records, rules, gate functions, adapters, reports | Anyone; installed as a Python package | Its own distribution, or inside Themis for the first packs |
| **Local pack** | A pack that lives in one repository | That project | A folder named in the manifest |
| **External check** | Any command, run as a rule | That project | The manifest |
| **Parameters** | Thresholds, windows, budgets, paths, rule levels | That project | The manifest |

**External checks** are how a project keeps the checks it already has. A validator script, a
test file or a linter is declared once, and Themis runs it as a rule: one report, one hook, the
same three verdicts, and a proof that it can fail.

```toml
[[checks.external]]
id = "ext/content-validator"
description = "Scripts follow the writing rules"
command = ["python3", "tools/check_scripts.py", "content/scripts"]
when = ["content/scripts/**", "tools/check_scripts.py"]
verdicts = { pass = [0], fail = [1] }      # any other exit code is REFUSE
output = "path-line-message"               # optional: turns output lines into located breaches

[[checks.external.proofs]]
name = "a forbidden word is caught"
plant = { file = "content/scripts/example.md", append = "\nA forbidden word.\n" }
expect = "fail"
expect_output = "forbidden"
```

### Configuration is guarded too

Everything above makes Themis easy to configure. That would also make it easy to defeat: switch a
rule off, raise a budget, or edit a wrapped script so it always passes. So the configuration is
held to the same laws as the work.

| Defence | How it works |
| --- | --- |
| **Declarative, not free code** | Values live in `themis.toml`, which can be compared mechanically. A config written as free code could hide a bypass in a branch. Logic lives only in packs, which must carry proofs. |
| **Strict schema** | An unknown key or rule id is a REFUSE. A typing mistake never becomes a default that happens to be weaker. |
| **A lock** | `themis.lock` holds the hash of the effective configuration: the manifest, the pack versions, the local pack, and each external check's command and script. Every receipt carries that hash, so a receipt made under a weaker configuration does not satisfy a stricter one. |
| **Weakening needs the owner** | Themis compares the manifest on a branch with the one on the main line. Tightening is free. Weakening needs a `config` grant and a reason, kept as an amendment record. |
| **Protected paths** | No agent role may change the manifest, the lock, the local pack, the hook settings, the grants or the receipts. The hook stops such an edit for the owner's click. |
| **Proofs** | A wrapped script edited to pass everything stops failing on its plant, and `external/proven` reports it. |

What counts as weakening:

| Change | Weakening? |
| --- | --- |
| A rule's level lowered: `enforce` to `warn`, or to `off` | Yes |
| A parameter moved in its looser direction: a longer window, a higher budget, a lower minimum | Yes |
| A rule's start date moved later, or set for the first time; a closed list grown | Yes |
| An external check removed; its command, its trigger paths or its verdict mapping changed; its plant removed | Yes |
| A role's paths widened; a denied tool allowed; a governed document dropped | Yes |
| A pack removed; the declared standard lowered or removed | Yes |
| A table, a key or a list entry removed; a value changed whose direction nothing states; a test skip added; a home moved | Yes |
| A key added to a table that was already there, whose direction its pack does not state; a stated parameter that replaces the value a pack had set, in its looser direction | Yes |
| A pack's key moved past its default in the looser direction, such as a window's `looks` raised above 1 | Yes |
| The opposite of any of these; a new external check added | No |
| The agent hook set to `pretool = "allow-safe"`; a `temp` folder or an `allow` pattern added under `[agents]` | Yes |
| An addition: a new table (a pack's, `[views]`, `[suite]`, `[agents]`), a new entry in a pack's table of entries (a window), a new list entry, a rule's required parameter first set, another `work` pattern; a `keep` path or an `ask` or `deny` pattern under `[agents]` | No |
| A change Themis cannot classify | Treated as weakening |

`themis config diff` shows a branch's changes sorted into these two groups before the owner is
asked.

**Standards keep configuration honest.** A pack publishes a standard, such as
`themis-trading/1`: its rules, their required levels, and a floor for each parameter. A project
may tighten anything. Where it sits below a floor, `themis describe` says so. Two projects that
declare the same standard are held to the same floor, and the difference between them is printed,
not hidden.

The full contract, with the pack interface and the pack test kit, is in
[docs/extending.md](docs/extending.md).

## 15. Interfaces

**Command line.** Exit code 0 is PASS, 1 is FAIL, 2 is REFUSE.

| Command | Purpose |
| --- | --- |
| `themis init` | Write a starter `themis.toml` and the local `.themis/` folder |
| `themis describe [--status] [--markdown]` | Print every gate, rule and proof; count what is off, not configured or unproven. `--status` adds what each rule finds now; `--markdown` prints the full catalogue of core and pack rules |
| `themis check [RULE ...] [--changed] [--reporter ...]` | Run the rules on the repository |
| `themis prove [RULE ...]` | Run the proofs, and hold each turned-on pack to the pack contract |
| `themis explain RULE` | A rule's promise, the incident behind it, its parameters and its proofs |
| `themis doctor` | Say what is wrong with the project's setup |
| `themis new NAME --question ... [--under PATTERN]` | Log a unit of work before it runs: a ledger record, and the folder it will live in. `work` is one pattern or a list; with several places that can hold a unit, `--under` names one |
| `themis run UNIT -- COMMAND` | Run a unit's work on a clean tree, after its seal; write the run receipt and, with `--input`, the provenance |
| `themis decide UNIT --gate GATE` | Ask a gate for the decision and store it; `--by owner` records the owner's own call |
| `themis report UNIT` | Build a unit's report with its pack's builder |
| `themis grant ACTION [TARGET]`, `themis attest FILE ROW` | The owner's yes; a judge's statement |
| `themis act ACTION TARGET -- COMMAND` | Run a guarded command with an unspent grant: spend it, write the action receipt, then run; `--verify` from inside the command exits 0 only under `act` |
| `themis cite WORK KEY` | Print a number with its tag, ready to paste |
| `themis checkpoint` | Rewrite the facts in the checkpoint's headline |
| `themis render [--check]` | Write the generated pages, or fail when one is stale |
| `themis calibrate` | Measure each gate on noise and on a planted effect; write the receipts |
| `themis config diff`, `themis config lock` | Show what a change tightens and weakens; refresh the lock |
| `themis hooks install [--git] [--path DIR] [--force]` | Install the agent hooks; with `--git`, the git hooks (pre-commit, pre-push) and `core.hooksPath` |
| `themis hook EVENT` | Answer one hook event from the agent host, read from standard input. Before a tool call it answers deny, ask, nothing, or in `allow-safe` allow (section 13); a call it fails to judge asks. The installed hooks call it; people do not |

**pytest plugin.** It ships in the same distribution. In a project with a `themis.toml`, every
pytest run ends by writing the suite receipt: what ran, on which exact tree, how it ended, and
whether the run was narrowed. `suite/receipt-for-tree` and `suite/declared-skips` read it.

**Reporters.** Terminal, compact (one line per breach, for editor problem lists), JSON, and
SARIF (the standard format code-analysis tools exchange).

**Other check runners.** The exit codes and the JSON and SARIF reports are a contract. Any runner
that can run a command, in any language, can hold Themis as one of its checks and keep REFUSE
distinct from FAIL. `bridge/node` is that wrapper for a JavaScript project: `themisCheck()`
runs `themis check --reporter json` and turns anything it cannot read, such as a missing program,
a crash or a timeout, into REFUSE.

## 16. Package layout and manifest

```text
Themis/
├── pyproject.toml
├── src/themis/
│   ├── cli.py            the commands
│   ├── engine.py         runs the rules; rule.py, verdict.py and schema.py beside it
│   ├── manifest.py       reads themis.toml strictly; configguard.py locks and classifies it
│   ├── standards.py      a declared standard and where a project sits below it; roles.py, work.py
│   ├── records.py        record kinds and their homes; grants.py, receipts.py, claims.py
│   ├── proofs.py         worlds and plants; external.py runs external checks
│   ├── hooks.py          the agent and git hooks; shell.py reads a shell command for them
│   ├── render.py         writes the generated pages
│   ├── act.py            a guarded command, run once on an unspent grant
│   ├── checkpoint.py     the handoff; reporters.py, pytest_plugin.py, gitlog.py, paths.py
│   ├── markdown.py       which lines of a page are prose, as CommonMark reads them
│   ├── timeline.py       the rows of a timeline written by hand
│   ├── gates/            the core's eighteen gates
│   ├── pack/             the pack interface and the pack test kit
│   └── packs/
│       ├── trading/      the trading pack
│       └── marketing/    the marketing content pack
├── bridge/node/          the wrapper for a JavaScript check runner
├── scripts/publish.py    the local publish pipeline
├── receipts/             committed receipts; the publish receipts so far
├── wheelhouse/           the local package index; built files, not committed
├── docs/
└── tests/
```

A project's manifest. Every value here is the project's own; none is built into Themis.

```toml
[project]
name = "my-project"
packs = ["trading"]                  # installed packs, by name
local_pack = "tools/themis_pack"     # optional: rules only this project needs
standard = "themis-trading/1"
strict = true                        # fail, not just list, a value below the standard's floor

[config]
protected = ["tools/check_*.py"]     # added to the paths no agent role may change

[agents]                             # the agent hooks; section 13
host = "claude"
git_hooks = ".githooks"
pretool = "allow-safe"               # default "ask"
temp = ["/tmp/**", "$TMPDIR/**"]     # default: the system temp folders
keep = ["data/raw/**"]               # never deleted, moved or overwritten without the owner
ask = ["scripts/deploy.sh prod*"]    # command patterns that ask
deny = ["scripts/wipe.sh*"]          # and that are denied
allow = ["uv run --frozen pytest*"]  # whole commands allow-safe may allow

[homes]                              # where this project keeps each kind of record
ledger = "research/trials/*.toml"
checkpoint = "CHECKPOINT.md"

[views]
"research/TRIAL-LEDGER.md" = "ledger"

[suite]
command = "uv run pytest -q"

[rules]                              # levels and parameters, rule by rule
"claims/receipt" = "warn"
"order/sealed-first" = { level = "enforce", since = "2026-09-21" }
"checkpoint/shape" = { headline_lines = 5, entry_bullets = 10 }

[roles.writer]                       # for scope/paths
paths = ["content/scripts/**"]

[[checks.external]]                  # a check this project already has
id = "ext/docs"
description = "The documents pass the markdown linter"
command = ["npx", "markdownlint-cli2", "**/*.md"]
verdicts = { pass = [0], fail = [1] }
```

## 17. Adoption and roadmap

Adoption is the same path for every project, and it never needs a change to Themis.

| Level | Name | What the project does | What it gains |
| --- | --- | --- | --- |
| 0 | Observe | Runs `themis init`. Every rule reports at `warn`. | A first report of where it stands |
| 1 | Wrap | Declares the checks it already has as external checks. | One command, one report, one end-of-turn hook |
| 2 | Fill | Turns on core and pack rules where it has only prose today. | Instructions become checks |
| 3 | Prove | Adds a plant for each wrapped check, moves rules to `enforce`, declares a standard. | Its guards are shown able to fail |
| 4 | Replace | Optional. Swaps a wrapped check for the pack's own rule, once the two have agreed. | Less code of its own to keep |

**Agreement before replacement.** Before a project swaps a wrapped check for a pack rule, it
runs both for a while and compares them by hand. A `shadow` setting that would compare them
automatically is accepted in the manifest and not built yet (section 18).

**Past records stay as written.** A rule binds from a date. Nothing older is converted, because
counts, seals and decisions are tied to the commits they were made in.

**When a project needs more.** If no pack has the logic, the project writes a local pack. If a
second project needs the same logic, it moves into a pack. It never moves into the core unless it
is true in every field.

| Phase | Delivers | Exit test | State |
| --- | --- | --- | --- |
| 0 | Engine, `check`, `describe`, `prove`, exit codes, JSON, pytest plugin, external checks | A wrapped external check and a sample native rule each fail on their plant and name themselves | Built; met |
| 1 | The core primitives and their gates; the agent hooks | Each rule fails on a planted fault and passes an honest case | Built; met. Each rule's `learned` line names its incident; not every proof rebuilds that exact incident |
| 2 | The pack interface, the pack test kit, standards and conformance | A pack with a rule that has no proof is refused | Built; met |
| 3 | The trading pack | Each gate says no to noise and yes to a planted effect, as measured rates | Built; met (see the pack's document for the rates and a known limit) |
| 4 | The marketing content pack | The same, for its results gate | Built; met |
| 5 | A wrapper for another check runner | That runner holds Themis as one check and keeps REFUSE distinct from FAIL | Built; met, for Node |

**The genericity test** applies from phase 1 on. Two projects of different shape must adopt with
a manifest alone. If either needs a change to the core, the core is wrong. It has not been run on
a real project yet.

**Incident replay** is the aim for every rule: each rule names the incident it exists for, and
its proof rebuilds that incident as a small world.

## 18. What Themis does not prove

- **It does not prove the work is good.** It proves the claim was made under the standard, and
  that the standard's checks can fail.
- **It cannot see who typed the code.** A false "written by a separate reader" is a breach of
  trust, not a pass. Themis checks the declaration, not the author.
- **It cannot stop a memory leak.** A belief formed while looking at guarded data is invisible to
  code. The grant makes the look visible; honesty covers the rest.
- **It cannot confirm a person read something.** An attestation says who judged a file, not
  that they read it.
- **It sees only what reaches the repository.** What happens inside another tool is invisible
  unless that tool writes a record.
- **The rules are still a judgment.** Wrong rules will be proven to work, faithfully. Choosing
  what to protect stays with the owner.

### Not built yet

- A `lint` receipt, and a delivery receipt for a file sent to the owner.
- Proofs planted in a copy of the project's own repository. Native proofs run in worlds built
  from scratch; only external checks are planted in a copy.
- Closed lists: a list of old offenders that may shrink and never grow.
- The `shadow` setting, which would run a pack rule beside an external check and report where
  they differ. The manifest accepts it, and nothing reads it.
- An attack kit for a project's own code (`themis.testing`).
- A checkpoint that lists what moved since the last one, and a hook that warns when a session
  added records the checkpoint does not mention.
- A general library for the inside of a run, with a seal check on entry and metrics written
  through it.
