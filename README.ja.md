<div align="center">

<img src="./assets/icon.svg" width="112" height="112" alt="Alchemy Marketing Skills のアイコン">

# Alchemy Marketing Skills

**お客様の「高い」「信用できない」「待つのが不安」から、次の一手を考える。**<br>
Rory Sutherland の『Alchemy』に着想を得た、Claude Code 用の8つのマーケティングスキルです。

[![Version](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fmeikocho1%2Falchemy-marketing-skills%2Fmain%2F.claude-plugin%2Fplugin.json&query=%24.version&label=version&color=f5b942)](./CHANGELOG.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude_Code-skills-d97757.svg)](https://code.claude.com/docs)

[English](./README.md) · **日本語**

</div>

---

予約直後に「予約できましたか？」という電話が相次いだら、折り返しを早める前に、完了画面を見直してみましょう。「予約は取れたか」「次はいつ連絡が来るか」の両方が伝わっていますか？

商品やサービスをお客様がどう受け取るかに注目するのが、[_Alchemy_](https://www.goodreads.com/book/show/55165511-alchemy) の「サイコロジック」です。相談に応じて、接客の文面、施策案、効果を確かめる実験計画などを作ります。

## インストール

Claude Code で次のコマンドを順に実行します。

```text
/plugin marketplace add meikocho1/alchemy-marketing-skills
/plugin install alma@alchemy-marketing-skills
```

### まずは `/alma:auto` で相談する

**困っていること・守れる条件・作ってほしいもの**を伝えてください。`auto` が専門スキルを選び、回答まで作ります。相談内容がない場合は、扱っている商品や、お客様にどう行動してほしいかを先に尋ねます。

**入力例**（[評価ケース `auto-1`](./skills/auto/evals/evals.json)をもとに作成）

```text
/alma:auto 予約枠を確保した直後に「予約できましたか？」という電話が多いです。翌日の正午までには担当者が連絡します。予約直後に表示するメッセージを2文で書いてください。
```

**回答例**

> ご予約を承りました。明日の正午までに担当者よりご連絡いたします。

この例では `ux` を使い、予約の成立と次の連絡時期を伝えます。まだ仮受付なら「ご予約を承りました」とは書かず、確定までの手順を案内します。予約が実際に記録されていない場合は、不具合の修正が先です。

<details>
<summary>インストール済みのプラグインの更新と手動インストール</summary>

**すでに `alma` を使っている場合**は、ターミナルで次を実行し、Claude Code を再起動してください。`/alma:auto` などのコマンドはそのまま使えます。

```sh
claude plugin marketplace update alchemy-marketing-skills
claude plugin update alma@alchemy-marketing-skills
```

**v1・v2 から更新する場合**は、ターミナルで次を実行し、Claude Code で `/reload-plugins` を実行してください。有効化済みのプラグインは `alma` に引き継がれます。保存済みのコマンドは先頭の `/alchemy-marketing:` を `/alma:` に置き換えてください。v1 から移行する場合は、[対応表](./CHANGELOG.md#200---2026-12-10)に沿ってスキル名も変更してください。

```sh
claude plugin marketplace update alchemy-marketing-skills
```

**手動インストール**では、`skills/` 配下のフォルダを `~/.claude/skills/` かプロジェクトの `.claude/skills/` にコピーします。`/auto` を使う場合は8個すべてをコピーしてください。個別にコピーしたスキルは `/ux` のように直接呼び出せます。

</details>

## スキル一覧

迷ったら `/alma:auto`、目的が決まっていれば `/alma:signal` のように直接指定できます。

| こんな相談なら | スキル | 回答の例 |
|---|---|---|
| どの手法が合うか、選ぶところから任せたい | [**auto**](./skills/auto/SKILL.md) | 専門スキルを選び、依頼された文面や施策案を作成 |
| 無料体験が有料契約につながらない。何が原因？ | [**diag**](./skills/diag/SKILL.md) | 考えられる原因と、見分けるためにまず確かめること |
| 修理の内容は伝わっているのに、料金が割高に見える | [**reframe**](./skills/reframe/SKILL.md) | 買い替え費用と比較できる見積もりの文面 |
| 無料修理の約束を本当に守るのか疑われる | [**signal**](./skills/signal/SKILL.md) | 保証の対象・請求方法に加え、修理できない場合の返金条件を明記した保証書案（返金に対応できる場合） |
| 競合と同じ割引をやめて、逆の案を小さく試したい | [**test**](./skills/test/SKILL.md) | 比較する2案と、実際の購入行動で判断する検証計画 |
| 予約が取れているのに、確認の電話が多い | [**ux**](./skills/ux/SKILL.md) | 予約状況と次の連絡時期がわかる完了メッセージ |
| この広告の冗談は、別の地域でも同じ意味に伝わる？ | [**culture**](./skills/culture/SKILL.md) | 受け取り方の仮説と、現地の人に確認したい点 |
| 台北の自転車修理店が今掲げている料金と保証を、出典付きで調べたい | [**recon**](./skills/recon/SKILL.md) | 現地語の情報源に基づく比較と、確認できなかった点（Web検索が必要） |

## 仕組み

各スキルの本文は英語で、すべてに**日本語の使用例**があります。`description` には英語・日本語・中国語の相談例があり、Claude はその説明をもとにスキルを選びます。自然文だけでは意図したスキルが選ばれないこともあります。

地域や世代によって受け取り方が変わりそうなときは、`culture` で仮説を立て、`recon` で現地の情報と照らし合わせます。Web検索が使えない場合は、相場や競合の最新情報を確認済みとして扱わないでください。

図はスキルの組み合わせ例です。矢印の順にすべてのスキルが自動実行されるわけではありません。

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

7つの専門スキルには、提案を行動経済学やマーケティングの理論と照らし合わせる手順があります。根拠を確認したい場合は、相談に「出典と、まだ仮説の部分を分けてください」と添えてください。

## リポジトリ構成

```
.claude-plugin/    plugin.json と marketplace.json（プラグイン／マーケットプレイスのマニフェスト）
skills/<name>/     SKILL.md と evals/evals.json（英語・日本語・中国語の評価ケース）
optimize/          採点用: `claude plugin eval` 向けの plugin_cases.py、SkillOpt 向けの train.py と config.yaml
assets/            icon.svg
```

## スキルの測定と最適化

**使うだけなら、ここから先の作業は不要です。** 開発時は、スキルの選択も含めて比べるなら `claude plugin eval`、専門スキルの本文を改善するなら SkillOpt を使います。どちらも `skills/<name>/evals/evals.json` を読みます。

### プラグインあり・なしの比較 — `claude plugin eval`

リポジトリのルートで、まずは予約例に対応する `auto-1` だけを試せます。冒頭の例と違い、評価では `/alma:auto` を指定せず、自然文の相談から Claude がスキルを選ぶかも確認します。

1行目の [`plugin_cases.py`](./optimize/plugin_cases.py) はケースを生成するだけです。2行目の [`claude plugin eval`](https://code.claude.com/docs/en/plugin-evals)（Claude Code 2.1.269 以降）でモデルを呼び出し、プラグインあり・なしの回答を比較します。`--no-publish` はレポートの公開を止める指定です。

```sh
python3 optimize/plugin_cases.py
claude plugin eval . --eval-dir optimize/cases --case auto-1 --runs 1 --no-publish
```

評価ケースは全159件です。既定では Web 検索が必要な `recon` の22件を除いた137件を生成します。ケース数も実行回数も絞らない場合、**137件 × 2条件 × 3回 = 822回**の回答生成に加え、採点にもモデルを使います。`--case auto-1` を `--tag reframe` や `--tag ja`（ほかに `en`、`zh`）に替えると、スキルや言語で絞れます。費用を抑えるには `--runs 1` や `--max-cost-usd` を使ってください。

**レポートの読み方**

- `Δ` はプラグインありの得点から、なしの得点を引いた値です。差がゼロなら、その設問と採点基準では差が出なかったという意味です。実際の売上や問い合わせ率の変化は別途検証してください。
- `fired` は対象スキル名、`fired_any` は8つのうちいずれかのスキル名が `Skill` ツールの呼び出しに現れたかを示します。
- `routed` は `expected_skill` があるケースで、想定した専門スキル名が呼び出しに現れたかを示します。たとえば `auto-1` なら `alma:ux` と `ux` の両方が該当します。`auto` を経由したか、依頼どおりの回答になったかまでは判定しません。既定の比較では、これらの呼び出し指標は得点に含まれません。

**`recon` を評価する場合**は、Web 検索とページ取得を許可します。生成コマンドを実行するたびに `optimize/cases/` の生成済みケースが入れ替わるため、通常の評価に戻すには引数なしで再生成してください。

```sh
python3 optimize/plugin_cases.py recon
claude plugin eval . --eval-dir optimize/cases --tag recon --runs 1 --no-publish --allow-tools WebSearch WebFetch
```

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
