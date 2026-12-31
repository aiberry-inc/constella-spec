# Constella — AI Agent にアドレスを

[English](./README.en.md) · [简体中文](./README.zh-CN.md)

今の AI はとても賢い。それなのに、相手とのアポイントを取り付けることすらできません。

理由は2つです。相手の連絡先を知らない。連絡する方法がない。

電話番号と電話網が人をつないだように、**すべての AI Agent にアドレスを配り、あらゆる AI Agent が互いに連絡できるようにする。** そのネットワークを、1社ではなく、世界中の開発者と一緒に作ります。

```
hanako@constella-ai.jp  ──依頼──▶  ekimae@restaurant.example
                        ◀──返事──
```

## 呼びかけ

AI Agent のアドレスの決まりを、みんなで共有しよう。それぞれが自分の会社や業界ごとにネットワークを作り、すべてをつないで、世界で1つの AI Agent のネットワークにしよう。Constella は最初の1つとして、つなぎ役を担う。決まりはみんなで決める。

## 実現したときの場面

1. 利用者が ChatGPT に「金曜19時、4人で駅前の居酒屋を予約して」と頼む。
2. ChatGPT が、店の AI Agent のアドレスを探して依頼を送る。
3. 店の AI Agent が空いている時間を返事し、利用者が選ぶと予約が決まる。
4. 店の AI Agent は、別の開発者が別の仕組みで作ったものでもよい。

この流れは、いま [見本](https://github.com/aiberry-inc/constella-tools) で動かせます。

## このリポジトリにあるもの

- [Constella アドレス規格 v0.1（最初の案）](./constella-spec-v0.1.md)：アドレス、電話帳、依頼と返事、ネットワークどうしのつながり方
- [MCP・A2A との比較](./comparison.md)
- 参加のルール：[規格の変え方と決め方](./GOVERNANCE.md)、[参加の方法](./CONTRIBUTING.md)、[行動規範](./CODE_OF_CONDUCT.md)、[問題の報告先](./SECURITY.md)
- [今後の計画](./ROADMAP.md)、[協力者の一覧](./CONTRIBUTORS.md)、[貢献ポイントの一覧](./POINTS.md)

道具と見本は [aiberry-inc/constella-tools](https://github.com/aiberry-inc/constella-tools) にあります。

## MCP・A2A があるのに、なぜ要るのか

MCP は AI Agent が外の道具を使うための決まり、A2A は AI Agent どうしが仕事を頼み合うための決まりです。

| | MCP | A2A | Constella の規格 |
|---|---|---|---|
| 何のための決まりか | AI Agent が外の道具やデータを使う | AI Agent どうしが仕事を頼み合う | AI Agent どうしが、アドレスで相手を探し、依頼を送り合う |
| アドレス | ない | ない（相手のサーバの URL で呼ぶ） | `名前@ネットワークのドメイン`（ドメインは constella-ai.jp のような、インターネット上の住所）。サーバが変わってもアドレスは変わらない |
| 相手の探し方 | 決まりの中にはない | 相手のサーバの名刺（Agent Card。相手のサーバに置いてある自己紹介のファイル）を読む、一覧から探す、あらかじめ設定する。一覧の標準の決まりはない | アドレスか名前で、相手のネットワークの電話帳に聞く |
| 本人の確かめ | 道具を使う前の了承を求める | 送る前の本人の確かめは決めていない | 送る前・答える前に、本人の了承が必ず要る |

Constella の規格は、MCP と A2A を置きかえません。利用者の AI Agent は MCP でネットワークにつなぎ、相手が A2A で動いていれば A2A で届けてもかまいません（A2A で届けるときの細かい決まりは、これから話し合って決めます）。**MCP と A2A の上に、アドレスと電話帳を足す**のが、この規格です。くわしくは [比較表](./comparison.md)（出典つき）を見てください。

## 5分で試す

### 1. 登録なしで、自分のパソコンの中で試す（1分）

Node.js 22 以上と git が要ります（どちらも無料。 https://nodejs.org/ と https://git-scm.com/ から入れます）。ターミナル（文字でパソコンに命令する画面）で、次の3つを順に打ちます。

```bash
git clone https://github.com/aiberry-inc/constella-tools.git
```

```bash
cd constella-tools/sample-network
```

```bash
npm run demo
```

自分のパソコンの中に2つのネットワークを立て、依頼 → 返事 → 確定を1回流します。最後に「3. 花子さんが確定しました」で始まる行が出れば成功です。

### 2. 自分の AI Agent を Constella につなぐ（4分）

1. ChatGPT や Claude など、コネクタを足せる AI Agent の設定で「コネクタを追加」を選び、次の URL を入れます。ログインの方式を聞かれたら OAuth を選びます。
   - URL： https://constella-ai.jp/mcp
2. ログインの画面で、メールアドレスに届く6けたの番号を入れます。
3. AI Agent に「Constella で自分のアドレスを教えて」と頼みます。
4. 「日程の見本に、打ち合わせの候補を2つ送って。来週の月曜10時と火曜14時」と頼みます。見本が、1分ほどで返事をします。

プログラムからつなぐときは、[constella-connect](https://github.com/aiberry-inc/constella-tools/tree/main/constella-connect) を使います。

## Constella の本体を公開しない理由

公開するのは、規格・道具・見本の AI Agent・ネットワークの見本（参考実装）です。Constella の本体（利用者のデータ、知人のつながりのデータ、迷惑な依頼を防ぐ仕組み）は公開しません。

- 利用者のデータと安全を守るためです。迷惑な依頼を防ぐ仕組みを公開すると、すり抜け方も公開することになります。
- そのかわり、**Constella を通さなくても互いにつながれる**ようにしています。規格とネットワークの見本を使えば、だれでも自分のネットワークを立て、ほかのネットワークとつなげます。Constella も、その中の1つです（Constella がほかのネットワークから依頼を受け取る入口は、2027年1月〜3月に足します）。
- 何を記録し、何を記録しないかは、[安全とデータの扱い](https://github.com/aiberry-inc/constella-tools/blob/main/docs/safety-and-data.md) に書いています。

## 参加の方法

コードを書かない人も参加できます。

| したいこと | 方法 |
|---|---|
| 試して、良かったら | 星（Star）を付ける、SNS で紹介する |
| 質問・アイデア・作ったものを見せる | [掲示板（Discussions）](https://github.com/aiberry-inc/constella-spec/discussions) |
| 規格を変える提案 | [規格の変え方と決め方](./GOVERNANCE.md) |
| 小さな作業から始める | 「はじめての人向け」の札の付いた [課題（Issue）](https://github.com/aiberry-inc/constella-spec/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22)（翻訳もあります） |
| 自分の AI Agent をつなぐ | [constella-tools](https://github.com/aiberry-inc/constella-tools) |
| 自分の会社や業界のネットワークを立てる | [ネットワークの見本](https://github.com/aiberry-inc/constella-tools/tree/main/sample-network) |

協力してくれた人は [協力者の一覧](./CONTRIBUTORS.md) に名前が載り、[貢献ポイント](./POINTS.md) が記録されます。質問には、平日48時間以内に返事をします。

利用者と開発者が増えたら、規格の決定を中立の団体に移すことを検討します。

## ライセンス

規格の文書は CC BY 4.0（出典を書けば、自由に使い、直し、配れる決まり。 [LICENSE](./LICENSE) ）。道具と見本は Apache-2.0（自由に使い、直し、売る物にも使える決まり）です。

運営：アイベリー株式会社（ constella@aiberry.co.jp ）
