[简体中文](README.md) · [English](README.en.md) · **日本語** · [한국어](README.ko.md) · [Español](README.es.md) · [Русский](README.ru.md) · [Português](README.pt.md)

## こんにちは、speruu です 👋

ひとりで AI チームを回しています。

普段はデザインの仕事をしていて、繰り返しの作業をどう AI に渡すかを考えるのが好きです。最近は Windows 上で DS Bot を使ってマルチエージェントのチームを組み、コードを書く、案を見直す、穴を探す、テストする、画像を作る、という役割を分担させています。私は要件を出し、判断し、納得できない部分を差し戻して作り直させます。

いまは「ひとり + AI で、ひとつのプロダクトをどこまで作れるのか」を試しているところです。

## 🚀 最近つくっているもの

### 無限キャンバス · Infinite Canvas

[![DSB Stars](https://img.shields.io/github/stars/speruu/dsb-canvas?style=flat-square&logo=github&label=DSB%20Stars)](https://github.com/speruu/dsb-canvas)
[![DSH Stars](https://img.shields.io/github/stars/speruu/dsh-dsbcanvas?style=flat-square&logo=github&label=DSH%20Stars)](https://github.com/speruu/dsh-dsbcanvas)
[![Build](https://img.shields.io/github/actions/workflow/status/speruu/dsb-canvas/ci.yml?style=flat-square&logo=githubactions&label=Build)](https://github.com/speruu/dsb-canvas/actions)
[![License](https://img.shields.io/github/license/speruu/dsb-canvas?style=flat-square)](https://github.com/speruu/dsb-canvas/blob/main/LICENSE)

もともとは、商品画像や詳細ページを作るときに、アプリを切り替え、同じ参考画像を何度も上げ直し、プロンプトを打ち直す手間をなくしたかっただけでした。

それがだんだん増えて、気づけば AI 制作のワークベンチになっていました。

![キャンバス：4 つのフレグランスパッケージ画像を並べて比較し、下に共通のクリエイティブ概要を残す](https://raw.githubusercontent.com/speruu/dsb-canvas/main/docs/assets/canvas.png)

*デモは合成のテスト素材を使用しており、生成サービスは呼んでいません。*

- **無限キャンバス** · 素材整理、自由配置、画像編集、一括レイアウト
- **ノードワークフロー** · コピー、画像、動画、音声をつないで一括実行
- **AI 画像** · 複数画像の参照、アウトペイント、リスタイル、部分保護、高解像度生成
- **動画制作** · 最初と最後のフレーム、複数参照、独立したナレーション、絵コンテ編集と書き出し
- **モデルセンター** · 独自チャネル、モデル管理、価格同期、費用の見積もり

コアのソースは 1 本で、2 つのホストに対応。パッケージは別々に配布し、プロジェクトはホスト間で移行できます。

| 対応ホスト | リポジトリ |
| --- | --- |
| DS Bot | [dsb-canvas](https://github.com/speruu/dsb-canvas) |
| DeepSeek Harness | [dsh-dsbcanvas](https://github.com/speruu/dsh-dsbcanvas) |

まだ改善を続けています。EC、写真、イラスト、映像、メディアに関わる人に使いやすくなれば嬉しいです。

Issue は歓迎です。とくに、自分では思いつかない・普段使わない要望を歓迎します。

## 🛠️ これまで触ってきたこと

- DS Bot / DSH のプラグイン開発とデュアルホスト対応
- マルチエージェントの分業、長期記憶、トークン費用の管理
- マルチモーダルモデルの接続、画像・動画・音声あわせて 24 種のインターフェーステンプレート
- 大きな素材の扱い、非同期生成キュー、異常からの復帰、二重課金の防止
- AI を使った開発、自動テスト、GitHub Actions

DS Bot と DeepSeek Harness の Issues / Discussions で設定の質問に答えることもあります。speruu という ID を見かけたら私です。

## 🧰 普段の道具

![Windows](https://img.shields.io/badge/Windows-0078D4?style=flat-square&logo=windows&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Codex](https://img.shields.io/badge/Codex-111111?style=flat-square)
![DS Bot](https://img.shields.io/badge/DS_Bot-536DFE?style=flat-square)
![DSH](https://img.shields.io/badge/DSH-405DE6?style=flat-square)

## ☕ 使っているモデル経路

この AI チームは主に **ModelGo** で動かしています。API キー 1 つで Claude、GPT、Grok、DeepSeek、Gemini などに接続できるので、モデルごとに別のプラットフォームを行き来しなくて済みます。

どのサービスを使っているのか聞かれることがあるので、ここにまとめておきます。

👉 [ModelGo · 招待リンク](https://console.modelgo.ai/signup?aff=KA28DST9)

サードパーティの中継サービスは、以前から少しずつ入金する使い方をしています。このリンクから登録すると開設時と初回入金にキャンペーンがあります。詳しい条件はプラットフォームの現行の案内をご確認ください。必要に応じて選んでいただければと思います。

無限キャンバスはほかの互換チャネルにも対応しており、このサービスに縛られません。

---

<sub>自分が使いやすいと思ったものを、ついでにオープンソースにしています。まだ試行錯誤の途中です。</sub>