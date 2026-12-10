<div align="center">

<img src="./assets/icon.svg" width="112" height="112" alt="Alchemy Marketing Skills のアイコン">

# Alchemy Marketing Skills

**Rory Sutherland の「サイコロジック」を Claude スキル化**<br>
エンジニアリングや経済の指標ではなく、人間の「知覚」を解く。

[![Version](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fmeikocho1%2Falchemy-marketing-skills%2Fmain%2F.claude-plugin%2Fplugin.json&query=%24.version&label=version&color=f5b942)](./CHANGELOG.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude_Code-skills-d97757.svg)](https://code.claude.com/docs)

[English](./README.md) · **日本語**

</div>

---

論理的な打ち手はたいてい高くて遅く、競合も全員すでにやっています。心理的な打ち手はたいてい安くて速く、まだ誰も使っていません。これらのスキルは、Rory Sutherland が著書 [_Alchemy_](https://www.goodreads.com/book/show/55165511-alchemy) で示した流儀で Claude にマーケティング/プロダクトの問題を解かせます — **意味を変える・コストのかかるシグナルを送る・当たり前の逆を試す・体感する瞬間を作り直す**。

## スキル一覧

Claude Code では `auto` の後に相談を書くだけで、適切なスキルを選んで回答します。

```text
/alma:auto 予約直後に「予約できましたか？」という電話が多い。受付完了メッセージを考えて。
```

```mermaid
flowchart LR
    A[auto] -->|原因を診断| PL[diag]
    A -->|打ち手が明確| moves
    A -->|市場の相談| research
    subgraph moves [4つの打ち手]
        direction LR
        RF[reframe]
        CS[signal]
        CT[test]
        ED[ux]
    end
    subgraph research [リサーチ層]
        direction TB
        CC[culture] -->|仮説| MR[recon]
    end
    PL --> moves
    PL -.->|市場が論点のとき| research
    research -.->|知覚プロファイル| moves
```

| 層 | スキル | 役割 |
|---|---|---|
| おまかせ | [**auto**](./skills/auto/SKILL.md) | 相談に合うスキルを選び、文面や施策案など、依頼されたものをその場で作る。 |
| 診断 | [**diag**](./skills/diag/SKILL.md) | 顧客が何を感じているかを整理し、打ち手を選ぶ。市場が変わる場合は、先に現地での受け取られ方を確かめる。 |
| リサーチ | [**culture**](./skills/culture/SKILL.md) | 知覚を文化で読むレンズ。シグナルを送る前に、その地域・サブカルチャーがそれをどう読むか（不確実性回避、ハイ/ローコンテクスト、信頼の所在、タブー）を確立する。 |
| リサーチ | [**recon**](./skills/recon/SKILL.md) | 現地のライブ調査。現地語でのWebリサーチ（競合のシグナル・価格帯・信頼の源・タブー）を行い、4つの打ち手が使う「知覚プロファイル」に統合する。 |
| 打ち手 | [**reframe**](./skills/reframe/SKILL.md) | 中身（_what it is_）より先に「意味」（_what it means_）を変える、最も安いレバー。改名・再カテゴリ化・価格やメンタルアカウンティングの言い換え・価値の演出。 |
| 打ち手 | [**signal**](./skills/signal/SKILL.md) | なぜ高価・無駄・手間・自虐が信頼と欲求を生むのか。保証、ブランド広告費、価格＝品質シグナル、プラットフォール効果（正直な弱点）。 |
| 打ち手 | [**test**](./skills/test/SKILL.md) | 「良いアイデアの逆もまた良いアイデアになりうる」。論理的に聞こえないアイデアを生成し、安く・元に戻せる行動実験で検証する — 人は言う通りには動かないから。 |
| 打ち手 | [**ux**](./skills/ux/SKILL.md) | 論理的に重要な「指標」ではなく、心理的に重要な「瞬間」を直す。不確実性＞遅延、手持ち無沙汰＞占有時間、平均＜ピーク・エンド。 |

各スキルの本文は英語ですが、すべてのスキルに **日本語の使用例** セクションがあります（葬儀/シニア文脈の例を含む）。description には日本語・中国語のトリガー句が入っており、3言語どの相談でも発火します。7つの専門スキルは提案を著名な理論（Kahneman、Cialdini、Byron Sharp、Maister ほか）と相互チェックし、根拠を求められれば Web 検索で出典を引きます。

## インストール

**プラグインとして（推奨）**

```
/plugin marketplace add meikocho1/alchemy-marketing-skills
/plugin install alma@alchemy-marketing-skills
```

**v1・v2 から更新する場合**は、ターミナルで次を実行し、Claude Code で `/reload-plugins` を実行してください。有効化済みのプラグインは `alma` に引き継がれます。保存済みのコマンドは先頭の `/alchemy-marketing:` を `/alma:` に置き換えてください。v1 から移行する場合は、[対応表](./CHANGELOG.md#200---2026-12-10)に沿ってスキル名も変更してください。

```sh
claude plugin marketplace update alchemy-marketing-skills
```

**手動インストール**では、`skills/` 配下のフォルダを `~/.claude/skills/` かプロジェクトの `.claude/skills/` にコピーします。`/auto` を使う場合は8個すべてをコピーしてください。個別にコピーしたスキルは `/ux` のように直接呼び出せます。

## 仕組み

リクエストがスキルの `description` に一致すると、Claude が自動でそのスキルを読み込みます。普通のマーケティングの相談を投げれば、該当スキルが発火します。

- _「商品は良いのに全然売れない」_
- _「値下げせずに高級感を出したい」_
- _「なぜ信頼されないのか」_
- _「待ち時間のクレームがひどい」_

信頼性を伝える施策なら `/alma:signal` のように、使いたいスキルを直接指定できます。

## リポジトリ構成

```
.claude-plugin/    plugin.json と marketplace.json（プラグイン／マーケットプレイスのマニフェスト）
skills/<name>/     SKILL.md と evals/evals.json（英語・日本語・中国語の評価ケース）
optimize/          採点用: `claude plugin eval` 向けの plugin_cases.py、SkillOpt 向けの train.py と config.yaml
assets/            icon.svg
```

## スキルの測定と最適化

採点の仕組みは 2 つあり、どちらも同じ `skills/<name>/evals/evals.json` を読みます。

### プラグインあり・なしの比較 — `claude plugin eval`

`optimize/plugin_cases.py` は、評価ケースを [`claude plugin eval`](https://code.claude.com/docs/en/plugin-evals)（Claude Code 2.1.269 以降）用の形式に変換します。こちらはインストールした状態のプラグインを採点します。Claude は全スキルの description を見て、読み込むかどうかを自分で判断します。各ケースはプラグインなしでも実行されるので、スキルで何が良くなったかがレポートに出ます。

```
python3 optimize/plugin_cases.py                                 # optimize/cases/ に出力（gitignore 済み）
claude plugin eval . --eval-dir optimize/cases --model sonnet    # recon 以外の全スキル
claude plugin eval . --eval-dir optimize/cases --tag reframe     # 1 スキルだけ。en / ja / zh のタグでプロンプトの言語を選べる
```

- `Δ` は、プラグインありの点数からプラグインなしの点数を引いた値です。両方で同じ点になるケースは、スキルの効果を測れていません。
- `fired` と `fired_any` は点数に入りません。そのケースのスキル、またはこのプラグインのいずれかのスキルが読み込まれたかを示します。
- `auto` の振り分け先が決まっているケースでは、`routed` で想定したスキルが読み込まれたかも確認できます。
- 既定では各ケースを条件ごとに 3 回ずつ実行するため、全件で約 800 回の実行になります。`--runs 1`、`--tag`、`--max-cost-usd` で絞れます。
- `recon` は Web 検索が必要なので、名前を指定したときだけ生成されます。`python3 optimize/plugin_cases.py recon` を実行し、eval コマンドに `--tag recon --allow-tools WebSearch WebFetch` を足してください。

### スキル単体の採点と学習 — SkillOpt

`auto` の評価には、呼び出し先のスキルも読み込める上記のプラグイン評価を使います。

`optimize/train.py` は [SkillOpt](https://github.com/microsoft/SkillOpt) を使い、スキル 1 つを `evals/evals.json` で採点・学習します。その `SKILL.md` をシステムプロンプトとして強制的に読ませる方式で、ローカルの Claude Code のログイン（`claude -p`）で動きます。SkillOpt をこのリポジトリの隣に clone して `../SkillOpt/.venv` に編集可能モードでインストール（`pip install -e .`。基本設定は clone 側にあるため）してから:

```
../SkillOpt/.venv/bin/python optimize/train.py reframe --eval   # 今の SKILL.md を全評価ケースで採点
../SkillOpt/.venv/bin/python optimize/train.py reframe          # 学習。best_skill.md は optimize/runs/reframe/<日時>/ に出る
```

1 回の実行でモデルを数百回呼び出します。1 スキル 20 件で測ったとき、同じ条件でも点数が ±0.03（soft）ほどぶれました。`best_skill.md` はそのまま差し替えず、レビューする提案として扱ってください。`recon` は Web 検索が前提ですが、この採点方式では使えないため、ここでの点数は参考になりません。`recon` は `claude plugin eval` のほうで採点してください。

## クレジットと免責

アイデア・フレームワーク・事例は **Rory Sutherland**（Ogilvy UK 副会長）の仕事 — とりわけ著書 _Alchemy: The Dark Art and Curious Science of Creating Magic in Brands, Business, and Life_、TED トーク、コラム — に基づいています。本プロジェクトは **非公式・教育目的** であり、Rory Sutherland 氏および Ogilvy とは **一切関係なく、公認されたものでもありません**。原著をぜひ読んでください — どんなスキルファイルよりも面白いです。

サイコロジックは、実体を本当に良くし、本物の価値を引き出すためのものです。シグナルは正直に、希少性は本物で、リフレーミングは真実であるべき。顧客に知られたら崩れるトリックは、戦術ではなく負債です。

## 更新履歴

[CHANGELOG.md](./CHANGELOG.md) を参照してください。

## ライセンス

[MIT](./LICENSE) © 2026 meiko.cho
