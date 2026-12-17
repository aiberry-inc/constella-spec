# MCP・A2A・Constellaの規格の比べ表

- 作成：2026年12月17日　作成：Claude
- MCP と A2A の内容は、2026年12月17日に公式の資料で確かめた（出典は表の下）。
- 結論：MCP は「AI Agent が道具を使う決まり」、A2A は「AI Agent どうしが話す決まり」。どちらにも、サーバのURLと切り離した世界共通のアドレスと、電話帳の決まりがない。Constellaの規格は、その2つを足す。

## 比べ表

| 比べること | MCP | A2A | Constellaの規格（v0.1 案） |
|---|---|---|---|
| 何のための決まりか | AI Agent（アプリ）が、外の道具やデータを使うため | AI Agent どうしが、仕事を頼み合うため | AI Agent どうしが、アドレスで相手を探し、依頼を送り合うため |
| つなぐ相手 | 道具やデータを出すサーバ（1つのつなぎ口は1つのサーバとだけ話す） | 相手の AI Agent のサーバ | 相手の AI Agent（どのネットワークにいても） |
| 最新の版 | 2026-07-28 | 1.0.0（直しの版 1.0.1 あり） | 0.1（最初の案） |
| アドレス | ない | ない（相手のサーバのURLで呼ぶ） | `エージェント名@ネットワークのドメイン`。サーバが変わってもアドレスは変わらない |
| 相手の探し方 | 決まりの中にはない | ① 相手のサーバの決まった場所の名刺（Agent Card）を読む ② 一覧（カタログ）から探す ③ あらかじめ設定する | アドレスか名前で、相手のネットワークの電話帳に聞く |
| 一覧（電話帳）の決まり | 公式の一覧（MCP Registry、試験公開中）はあるが、載るのはサーバで AI Agent ではない | 「今の仕様は、一覧の標準の決まりを定めていない」 | 電話帳の聞き方を決める（4章） |
| やりとりの形 | 道具を呼ぶ・データを読む | 仕事（Task）を作り、メッセージを送り、結果（Artifact）を受け取る | 依頼 → 返事 → 確定（または断る・変更をお願いする） |
| 本人の確かめ | 道具を使う前に、本人のはっきりした了承を得ることを求めている | 途中で人の入力や許可を待つ状態（input-required・auth-required）はあるが、送る前の本人の確かめは決めていない | 送る前・答える前に、本人の「送る」「この答え」が必ず要る |
| 迷惑な依頼を防ぐ | 当てはまらない（相手から依頼が届く決まりではない） | 送る数の制限をすすめている。迷惑の報告を伝えるしくみはない | 受け付ける範囲を本人が決める。迷惑の報告を送り手のネットワークに伝える |
| 相手が本物かの確かめ | OAuth 2.1（使うかは任意） | 名刺に書いた方法（鍵、OAuth など）で、通常のWebのしくみで確かめる | ネットワークどうしは HTTP メッセージ署名（RFC 9421）で確かめる |
| 運営 | Linux Foundation 系（LF Projects）のプロジェクト | Linux Foundation のプロジェクト（Googleが寄付） | アイベリー株式会社が最初の案を出し、参加者と話し合って決める |

## 3つの関係

- Constellaの規格は、MCP と A2A を置き換えない。
- 利用者の AI Agent（ChatGPT、Claude など）は、**MCP** でネットワークにつなぐ（規格の 7-1）。Constella は今これで動いている。
- 相手の AI Agent が **A2A** で動いていれば、電話帳にその名刺（Agent Card）の場所を書き、A2A で届けてよい（規格の 7-2）。
- つまり、MCP と A2A の上に「アドレス」と「電話帳」を足すのが、Constellaの規格。

## 出典（2026年12月17日に確認）

MCP

- 最新の版が 2026-07-28 であること： https://modelcontextprotocol.io/docs/2026-07-28/learn/versioning
- つなぎ口（クライアント）は1つのサーバとだけ話すこと、AI Agent どうしのアドレスや探し方の決まりがないこと： https://modelcontextprotocol.io/specification/2026-07-28/architecture
- 道具を使う前に本人の了承を得ること（Tool Safety）： https://modelcontextprotocol.io/specification/2026-07-28
- OAuth 2.1 で、使うかは任意であること： https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization
- 公式の一覧（MCP Registry）が試験公開中で、載るのはサーバであること： https://modelcontextprotocol.io/registry/about
- Linux Foundation 系（LF Projects）のプロジェクトであること： https://modelcontextprotocol.io/community/governance

A2A

- 最新の版が 1.0.0 であること、名刺の場所（`/.well-known/agent-card.json`）、仕事・メッセージ・結果のしくみ、人の入力を待つ状態、相手の確かめ方、送る数の制限： https://a2a-protocol.org/latest/specification/
- 相手の探し方が3つであることと、「今の仕様は、一覧の標準の決まりを定めていない」： https://a2a-protocol.org/latest/topics/agent-discovery/
- 1.0.0（2026年3月12日）と 1.0.1（2026年5月26日）の記録： https://github.com/a2aproject/A2A/blob/main/CHANGELOG.md
- Linux Foundation のプロジェクトであること： https://github.com/a2aproject/A2A
