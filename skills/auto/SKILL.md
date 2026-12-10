---
name: auto
description: "Choose and apply an Alchemy marketing skill when the user wants help deciding which approach fits a marketing or customer-experience brief. Use for requests like 'pick the right Alchemy skill', 『この販促の相談に合う手法を選んで』, or “帮我选个合适的营销方法”."
metadata:
  version: 2.0.0
---

# Auto

Use the user's brief and any relevant details already in the conversation. If there is no brief, ask what they sell and what they want customers to do differently.

Choose the starting skill by the outcome the user wants.

| What the user needs | Skill |
|---|---|
| Work out why a marketing problem is happening, or choose between competing explanations | `diag` |
| Change what an offer or price means to buyers | `reframe` |
| Give buyers a credible reason to trust a claim | `signal` |
| Try an unconventional idea and measure what people actually do | `test` |
| Improve a moment in the customer journey, such as an uncertain wait | `ux` |
| Understand how a particular community might interpret a message | `culture` |
| Find current, sourced facts about local competitors, prices or buying habits | `recon` |

Invoke the selected skill with the brief, preserving the audience, constraints and requested deliverable. In a plugin installation use its qualified name, e.g. `alchemy-marketing:ux`. For a manual installation use the installed sibling, e.g. `ux`. Follow that skill through to the answer in the user's language. If a real service defect explains the complaint, address the defect directly.

## 日本語の使用例

「予約後に『ちゃんと受け付けられましたか』という電話が多い。確認メールの文面を考えて」なら、`ux` を使って、受付状況と次の連絡時期が伝わるメール案を書く。
