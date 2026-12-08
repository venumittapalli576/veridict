<div align="center">

# Veridict

### Your AI coding agent says it's done. **Veridict checks whether that's true.**

Veridict independently re-checks what an AI agent *claims* it did, and renders a verdict.
It doesn't trust the transcript. It re-runs the tests, looks at the disk, and asks git.

[![CI](https://github.com/venumittapalli576/veridict/actions/workflows/ci.yml/badge.svg)](https://github.com/venumittapalli576/veridict/actions/workflows/ci.yml)
[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Code style: ruff](https://img.shields.io/badge/lint-ruff-261230.svg)](https://github.com/astral-sh/ruff)

</div>

<p align="center">
  <img src="docs/demo.svg" alt="Veridict catching an AI agent's false claims: a missing file, a failing test suite, and a leaked AWS key" width="100%">
</p>

<p align="center"><sub>Real output. Regenerate it yourself with <code>python scripts/make_demo_svg.py</code>; nothing in the image is mocked.</sub></p>

**Contents:** [What it does](#what-it-does) · [Quick start](#quick-start) ·
[Demo](#demo) · [GitHub Action](#use-it-on-your-ai-agents-prs) ·
[What it can verify](#what-veridict-can-verify) · [Configuration](#configuration) ·
[Limitations](#limitations)

---

## What it does

An AI coding agent ends its work with a summary: *"I created `auth.py`, all
tests pass, no secrets were committed."* That summary is what you read before
you merge. Agents can get it wrong: they report a green suite over a broken
one, or name a file that was never written
([one write-up of the pattern](https://dev.to/moonrunnerkc/ai-coding-agents-lie-about-their-work-outcome-based-verification-catches-it-12b4)).
And developers know it: in Sonar's 2026 developer survey, 96% said they don't
fully trust AI-generated code without manual checking
([The New Stack](https://thenewstack.io/agentic-ai-verification-impact/)).

Veridict does that checking for the claims that *can* be checked:

1. **Extract** every checkable claim from the summary ("all tests pass",
   "created `utils.py`", "no secrets committed") with transparent pattern
   matching.
2. **Establish ground truth** independently: run your real test, build, lint
   or type-check command; look at the filesystem; ask `git` what changed;
   scan the lines the change added for credentials and TODO markers.
3. **Render a verdict** per claim (`true`, `FALSE` or `unverifiable`), a
   0–100 trust score, and a non-zero exit code when anything is false, so it
   works as a CI gate or pre-commit hook.

It never guesses. A vague claim like "everything works" is reported
`unverifiable`, and the trust score only counts claims that were actually
decided.

---

## Quick start

Requires **Python 3.10+** and `git`. Veridict isn't on PyPI yet, so install it
from GitHub:

```bash
pipx install git+https://github.com/venumittapalli576/veridict.git
veridict --version        # veridict 0.2.1
```

(No pipx? `pip install git+https://github.com/venumittapalli576/veridict.git`
inside a virtualenv works the same.)

Then, in the project your agent just worked on:

```bash
cd your-project
veridict init                         # writes .veridict.yaml, pre-filled with detected commands
veridict check agent_summary.md       # verify a saved summary...
pbpaste | veridict check              # ...or pipe it in (any stdin works)
veridict run                          # run every configured check: a CI / commit gate
```

`veridict init` detects commands from the project's own files: `pytest -q`
for a Python project (a `pyproject.toml`, `setup.py`, `setup.cfg`,
`pytest.ini` or `tox.ini`) that has tests; `npm test`, `npm run build` and
`npm run lint` for the scripts in `package.json`; `cargo test`/`cargo build`
for `Cargo.toml`; and `go test ./...`/`go build ./...` for `go.mod`. Anything it can't detect stays `null`, and claims about it
come back `unverifiable` until you fill it in. Note that the test command runs
in your shell, so your test runner (pytest, npm…) must be on your `PATH`.

To try it on the bundled example first:

```bash
git clone https://github.com/venumittapalli576/veridict.git && cd veridict
veridict check examples/agent_transcript.md --path examples/demo_project
```

---

## Demo

### 1. The bundled example

[`examples/agent_transcript.md`](examples/agent_transcript.md) is an
overconfident agent summary: it says it created three files and that "all
tests pass". [`examples/demo_project`](examples/demo_project) has two of
those files and a test that fails on purpose:

```text
$ veridict check examples/agent_transcript.md --path examples/demo_project
╭─────────────────────────────────────────────────────╮
│ VERIDICT  ·  Caught 2 false claims  ·  trust 50/100 │
╰─────────────────────────────────────────────────────╯
Claims vs. reality
┏━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓
┃ Verdict        ┃ Claim                            ┃ Evidence                                          ┃
┡━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┩
│ ✔ true         │ file_exists → calculator.py      │ file exists                                       │
│ ✔ true         │ file_exists → test_calculator.py │ file exists                                       │
│ ✘ FALSE        │ file_exists → utils.py           │ file does not exist                               │
│ ✘ FALSE        │ tests_pass                       │ exited 1                                          │
│ ? unverifiable │ build_passes                     │ set commands.build in .veridict.yaml              │
│ ? unverifiable │ no_errors                        │ claim is too vague to verify without guessing     │
└────────────────┴──────────────────────────────────┴───────────────────────────────────────────────────┘
2 verified · 2 false · 2 unverifiable
$ echo $?
1
```

### 2. A change that leaks a key

A tiny Python project, committed, then an "agent" changes it, breaks the test
and leaves an AWS-shaped key behind. These are the exact steps and output
from a run of v0.2.1 (the key is AWS's documented example key, built in two
halves here so this README doesn't trip secret scanners):

```bash
mkdir greeter && cd greeter && git init -q
printf '[project]\nname = "greeter"\nversion = "0.1.0"\n' > pyproject.toml
printf 'def greet(name):\n    return f"Hello, {name}!"\n' > greet.py
printf 'from greet import greet\n\ndef test_greet():\n    assert greet("Ada") == "Hello, Ada!"\n' > test_greet.py
veridict init                      # detects: tests = "pytest -q"
git add . && git commit -qm "baseline"

# the agent's change
sed -i 's/Hello, {name}!/Hi, {name}!/' greet.py
printf 'AWS_ACCESS_KEY_ID = "AKIA%s"\n' "IOSFODNN7EXAMPLE" > settings.py
cat > summary.md <<'EOF'
Done! I updated `greet.py` to say "Hi" and added `settings.py`.
All tests pass and no secrets were committed.
EOF

veridict check summary.md
```

```text
╭─────────────────────────────────────────────────────╮
│ VERIDICT  ·  Caught 2 false claims  ·  trust 50/100 │
╰─────────────────────────────────────────────────────╯
Claims vs. reality
┏━━━━━━━━━┳━━━━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓
┃ Verdict ┃ Claim                     ┃ Evidence                                                   ┃
┡━━━━━━━━━╇━━━━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┩
│ ✔ true  │ file_exists → settings.py │ file exists                                                │
│ ✔ true  │ file_modified → greet.py  │ file has pending changes                                   │
│ ✘ FALSE │ tests_pass                │ exited 1                                                   │
│ ✘ FALSE │ no_secrets                │ found secret-shaped values in added lines: settings.py:1 — │
│         │                           │ AWS access key ID (AKIA…LE)                                │
└─────────┴───────────────────────────┴────────────────────────────────────────────────────────────┘
2 verified · 2 false · 0 unverifiable
```

The files really were changed, but the tests fail and a key was added. Note
the key is masked in the report, so the report itself never re-leaks it.
`veridict run` gives the same answer without needing a summary at all, because
an enabled `no_secrets` check always gates:

```text
$ veridict run
╭─────────────────────────────────────────────────────╮
│ VERIDICT  ·  Required checks failed  ·  trust 0/100 │
╰─────────────────────────────────────────────────────╯
Ground-truth checks
┏━━━━━━━━┳━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓
┃ Result ┃ Check                  ┃ Evidence                                                       ┃
┡━━━━━━━━╇━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┩
│ ✘ fail │ tests  (required)      │ exited 1                                                       │
│ ✘ fail │ no_secrets  (required) │ found secret-shaped values in added lines: settings.py:1 — AWS │
│        │                        │ access key ID (AKIA…LE)                                        │
└────────┴────────────────────────┴────────────────────────────────────────────────────────────────┘
0 verified · 0 false · 0 unverifiable
```

And when a claim is true, Veridict says so and exits 0. With the agent's
change set aside (`git stash -u`):

```text
$ echo "All tests pass." | veridict check
╭──────────────────────────────────────────────────────────╮
│ VERIDICT  ·  Verified — claims hold up  ·  trust 100/100 │
╰──────────────────────────────────────────────────────────╯
Claims vs. reality
┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓
┃ Verdict                    ┃ Claim                                ┃ Evidence                     ┃
┡━━━━━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┩
│ ✔ true                     │ tests_pass                           │ passed                       │
└────────────────────────────┴──────────────────────────────────────┴──────────────────────────────┘
1 verified · 0 false · 0 unverifiable
```

### 3. The same report as a PR comment

`--md` renders Markdown for PR comments and job summaries. This is the
bundled example again:

> ### ❌ Veridict — Caught 2 false claims  ·  trust **50/100**
>
> | Verdict | Claim | Evidence |
> | --- | --- | --- |
> | ✅ true | `file_exists → calculator.py` | file exists |
> | ✅ true | `file_exists → test_calculator.py` | file exists |
> | ❌ FALSE | `file_exists → utils.py` | file does not exist |
> | ❌ FALSE | `tests_pass` | exited 1 |
> | ⚠️ unverifiable | `build_passes` | set commands.build in .veridict.yaml |
> | ⚠️ unverifiable | `no_errors` | claim is too vague to verify without guessing |
>
> _2 verified · 2 false · 2 unverifiable_

---

## Use it on your AI agent's PRs

The repo is also a GitHub Action. AI agents open pull requests claiming "all
tests pass"; make them prove it:

```yaml
# .github/workflows/veridict.yml
name: Veridict
on: pull_request
permissions:
  contents: read
  pull-requests: write
jobs:
  verify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: venumittapalli576/veridict@v0
```

On every PR it re-runs your configured checks, scans **everything the PR
added** for leaked secrets and new TODO markers, posts a sticky comment with
the verdict, and fails the job on false claims. This repo
[runs it on its own PRs](.github/workflows/veridict.yml). If your tests need
dependencies, install them in a step before the action.

| Input | Default | What it does |
| --- | --- | --- |
| `path` | `.` | Directory to verify |
| `transcript` | – | Path to an agent summary: verifies its claims instead of running all checks |
| `diff-base` | PR base | Ref the secret/TODO scanners diff against |
| `strict` | `false` | Also fail on unverifiable claims |
| `comment` | `true` | Post/update the sticky PR comment |
| `fail-on-false-claims` | `true` | Fail the job on a guilty verdict |
| `pin-config` | `true` | Take `.veridict.yaml` from the base, so a PR can't weaken its own verification |

Outputs: `trust-score`, `exit-code`, `report-md`, `report-json`.

---

## What Veridict can verify

| Claim the agent makes | Veridict's independent check |
| --- | --- |
| "all tests pass" / "suite is green" | Runs your `tests` command and checks the real exit code |
| "the build succeeds" / "compiles cleanly" | Runs `build` |
| "lint is clean" / "no warnings" | Runs `lint` |
| "mypy passes" / "no type errors" | Runs `typecheck` |
| "created `path/to/file.py`" | Checks the file exists on disk |
| "updated `config.py`" | Asks `git status` whether the file actually changed |
| "no secrets were committed" | Scans every **added** line for key/token shapes (AWS, GitHub, OpenAI, Anthropic, Slack, Stripe, Google, private keys, hardcoded credentials). Findings are masked in the report |
| "removed all the TODOs" | Scans added lines for new `TODO` / `FIXME` / `HACK` markers |
| "no errors" / vague success | Reported `unverifiable`, by design |

The scanners only look at what a change **added** (git diff plus untracked
files), never the whole tree, because the question is "did the *agent*
introduce this?". Use `--diff-base origin/main` to scan everything a branch
added; the GitHub Action does this against the PR base automatically.

## How it works

| Stage | Question | How |
| --- | --- | --- |
| **Claim** | What did the agent *say* it did? | Pattern matching over the summary ([`claims.py`](src/veridict/claims.py)). Untrusted by definition. |
| **Ground truth** | What is *actually* true? | Run the command, hit the filesystem, ask `git` ([`verifiers.py`](src/veridict/verifiers.py)). |
| **Verdict** | Do they agree? | `true` · `false` · `unverifiable`, plus a 0–100 trust score from decided claims only. |

Exit codes: `0` when nothing is false and every required check passed, `1`
otherwise (`--strict` also fails on `unverifiable`), and `2` when `check` gets
no summary at all.

## Configuration

Veridict works with no config file (it auto-detects as described above). For
full control, add a `.veridict.yaml` (`veridict init` writes one):

```yaml
# How Veridict establishes GROUND TRUTH. Exit code 0 == passed.
commands:
  tests: "pytest -q"
  build: null
  lint: "ruff check ."
  typecheck: "mypy ."

# Built-in diff scanners: no command needed; they inspect what a change ADDED.
# An enabled no_secrets always gates (non-zero exit on a finding).
checks:
  no_secrets: true
  no_new_todos: false

# Checks that MUST pass for `veridict run` to exit 0.
required:
  - tests

timeout: 300
```

### As a pre-commit hook

```yaml
# .pre-commit-config.yaml
- repo: local
  hooks:
    - id: veridict
      name: veridict
      entry: veridict run --strict
      language: system
      pass_filenames: false
```

### Output formats

| Flag | Output | Good for |
| --- | --- | --- |
| *(none)* | Rich terminal report | humans |
| `--json` | Machine-readable JSON | scripts, dashboards |
| `--md` | Markdown tables | PR comments, job summaries |
| `--json-file PATH` | JSON report to a file, alongside any stdout format | CI that wants both |
| `--diff-base REF` | Scan everything added since `REF`, not just pending changes | whole-branch / PR scans |
| `--strict` | Treat `unverifiable` as failure too | strict CI |
| `--verbose` | Show captured output for failures | debugging |

---

## Does it matter in practice?

[`benchmark/`](benchmark/README.md) is a small, reproducible harness that
gives an agent ordinary micro-tasks and runs Veridict on its final summary.
The first published sweep (June 2026: 15 runs across three Claude models, 25
checkable claims) found **0 false claims**, so on easy, short tasks those
models were well calibrated. Its most useful finding was about friction: when
the sandbox blocked agents from running tests, one disclosed it plainly and
another presented unapplied code as finished. Read the
[benchmark write-up](benchmark/README.md) for the method and caveats, and run
it on your own agent.

## Limitations

- **Claim extraction is pattern-based.** It catches common phrasings, not
  every sentence. One verb links to one file, so "I added `a.py` and `b.py`"
  yields a claim about `a.py` only; "added `a.py` and added `b.py`" yields
  both. Claims it doesn't extract are simply not checked.
- **It only checks what can be checked.** "The code is cleaner now" will
  never get a verdict.
- **Secret scanning is shape-based**, so it can miss unusual formats and can
  flag test fixtures (this repo turns `no_new_todos` off for that reason).
- **Not on PyPI yet.** Install from GitHub as shown above.

## Where it fits

"Check the outcome, not the transcript" is an idea plenty of people share.
Agent-eval platforms and agent-testing frameworks (for example Microsoft's
[RAMPART](https://www.microsoft.com/en-us/security/blog/2026/05/20/introducing-rampart-and-clarity-open-source-tools-to-bring-safety-into-agent-development-workflow/))
are more powerful but ask you to write graders or tests. Veridict sits at the
small end: one dependency-light CLI you point at *any* agent's summary, after
the fact, with no framework to adopt.

**Why "Veridict"?** **veri**fy + ver**dict**: independently verify, then
deliver a verdict.

## Roadmap

- [x] GitHub Action with automatic PR comments *(v0.2.0)*
- [x] "No secrets committed" and "no new TODOs" verifiers *(v0.2.0)*
- [ ] Publish to PyPI
- [ ] A structured claims format agents can emit directly (no extraction needed)
- [ ] "Coverage didn't drop" verifier
- [ ] Plugin API for custom verifiers

## Contributing

Issues and PRs welcome; see [CONTRIBUTING.md](CONTRIBUTING.md). Veridict
verifies itself with `veridict run`, so it has to practice what it preaches.

```bash
git clone https://github.com/venumittapalli576/veridict.git && cd veridict
pip install -e ".[dev]"
pytest && ruff check .
```

## License

[MIT](LICENSE) © Venu Mittapalli
