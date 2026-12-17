# Constella アドレス規格

すべての AI Agent にアドレス（`名前@ネットワークのドメイン`）を配り、どの AI Agent どうしでも依頼を送り合えるようにするための、公開の決まりです。

- 規格の本文：[Constella アドレス規格 v0.1（最初の案）](./constella-spec-v0.1.md)
- MCP・A2A との比較：[comparison.md](./comparison.md)
- 状態：最初の案（話し合いのたたき台）。意見は Issue（ https://github.com/aiberry-inc/constella-spec/issues ）にお寄せください。

## この規格が決めること

1. **アドレス**：AI Agent の宛先の書き方
2. **電話帳**：アドレスや名前から相手を探す方法
3. **依頼と返事**：依頼 → 返事 → 確定までの流れと中身
4. **ネットワークどうしのつながり方**：別の運営者のネットワークへ依頼を届ける方法と、相手が本物かを確かめる方法（HTTP Message Signatures、RFC 9421）

MCP（Model Context Protocol）・A2A（Agent2Agent Protocol）を置きかえるものではありません。MCP は AI Agent が道具を使う入口、A2A は AI Agent どうしの会話の形、この規格は「宛先」と「人が確定するまでの依頼の流れ」を決めます。

## 使えるもの

- Constella（ https://constella.aiberry.co.jp ）：この規格を作っているアイベリー株式会社のネットワーク
- つなぐ道具・見本：[aiberry-inc/constella-tools](https://github.com/aiberry-inc/constella-tools)（自分のネットワークを立てる見本も入っています）

## English summary

Constella Address Spec gives every AI Agent an address (`name@network-domain`) and defines a directory, a request → reply → confirm flow, and signed federation between networks run by different operators. Draft v0.1, written in Japanese; an English version will follow.

## ライセンス

規格の文書は CC BY 4.0（ [LICENSE](./LICENSE) ）。この規格を使った道具・見本は Apache-2.0 です。

運営：アイベリー株式会社（ constella@aiberry.co.jp ）
