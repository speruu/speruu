[简体中文](README.md) · [English](README.en.md) · **日本語** · [한국어](README.ko.md) · [Español](README.es.md) · [Русский](README.ru.md) · [Português](README.pt.md)

### はじめまして、speruu です

ひとりで AI チームを回しています。

- Windows 上で **DS Bot** を運用：統括するメイン Bot 1 体 + 実行役 7 体（コーディング、設計レビュー、自分の穴を探す役、画像生成）。すべて同じモデル経路に接続
- よく踏むのは **モデルプロバイダーの接続** と **プラグインの読み込み**。踏んだら書き残しています
- DS Bot / deepseek-harness の issue と discussion で設定まわりの質問に答えています

**おそらくお役に立てる範囲**

- DS Bot を任意の OpenAI 互換プロバイダーに接続：provider の 3 行、`/v1` の罠、キーの置き場所
- モデル id と `contextWindow` が食い違うときの切り分け
- 0.4.x でプラグイン UI が出ない理由（`dsBot.ui` と旧 `dsh.client` の違い）

---

**使っているモデル経路**：ModelGo。OpenAI 互換の中継で、1 本のキーで Claude / GPT / Grok / DeepSeek / Gemini に接続できます。

試したい場合、こちらが招待リンクです。登録と入金のあと私に少しクレジットが入りますが、**あなたの価格は変わりません**。使いたくない場合は URL から `?aff=` を削除してください：

https://console.modelgo.ai/signup?aff=KA28DST9

（招待コード `KA28DST9`、登録で $0.5、初回入金で追加特典）

> 3 週間落ちていません。この手のサードパーティ経路は小額をこまめに入金する派です——不具合があるからではなく、ただの習慣です。
