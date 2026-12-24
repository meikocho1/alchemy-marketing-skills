# Changelog

All notable changes to this project are documented in this file.
Format based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow [Semantic Versioning](https://semver.org/).

## [3.0.2] - 2026-12-24

### Fixed
- `ux`: progress indicators should show real progress. The skill previously allowed slightly padded progress, which contradicted the rule that signals must be honest.

### Changed
- Specialist skills: replaced the industry examples with moving, repair, renovation, rental housing and healthcare. Two `culture` evals and one `recon` eval use the new industries too, so their scores are not comparable with 3.0.1.
- `README.md`: no longer claims that every prompt loads the right skill, and suggests calling a skill by name when you want a specific one.
- `README.md`: the `claude plugin eval` examples now pass `--no-publish`. Without it, Claude Code publishes the report to claude.ai by default when the account supports that.
- `README.md`: added update steps for existing `alma` installs, a one-case trial run, exact case counts and what `routed` measures, matching `README.ja.md`.

## [3.0.1] - 2026-12-14

### Fixed
- `signal`: when recommending a guarantee, explain how customers can claim it, what recourse they have if the business fails to deliver, and what that costs the business.

### Changed
- [日本語 README](./README.ja.md): 予約後の案内を例に `/alma:auto` の入力と回答を紹介。8つのスキルの選び方と、評価を1件から試す手順、各指標で判断できる範囲を追記しました。

## [3.0.0] - 2026-12-10

The Claude Code plugin is now `alma`. Use `/alma:auto` for automatic routing or call a specialist directly, for example `/alma:ux`. To migrate an existing install, refresh the marketplace and run `/reload-plugins`. Update saved commands to use the new prefix. [日本語の更新手順](./README.ja.md#インストール) · [English instructions](./README.md#install)

## [2.0.0] - 2026-12-10

Claude Code で `/alchemy-marketing:auto 相談内容` と入力すると、相談に合うスキルを選んで回答します。既存の7スキルは次の名前で直接呼び出せます。

| v1 | v2 | Purpose |
|---|---|---|
| `psycho-logic` | `diag` | Diagnose the customer problem |
| `reframing` | `reframe` | Change how buyers perceive value |
| `costly-signaling` | `signal` | Build trust with credible commitments |
| `counterintuitive-tests` | `test` | Test an unconventional idea |
| `experience-design` | `ux` | Improve the customer journey |
| `cultural-context` | `culture` | Understand local interpretations |
| `market-recon` | `recon` | Research current market evidence |

The plugin ID is still `alchemy-marketing@alchemy-marketing-skills`. Update saved slash commands, skill paths and eval tags to use the v2 names. For manual installs, replace the v1 skill folders with the corresponding v2 folders and include `auto` for automatic routing.

## [1.4.0] - 2026-11-11

`psycho-logic` にリサーチ層への振り分け（Step 0）を追加。`claude plugin eval` でプラグインなしと比べて採点するためのケース生成スクリプトを追加し、中国語の評価を各スキル 2 件追加。

### Added
- `optimize/plugin_cases.py`: generates `claude plugin eval` cases from every `evals/evals.json`, so the plugin is scored as installed (Claude decides whether to load a skill) against a no-plugin baseline. Each case carries two unscored trigger indicators, `fired` and `fired_any`, and is tagged by skill and prompt language. `market-recon`, which the SkillOpt harness cannot score, runs here with web search granted (`--allow-tools WebSearch WebFetch`).
- Evals: two Chinese prompts per skill — the descriptions carried Chinese trigger phrases, but no eval was in Chinese — and a `psycho-logic` case for a campaign reused in another country. Each skill now has 22 evals; `psycho-logic` has 23.

### Changed
- `psycho-logic`: new step 0 — when the problem is tied to a specific market, establish how that market reads the signal (`cultural-context`, `market-recon`) before choosing a move. `cultural-context` already called itself the router's Step 0, but the router never mentioned the research layer. `Related skills` now lists both. README diagram and skills table updated to match.

### Fixed
- `psycho-logic` eval 2: the assertion "Triggers on casual, illogical-framed phrasing" could not be graded from an answer. It now checks the answer itself; triggering is measured by the `fired` graders instead.

## [1.3.0] - 2026-11-11

評価セットを各 20 件に拡充し、[SkillOpt](https://github.com/microsoft/SkillOpt) で Skill を測定・学習する `optimize/` を追加。学習結果のうち人がレビューして妥当と判断した 2 点だけを反映。README を英語・日本語の 2 ファイルに分け、アイコンを追加。

### Added
- `assets/icon.svg`: project icon, shown in the README header.
- `README.ja.md`: the Japanese README, split out of the bilingual `README.md`.
- README: a diagram of how the router, research layer and four moves fit together, links from the skills table to each `SKILL.md`, and a repository layout section.
- `optimize/train.py` + `optimize/config.yaml`: score (`--eval`) or train one skill with SkillOpt. The model under test answers each eval with only that SKILL.md loaded (personal settings excluded); an LLM judge checks every assertion.
- Evals expanded from 2 to 20 per skill (4 Japanese prompts and 3 boundary cases each).

### Changed
- `README.md` is now English only, with a language switch to `README.ja.md`. No content was removed.
- `metadata.version` in every `SKILL.md` follows the plugin version (1.3.0).
- `marketplace.json`: dropped `metadata.repository`, an unknown field that `claude plugin validate` warned about and Claude Code ignores.
- `reframing`: new step 0 — check whether the problem is meaning or trust before reframing; hand trust problems to `costly-signaling`. (Proposed by SkillOpt, kept after review.)
- `psycho-logic`: new step 7 — end with a cheap, reversible next move or a narrowing question, not just a diagnosis. (Proposed by SkillOpt, kept after review.)
- Eval assertions no longer require naming or handing off to a sibling skill (skills are scored in isolation), and boundary cases no longer penalize answering an out-of-scope question correctly — for every skill except `market-recon`, which is not scored (its evals still assume live web research).

## [1.2.0] - 2026-07-15

日本語・中国語トリガー追加、著名理論との相互チェック＆リサーチ指示、存在しない外部スキル参照の明示、README のリンク修正と 7 スキル対応。

### Added
- Japanese and Chinese trigger phrases in every skill description (all 7 skills), so 日本語 / 中文 prompts fire the skills as reliably as English ones.
- **Cross-check against the canon** section in every skill: recommendations are sanity-checked against established theory — Kahneman (System 1/2, peak-end, WYSIATI), Kahneman & Tversky (prospect theory), Cialdini (*Influence*, contrast), Ariely, Byron Sharp (*How Brands Grow*, the evidence-based counterweight), Thaler (mental accounting), Thaler & Sunstein (*Nudge*), Ries & Trout (*Positioning*), Zahavi (handicap principle), Spence (signalling theory), Veblen, Aronson (pratfall effect and its competence caveat), Samuelson (revealed preference), Schwartz (*The Paradox of Choice*), Taleb (barbell), Maister (waiting lines), Don Norman, Hofstede + Hall + Erin Meyer (cultural dimensions, with the ecological-fallacy caveat), Steve Blank — with an instruction to name and justify any contradiction instead of silently averaging.
- Research instruction: when a claim is load-bearing or the user asks for evidence or fresh examples, the skill web-searches the named theory/case and cites the source instead of relying on memory.
- README: `cultural-context` and `market-recon` added to the skills tables (EN/JA) — they shipped in 1.1.0 but the README was never updated.
- This changelog, linked from the README.

### Changed
- References to external skills (`marketing-psychology`, `ab-testing`) are now marked "separate plugin — only if installed", so Claude doesn't try to invoke skills this plugin doesn't ship.
- `psycho-logic` description trimmed (routing detail already lives in the body) to stay under the 1024-character description limit after adding the new trigger phrases.

### Fixed
- README: the Goodreads link pointed at the wrong book — ID `42755477` resolves to an unrelated title ("Ben, Mona Lisa"). Now points to Rory Sutherland's *Alchemy* (`55165511`).
- README: the Claude Code docs badge now links to the canonical `https://code.claude.com/docs` (the old `docs.claude.com` URL only worked via redirect).

## [1.1.0]

地域・文化リサーチ層を追加。

### Added
- Region/culture research layer: `cultural-context` (how a market reads a signal — the perception-by-culture lens) and `market-recon` (live, sourced fieldwork on the target market in the local language).

## [1.0.0]

初版リリース。

### Added
- Initial release: `psycho-logic` (router), `reframing`, `costly-signaling`, `counterintuitive-tests`, `experience-design` — each with a bilingual body and eval cases.
