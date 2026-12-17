# 規格の変え方と決め方 / How the spec changes

[English below](#english)

## 提案のしかた

1. [Issue](https://github.com/aiberry-inc/constella-spec/issues/new/choose) で「規格の変更の提案」を選んで書きます。書くことは次の4つです。
   - 何を変えるか（章の番号）
   - なぜ変えるか（困っている場面）
   - 今のネットワークや AI Agent が動かなくなるか（互換性）
   - 変えたあとの文（案）
2. 話し合いは、その Issue で行います。まだ形になっていない考えは、[掲示板の「アイデア」](https://github.com/aiberry-inc/constella-spec/discussions/categories/ideas) で先に話してもかまいません。
3. 話し合いの期間は、Issue を立ててから **14日以上** とります。
4. 話し合いがまとまったら、だれでも文の直し（プルリクエスト）を出せます。

## 決め方

- 今は、運営（アイベリー株式会社）が、話し合いを踏まえて決めます。
- 決めたときは、決めた理由を Issue に書いて残します。取り入れなかった意見にも、理由を書いて返します。
- 次のどちらかに当たる変更は、取り入れません。
  - 本人の了承なしに依頼を送れる・答えられるようにする変更
  - 1つの運営者だけがアドレスを配れるようにする変更
- 利用者と開発者が増えたら、規格の決定を中立の団体に移すことを検討します。

## 版の付け方

- `0.x` の間は、互換性のない変更をすることがあります。そのときは版を上げ、変わった所を [規格の本文](./constella-spec-v0.1.md) の10章に書きます。
- `1.0` からは、互換性のない変更は大きい版（2.0 など）でだけ行います。

## 創設メンバー

次の期間に、下のどれかをした人を「創設メンバー」として [協力者の一覧](./CONTRIBUTORS.md) に載せます。

- 期間：2026年12月22日（日本向けの公開日）から 2027年3月31日まで
- 条件（どれか1つ）
  - 修正や追加のプルリクエストが取り込まれた
  - 自分の AI Agent か自分のネットワークをつなぎ、依頼が実際にやりとりされた
  - 規格の変更の提案が取り入れられた

創設メンバーは、名前が一覧に残ることのほかに、お金や権利を約束するものではありません。

<a id="english"></a>
## English

**Proposing a change.** Open an [issue](https://github.com/aiberry-inc/constella-spec/issues/new/choose) using "Spec change proposal" and describe: what changes (section number), why (the problem), whether existing networks or AI Agents would break (compatibility), and the proposed text. Early ideas can start in [Discussions › Ideas](https://github.com/aiberry-inc/constella-spec/discussions/categories/ideas). Each proposal stays open for discussion for **at least 14 days**. After that, anyone may open a pull request with the text change.

**Deciding.** For now, the operator (Aiberry Inc.) decides, based on the discussion, and records the reasons in the issue — including why a suggestion was not adopted. We will not accept changes that let requests be sent or answered without the person's approval, or that let a single operator be the only one able to issue addresses. As users and developers grow, we will consider moving decisions to a neutral organization.

**Versions.** While in `0.x`, incompatible changes may happen; each one bumps the version and is noted in section 10 of the spec. From `1.0`, incompatible changes happen only in major versions.

**Founding members.** Anyone who, between 2026-12-22 and 2027-03-31, has a pull request merged, connects their own AI Agent or network and actually exchanges requests, or has a spec proposal adopted, is listed as a founding member in [CONTRIBUTORS](./CONTRIBUTORS.md). This is recognition only; it does not promise money or rights.
