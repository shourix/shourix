## Hi there 👋

I`m shourix.

## About Me

It all started because I wanted a NicoNico video downloader.  
Now somehow I'm an engineer. Life is weird.

---

## 今の仕事

家業の製造業（トランス・リアクトルの受注生産）で、ものづくりの現場とITの両方を担当しています。  
AIは特定の仕事だけでなく、下の全部で使っています。

### 全体マップ

```mermaid
mindmap
  root((今の仕事<br/>× AI))
    ホームページ
      会社サイトの制作と改善
      技術ブログ
      アクセス分析
    FileMaker
      社内の業務アプリ
      スマホ対応の画面
      技術文書の管理
    技術
      トランスとリアクトル
      社内向けAI
      図面データの変換
    採用
      採用ページ
      会社紹介の資料
      就業体験の受け入れ準備
    YouTube
      3Dの技術解説
      ショートと長尺
      再生データの分析
    Fusion 3D
      コアとコイルの3Dモデル
      Pythonで作図を自動化
    検査
      中間検査と出荷検査
      直行率の集計
      不良の分析と対策
    その他勉強
      パワーエレクトロニクス
      回路シミュレーション
      学習クイズの自作
```

### 仕事のつながり

バラバラに見えて、実はつながっています。現場で得た知識を、社内の改善と社外への発信の両方に使う流れです。

```mermaid
flowchart TD
    study["その他勉強<br/>パワエレ・回路"] --> tech["技術<br/>トランス<br/>リアクトル"]
    kensa["検査<br/>品質データ<br/>不良の分析"] --> tech

    tech --> fusion["Fusion（3D）<br/>モデル作成を<br/>自動化"]
    tech --> fm["FileMaker<br/>社内の業務アプリ"]
    tech --> hp["ホームページ<br/>会社サイト<br/>技術ブログ"]
    tech --> yt["YouTube<br/>3Dの技術解説"]

    fusion --> inside(["社内<br/>仕事を速く<br/>ミスを少なく"])
    fm --> inside
    hp --> outside(["社外<br/>会社と技術を<br/>知ってもらう"])
    yt --> outside
    outside --> recruit["採用<br/>一緒に働く<br/>仲間を増やす"]
```

### 分野ごとの説明

| 分野 | やっていること | 主な道具 |
|---|---|---|
| ホームページ | 会社サイトと技術ブログの制作・運用、アクセス分析 | HTML / CSS / JavaScript、Next.js、microCMS |
| FileMaker | 工数・勤怠・図面・技術文書などを扱う社内アプリの改善 | FileMaker、HTML / CSS / JavaScript |
| 技術 | トランス・リアクトルの技術、社内向けAI、図面データの変換ツール | Python、Amazon Bedrock |
| 採用 | 採用ページ、会社紹介の資料、就業体験の受け入れ準備 | Web、PowerPoint、動画 |
| YouTube | 電気の不思議や技術を3Dで解説する動画の企画・制作・分析 | Blender、Python |
| Fusion（3D） | コアやコイルの3Dモデル作成を自動化するスクリプトの開発 | Autodesk Fusion、Python |
| 検査 | 中間検査・出荷検査、直行率の集計、不良の分析と対策 | Excel、PowerPoint |
| その他勉強 | パワーエレクトロニクス、回路シミュレーション、学習アプリの自作 | LTspice、Python |

### AIの使い方

```mermaid
flowchart LR
    a["現場の困りごと"] --> b["AIと整理する"] --> c["試作する"] --> d["自分で確認する"] --> e["現場で使う"]
    e -->|気づきを次へ| a
```

調べもの、コード、文章、分析はAIと一緒に進め、最後の確認と判断は人がします。

### 公開しているもの

- [trans-learning](https://github.com/shourix/trans-learning)：トランスの知識を確認するクイズアプリ
- [QuizApp](https://github.com/shourix/QuizApp)：手順書から理解度クイズを自動で作るアプリ
- [search_app](https://github.com/shourix/search_app)：社内文書をAIが読んで質問に答えるシステム

---

## Life Events (GitHub Edition)

| Year | Event |
|:---:|---|
| 2015 | Created a GitHub account just to download NicoNico videos. Not exactly a noble origin story |
| 2017 | Made a repo to dump school assignments. Zero contributions graph. A barren wasteland |
| 2019 | Started career as a frontend engineer. Writing code is now my job somehow |
| 2021 | Passed Java SE 8 Silver. Finally made peace with Java |
| 2023 | Joined the family business. No excuses allowed |
| 2026 | Building productivity tools daily with Claude. At this point, we're basically partners |

---

## Tools I Actually Use

- JavaScript
- HTML / CSS
- Java
- PHP
- Python
