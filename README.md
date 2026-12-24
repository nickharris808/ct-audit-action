# ct-audit-action

**Fail the pull request when a completion signal in your RTL depends on a secret — with the leaking signals named on the diff.**

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![Action](https://img.shields.io/badge/GitHub-Action-2088FF.svg)](action.yml)
[![CI](https://github.com/nickharris808/ct-audit-action/actions/workflows/selftest.yml/badge.svg)](https://github.com/nickharris808/ct-audit-action/actions/workflows/selftest.yml)

> **▶ [Try it in your browser](https://huggingface.co/spaces/nickh007/hw-verify)** — paste Verilog, get a constant-time check of its signal dependencies with the leaking signals named. It is a syntactic check, not a formal proof. No install, nothing uploaded.


## Why this exists

Timing leaks in hardware are introduced the same way every time: someone adds an early
exit to a comparison loop, or makes a completion condition depend on operand values. It
looks like an optimisation. It reviews cleanly. Nobody catches it, because catching it
needs a fan-in analysis nobody runs by hand.

This runs that analysis on every push, and puts the answer where the review already is.

## Install

No install step — reference the action from any workflow:

```yaml
# .github/workflows/constant-time.yml
name: constant-time
on: [push, pull_request]
jobs:
  audit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: nickharris808/ct-audit-action@v1
        with:
          files: rtl/**/*.v
          secrets: key,nonce
```

## 30-second quickstart

```yaml
- uses: nickharris808/ct-audit-action@v1
  with:
    files: rtl/**/*.v
    secrets: key,nonce
```

That is the whole configuration for the common case. The job fails if any completion
signal depends on `key` or `nonce`, and the offending signals are annotated on the diff.
**It also fails if a file could not be checked.** Each file needs every secret you list; a
file without one of them is `UNKNOWN`, because a misspelt name looks the same. If your
modules have different secrets, use [per-file secrets](#per-file-secrets).

Run the same check locally before you push:

```console
$ CTA_FILES="*.v" CTA_SECRETS="x,y" python audit.py
::error file=cmp_leaky.v::Completion signal 'done' depends on secret input(s): x, y. Timing reveals secret-dependent behaviour.

## Constant-time audit

**1 file(s) leak.** Completion timing depends on a secret.

| File | Verdict | Reaching secrets |
|---|---|---|
| `cmp_leaky.v` | **LEAKY** | x, y |
| `ct_cmp.v` | constant-time | — |

$ echo $?
1
```

## What it looks like on a PR

An annotation lands on the file:

```
Error: rtl/cmp.v
Completion signal 'done' depends on secret input(s): x, y.
Timing reveals secret-dependent behaviour.
```

and the job summary gets a table:

> ## Constant-time audit
>
> **1 file(s) leak.** Completion timing depends on a secret.
>
> | File | Verdict | Reaching secrets |
> |---|---|---|
> | `cmp_leaky.v` | **LEAKY** | x, y |
> | `ct_cmp.v` | constant-time | — |

## Inputs

| Input | Default | Meaning |
|---|---|---|
| `files` | every git-tracked `.v` and `.sv` | newline- or comma-separated paths; globs expanded. One that matches nothing is `UNKNOWN` |
| `secrets` | *(none)* | comma-separated secret input names |
| `observation` | `done` | the completion signal |
| `config` | *(none)* | JSON with per-file `observation`/`secrets`, overriding the above |
| `fail-on-leak` | `true` | set `false` to report without failing |
| `fail-on-unknown` | `true` | fail when a file reached no verdict, or nothing was checked. Set `false` to report without failing |
| `python-version` | `3.11` | Python used to run the checker |

## Outputs

| Output | Meaning |
|---|---|
| `leaks` | number of files whose completion signal depends on a secret |
| `checked` | number of files actually checked |
| `unknown` | number of files that reached no verdict and were **not** checked |
| `report` | path to `ct-audit-report.json` |

## Per-file secrets

Different modules have different secrets. Point `config` at a JSON file in the same shape
as a ctbench manifest:

```json
{
  "scored": [
    { "file": "rtl/aes_core.v",  "observation": "done",  "secrets": ["key"] },
    { "file": "rtl/tag_cmp.v",   "observation": "valid", "secrets": ["tag", "expected"] }
  ]
}
```

Anything the config lists uses its own settings; anything else falls back to the
`secrets` and `observation` inputs.

## Secrets are declared, never inferred

A file with no declared secrets is **skipped and reported as skipped** — not guessed at:

```
Notice: rtl/util.v
ct-audit skipped: no secrets declared for this file; secrets are never inferred
```

Guessing which inputs are sensitive would produce confident verdicts about the wrong
property. A skip does not fail the job, unless every file was skipped. It is counted in the
summary, so look there before you read a green job as "all files are fine".

## Scope

Verdicts cover **completion timing** against the declared secrets. Not power, not EM, not
cache, not microarchitectural state. The checker is not a formal proof. It is a syntactic
fan-in analysis including every enclosing `if`/`case` guard, so **within the supported subset** it
**over-approximates**: `constant-time` is conservative there, and `LEAKY` names the
reaching signals so a human can confirm rather than take it on faith.

A file the checker cannot read — one containing a submodule instantiation, a `for` loop,
`generate`, a `function`, or a macro — is reported as **`UNKNOWN — not checked`** in the
job summary, carries an error annotation, and fails the job with exit code 2 unless
`fail-on-unknown` is `false`. It is counted in the `unknown` output, never in `checked`,
and never rendered as constant-time.

> **Version 1.0 did not do this.** The job stayed green when a file could not be read, when
> a path matched no file, and when a secret was misspelt. It also used a ctbench that
> passed some leaky designs. Run the audit again on anything you relied on it for.

ctbench is pinned to a commit in `action.yml`, so a release of this action always gives the
same verdict for the same source.

## Development

```bash
pip install -r requirements-dev.txt
pytest tests -q && ruff check .
```

27 tests, run without a GitHub runner: the action is a Python script driven by `CTA_*`
environment variables precisely so it is testable. `action.yml` itself is parsed and
checked — every declared input must reach the script, and the declared outputs must match
what the script writes. The self-test workflow also runs the action *as a user would*,
against a deliberately leaky module, and asserts it finds exactly one leak.

## Proving this to someone who cannot see your RTL

This runs inside your CI, on your source. If you need a third party to believe the result
without receiving the RTL, that needs a proof bound to a commitment of a design that is
never disclosed — a commercial capability, not part of this action.

## Documentation

- [SCOPE.md](SCOPE.md) — what the action checks, and why `unknown` is counted
  separately from `checked`.

## Citation

[CITATION.cff](CITATION.cff) has the metadata, and GitHub renders a "Cite this
repository" button from it.

## Contributing

A workflow where the action behaves surprisingly is the most valuable report —
especially one where a file was reported as checked when it was not. Issues welcome
on [the repository](https://github.com/nickharris808/ct-audit-action).

<!-- portfolio:start -->
## Part of the hw-verify toolkit

Open tools for proving security properties of hardware and bounds checks.
They share one boundary: **everything open analyses a design you disclose in full.**

| Project | What it does |
|---|---|
| **▶ [Live demo](https://huggingface.co/spaces/nickh007/hw-verify)** | Constant-time checker in your browser — the real analyzer via Pyodide |
| [**Docs & overview**](https://huggingface.co/spaces/nickh007/hw-verify-site) | What the toolkit proves, and what it refuses to answer |
| [`hw-verify`](https://github.com/nickharris808/hw-verify) | One install, one command, all three checkers |
| [`ctbench`](https://github.com/nickharris808/ctbench) | Matched-pair constant-time RTL benchmark + [leaderboard](https://github.com/nickharris808/ctbench#the-leaderboard) |
| [`patchproof`](https://github.com/nickharris808/patchproof) | Prove a bounds-check fix eliminates *every* violating input |
| [`patchproof-verify`](https://github.com/nickharris808/patchproof-verify) | Re-check its certificates in Rust, with no shared code |
| [`ct-mask`](https://github.com/nickharris808/ct-mask) | First-order masking verification by two certificates |
| [`hw-verify-mcp`](https://github.com/nickharris808/hw-verify-mcp) | MCP server — the checkers, callable by AI agents |
| **`ct-audit-action`** (you are here) | GitHub Action — fail a PR on a leaky completion signal |
| [verdicts](https://huggingface.co/datasets/nickh007/hw-verify) · [witness paths](https://huggingface.co/datasets/nickh007/hw-verify-paths) | Two datasets: what each design is, and why |

**The commercial boundary.** Proving a property to a third party who never receives
the design — a verdict bound to a commitment of a design that stays hidden — is a
different problem and a commercial one. It is not in any of these packages.
<!-- portfolio:end -->

## License

Apache-2.0. See [LICENSE](LICENSE).
