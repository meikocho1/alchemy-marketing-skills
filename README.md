<div align="center">

<img src="./assets/icon.svg" width="112" height="112" alt="Alchemy Marketing Skills icon">

# Alchemy Marketing Skills

**Rory Sutherland's _psycho-logic_ as Claude skills**<br>
Solve the human perception, not just the engineering or economic metric.

[![Version](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fmeikocho1%2Falchemy-marketing-skills%2Fmain%2F.claude-plugin%2Fplugin.json&query=%24.version&label=version&color=f5b942)](./CHANGELOG.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude_Code-skills-d97757.svg)](https://code.claude.com/docs)

**English** · [日本語](./README.ja.md)

</div>

---

The logical fix is usually expensive, slow, and already done by every competitor. The psychological fix is usually cheap, fast, and unexploited. These skills make Claude attack marketing and product problems the way Rory Sutherland does in [_Alchemy_](https://www.goodreads.com/book/show/55165511-alchemy): reframe the meaning, send a costly signal, invert the obvious and test it, or redesign the felt moment.

## The skills

Start with a brief in Claude Code. `auto` picks a skill and uses it to answer.

```text
/alma:auto Customers keep asking if their booking went through. Write a confirmation message.
```

```mermaid
flowchart LR
    A[auto] -->|cause unclear| PL[diag]
    A -->|specific request| moves
    A -->|market question| research
    subgraph moves [Four moves]
        direction LR
        RF[reframe]
        CS[signal]
        CT[test]
        ED[ux]
    end
    subgraph research [Research layer]
        direction TB
        CC[culture] -->|hypotheses| MR[recon]
    end
    PL --> moves
    PL -.->|market in question| research
    research -.->|perception profile| moves
```

| Layer | Skill | What it does |
|---|---|---|
| Start here | [**auto**](./skills/auto/SKILL.md) | Chooses a skill from your brief and uses it to produce the requested result. |
| Diagnosis | [**diag**](./skills/diag/SKILL.md) | Works out what customers perceive and chooses a move. When the market itself is in question, it checks how local buyers read the signal first. |
| Research | [**culture**](./skills/culture/SKILL.md) | The perception-by-culture lens. Establishes how a specific region or subculture reads a signal — uncertainty avoidance, high/low context, trust locus, taboos — before you send it. |
| Research | [**recon**](./skills/recon/SKILL.md) | Live fieldwork. Structured web research in the local language — competitors' signals, price bands, trust sources, taboos — synthesised into a perception profile the four moves consume. |
| Move | [**reframe**](./skills/reframe/SKILL.md) | Change what something _means_ before changing what it _is_ — the cheapest lever. Renaming, recategorising, price / mental-accounting reframes, manufactured value. |
| Move | [**signal**](./skills/signal/SKILL.md) | Why expensive, wasteful, effortful, or self-deprecating actions build trust and desire. Guarantees, brand spend, price-as-quality, and the Pratfall Effect (the honest flaw). |
| Move | [**test**](./skills/test/SKILL.md) | "The opposite of a good idea can be a good idea." Generate ideas that don't sound logical, then validate them with cheap, reversible behavioural experiments — because people don't do what they say. |
| Move | [**ux**](./skills/ux/SKILL.md) | Fix the psychologically significant moment, not the logically significant metric. Uncertainty beats delay, occupied time beats idle time, peak-end beats average. |

Each skill's body is in English and includes a **日本語の使用例** (Japanese usage examples) section. Skill descriptions carry Japanese and Chinese trigger phrases, so Claude can match prompts in all three languages. A plain request does not always load the skill you expect; call it by name when you want a specific one. The seven specialist skills cross-check their advice against the wider canon (Kahneman, Cialdini, Byron Sharp, Maister, …) and web-search the named theory or case when you ask for evidence.

## Install

**As a plugin (recommended)**

```
/plugin marketplace add meikocho1/alchemy-marketing-skills
/plugin install alma@alchemy-marketing-skills
```

**Updating `alma`.** Run these in your terminal, then restart Claude Code. Your commands stay the same.

```sh
claude plugin marketplace update alchemy-marketing-skills
claude plugin update alma@alchemy-marketing-skills
```

**Updating from v1 or v2.** Refresh the marketplace in your terminal, then run `/reload-plugins` in Claude Code. The marketplace migrates your enabled plugin to `alma`. In saved commands, replace `/alchemy-marketing:` with `/alma:`. For v1 commands, also update the skill name using the [v2 name map](./CHANGELOG.md#200---2026-12-10).

```sh
claude plugin marketplace update alchemy-marketing-skills
```

**Manual installation.** Copy the folders under `skills/` to `~/.claude/skills/` or your project's `.claude/skills/`. Install all eight together to use `/auto`. You can also copy an individual specialist and call it directly, for example `/ux`.

## How it works

Claude loads a skill automatically when your request matches its `description`. Ask a normal marketing question and the relevant skill fires:

- _"The product's fine but nobody converts."_
- _"How do we make this feel premium without dropping the price?"_
- _"Why don't people trust us?"_
- _"The wait-time complaints are killing us."_

You can also invoke a specialist directly, for example `/alma:signal` for a credibility problem.

## Repository layout

```
.claude-plugin/    plugin.json and marketplace.json (plugin + marketplace manifests)
skills/<name>/     SKILL.md and evals/evals.json with English, Japanese and Chinese cases
optimize/          Scoring: plugin_cases.py for `claude plugin eval`; train.py and config.yaml for SkillOpt
assets/            icon.svg
```

## Measuring and optimizing the skills

Two harnesses read the same `skills/<name>/evals/evals.json`.

### With and without the plugin — `claude plugin eval`

`optimize/plugin_cases.py` turns the evals into cases for [`claude plugin eval`](https://code.claude.com/docs/en/plugin-evals) (Claude Code 2.1.269 or later). This scores the plugin as installed: Claude sees every skill description and decides for itself whether to load one. Each case also runs with no plugin, so the report shows what the skills add.

```
python3 optimize/plugin_cases.py                                                    # writes optimize/cases/ (gitignored)
claude plugin eval . --eval-dir optimize/cases --case auto-1 --runs 1 --no-publish  # start with one case
claude plugin eval . --eval-dir optimize/cases --tag reframe --no-publish           # one skill; the tags en / ja / zh select a prompt language
claude plugin eval . --eval-dir optimize/cases --model sonnet --no-publish          # every skill except recon
```

`--no-publish` keeps the report on your machine. Without it, Claude Code publishes the report to claude.ai when your account supports that.

- `Δ` is the score with the plugin minus the score without it. A case that scores the same in both arms is not measuring the skill.
- `fired` and `fired_any` are unscored. They report whether the case's own skill, or any skill of this plugin, was loaded.
- `routed` appears on cases with an `expected_skill` and reports whether that specialist was loaded. It is also unscored, and does not show whether `auto` was used on the way.
- By default each case runs three times per arm, so a full pass over the 137 default cases is 822 agent runs, plus the grading calls. Bound it with `--runs 1`, `--tag` or `--max-cost-usd`.
- `recon` needs web search, so it is left out unless you name it: run `python3 optimize/plugin_cases.py recon`, then add `--tag recon --allow-tools WebSearch WebFetch` to the eval command. Each run of the script replaces the generated cases, so run it again without arguments to get the default set back.

### One skill at a time — SkillOpt

`auto` calls other installed skills. Use the plugin eval above to measure its routing.

`optimize/train.py` scores or trains one skill against its `evals/evals.json` with [SkillOpt](https://github.com/microsoft/SkillOpt), with that `SKILL.md` forced in as the system prompt, using your local Claude Code login (`claude -p`). Clone SkillOpt next to this repo and install it editable into `../SkillOpt/.venv` (`pip install -e .` — the base config lives in the checkout), then:

```
../SkillOpt/.venv/bin/python optimize/train.py reframe --eval   # score the current SKILL.md on all of its evals
../SkillOpt/.venv/bin/python optimize/train.py reframe          # train; best_skill.md lands in optimize/runs/reframe/<timestamp>/
```

Each run makes a few hundred model calls. Measured at 20 evals per skill, scores moved by about ±0.03 (soft) between identical runs, so treat `best_skill.md` as a proposal to review, not a drop-in replacement. `recon` needs web search, which this harness does not allow, so its scores here are not meaningful; score it with `claude plugin eval` instead.

## Credit & disclaimer

The ideas, frameworks, and examples are drawn from the work of **Rory Sutherland** (Vice Chairman, Ogilvy UK) — chiefly his book _Alchemy: The Dark Art and Curious Science of Creating Magic in Brands, Business, and Life_, his TED talks, and his columns. This is an **unofficial, educational** project and is **not affiliated with or endorsed by** Rory Sutherland or Ogilvy. Read the book — it's better than any skill file.

Psycho-logic is for making real things better and surfacing real value. Signals should be honest, scarcity real, and reframes truthful. A trick that doesn't survive the customer finding out is a liability, not a tactic.

## Changelog

See [CHANGELOG.md](./CHANGELOG.md).

## License

[MIT](./LICENSE) © 2026 meiko.cho
