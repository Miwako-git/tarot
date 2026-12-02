# 🃏 関西弁AIタロット占いアプリ

全78枚のタロットカードを使って、質問に合わせた関西弁の鑑定文をAIが書いてくれるWebアプリです。

👉 **アプリ：** https://miwako-git.github.io/tarot/

<sub>English summary at the bottom.</sub>

---

## なぜ作ったか

タロットのカードが表すのは抽象的な「概念」です。カードの解説をそのまま読んでも、目の前の個別の悩みとは噛み合わず、答えがチグハグになりがちでした。

そこで、カードの意味と質問内容をAI（Gemini）に渡し、カードの概念を悩みの実情に結びつけた鑑定文を作ってもらう仕組みにしました。占いを身近に感じてもらえるよう、文章はすべてフレンドリーな関西弁にしています。

## できること

- **1枚引き**：質問に対して1枚のカードで鑑定
- **3枚引き**：テーマを選んで3枚で鑑定
  - 過去・現在・未来
  - 状況・障害・アドバイス
  - 心・体・魂
  - Yes/No・理由・アドバイス
- **正位置・逆位置**：カードの向きもランダムに決まり、意味が変わります
- **AI鑑定**：引いたカードの意味と質問をもとに、Geminiが関西弁で200〜300文字の鑑定文を書きます
- 質問を空欄にすると「今日の私へのメッセージ」として占います

## しくみ

```
ブラウザ（このリポジトリ）
   ↓ カード・向き・質問を送る
Cloudflare Workers（中継サーバー）
   ↓ ここでAPIキーを付けて送る
Gemini API
   ↓ 関西弁の鑑定文を返す
ブラウザに表示
```

- **APIキーの保護**：APIキーはCloudflare Workers側に保管していて、このリポジトリのコードやブラウザには一切出てきません。
- **3枚引きのエラー対策**：3枚分を同時にAIへ頼むとエラー（503）が出たため、1枚ずつ順番に頼む方式にしています。
- **混雑時の自動リトライ**：AIの無料枠の上限（429エラー）に当たった時は、3秒待って1回だけ再挑戦します。それでもダメな時は、その旨をメッセージで知らせます。
- **AIが使えない時の保険**：それ以外のエラーの時は、カードの基本の解説文を代わりに表示して、アプリが止まらないようにしています。

## カードの解説について

全78枚・正位置と逆位置の解説を、すべて関西弁で書き下ろしています。

- 大アルカナの番号は、松村潔先生のマルセイユ版に合わせています（正義＝VIII、力＝XI）
- 解説は『マカロンタロット』（加藤マカロン著）のキーワードを参考にした、オリジナルの文章です

## 使っている技術

- HTML / CSS / JavaScript
- Gemini API
- Cloudflare Workers
- GitHub Pages

## 更新履歴

- **2026-12-02**：スマホでカードの中身が上下左右にグラグラ動いてしまう不具合を修正（カードの光る飾りがカードより大きく作られていたのが原因）

---

## English summary

**Kansai-Dialect AI Tarot Reader** — a web app that uses all 78 tarot cards and asks Gemini API to write a reading in friendly Kansai dialect, tailored to the user's question.

- Tarot cards express abstract concepts, so a card's standard meaning often feels out of step with a specific worry. This app passes the drawn card's meaning and the user's question to Gemini to connect the two.
- 1-card and 3-card spreads (four themes), upright and reversed positions.
- The API key is kept in Cloudflare Workers and never reaches the browser.
- 3-card requests are sent one at a time to avoid 503 errors; 429 rate-limit errors get one automatic retry; other errors fall back to the card's standard meaning.
- Built with plain HTML / CSS / JavaScript, hosted on GitHub Pages.

Live app: https://miwako-git.github.io/tarot/
