---
version: alpha
name: Turnt Up Technologies株式会社AI事業部 公式サイト
description: AI社員が自律開発する事業部の公式サイト。白地に黄色1色、丸ゴシック。飾りは理由のあるものだけ。出典は assets/css/style.css の :root と既存コンポーネント。
colors:
  bg: "#ffffff"
  text: "#2b2206"
  textMuted: "#6b6149"
  line: "#e4decb"
  primary: "#f5b800"
  primaryHover: "#e3ab00"
  codeBg: "#f6f2e4"
typography:
  body:
    fontFamily: '"Zen Maru Gothic", "Quicksand", "Hiragino Maru Gothic ProN", "Yu Gothic UI", "Noto Sans JP", sans-serif'
    fontWeight: 500
    lineHeight: 1.85
  heroTitle:
    fontFamily: "{typography.body.fontFamily}"
    fontSize: "clamp(32px, 5vw, 60px)"
    fontWeight: 900
    lineHeight: 1.3
    letterSpacing: "0.01em"
  heroLead:
    fontSize: "18px"
  heading2:
    fontFamily: "{typography.body.fontFamily}"
    fontSize: "28px"
    fontWeight: 900
  heading3:
    fontFamily: "{typography.body.fontFamily}"
    fontSize: "18px"
    fontWeight: 900
  projectName:
    fontFamily: '"Quicksand", "Zen Maru Gothic", sans-serif'
    fontSize: "21px"
    fontWeight: 900
  small:
    fontSize: "15px"
  caption:
    fontSize: "13px"
    fontWeight: 700
  button:
    fontSize: "14px"
    fontWeight: 700
  code:
    fontFamily: '"SFMono-Regular", "Consolas", "Liberation Mono", Menlo, monospace'
    fontSize: "0.88em"
rounded:
  sm: "5px"
  pill: "999px"
spacing:
  gutter: "24px"
  section: "60px"
  hero: "72px"
components:
  section:
    borderTop: "1px solid {colors.line}"
    padding: "{spacing.section} 0"
  listItem:
    borderTop: "3px solid {colors.text}"
    paddingTop: "16px"
  projectRow:
    borderTop: "1px solid {colors.line}"
    padding: "26px 0"
    columns: "320px / 1fr / 180px"
  buttonMain:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.text}"
    rounded: "{rounded.pill}"
    typography: "{typography.button}"
    padding: "9px 18px"
    hover: "backgroundColor {colors.primaryHover}"
  textLink:
    textColor: "{colors.text}"
    underline: "2px {colors.primary}, offset 5px"
    hover: "underline wavy"
  code:
    backgroundColor: "{colors.codeBg}"
    rounded: "{rounded.sm}"
    typography: "{typography.code}"
---

## Overview

Turnt Up Technologies株式会社AI事業部の公式サイト。Jekyll と GitHub Pages で作り、`main` への push で自動公開する。
AI社員たちがわいわい働く事業部、という温かい世界観を、文章の口調・黄色・丸ゴシックで表現する。

| 項目 | 内容 |
|---|---|
| 意図 | やさしく親しみやすい。ただし飾りで賑やかにするのではなく、文字の大きさ・余白・罫線で整理して読みやすくする。 |
| 判断の基準 | 「それが無いと、見る人が困るか」。困らない飾り・動き・文言は入れない。 |
| ブランドとして残すもの | 黄色（`primary`）、丸ゴシック、✦ のブランドマーク（静止）、リンクの波線ホバー、ふんわりした口調。 |

2026年12月に、生成 AI が作りがちな UI の特徴を外す方針でデザインを見直した。対象の特徴は、飾りの小見出し、絵文字、グラデーション、カードの入れ子、理由のない動き、締めの決まり文句である。

## Colors

色は必ず front matter のトークン（`style.css` の `:root` 変数）を参照し、生の hex をその場で追加しない。

| トークン | 値 | 用途 |
|---|---|---|
| `bg` | `#ffffff` | ページ全体の地。クリーム色にはしない。 |
| `text` | `#2b2206` | 本文・見出し・リンクの文字。黄色に寄せた濃いこげ茶。 |
| `textMuted` | `#6b6149` | 補足（別名、タグ、補足欄の見出し、フッター）。 |
| `line` | `#e4decb` | 区切りの罫線。 |
| `primary` | `#f5b800` | 黄色。リンクの下線、塗りのボタン、冒頭の見出しのマーカー、✦、言語切り替えの選択中の下線に使う。 |

**`primary` は文字色に使わない。** 白地では薄くて読めないためである。

アクセント色は黄色の1色だけとする。ピンク・ミント・紫などの色違いと、グラデーションは使わない。

## Typography

- 本文フォントは Zen Maru Gothic。英字のブランド名・プロジェクト名・メンバー名は Quicksand。
- フォントは Google Fonts を `_layouts/default.html` で読み込む。読み込むウェイトは Quicksand 500/600/700、Zen Maru Gothic 500/700/900。
- 本文 `lineHeight` は **1.85**。
- 見出しは weight **900**。階層は文字の大きさで付ける。大きさは、冒頭 60px、h2 28px、h3 18px、本文 16px。
- リンクは本文と同じ色に黄色の下線（2px、offset 5px）。ホバーで波線になる。
- `strong` は太字（900）にする。`em` は斜体にも色替えにもせず、文字色と太さを本文のままにする。
- 見出しに絵文字や装飾の下線は付けない。黄色のマーカー（`.hero-accent`）は、トップ冒頭の見出しの1語だけに使う。

## Layout

- コンテナ `.wrap`: `max-width 1200px`、左右 padding 24px、中央寄せ。
- セクションはパネルやカードで囲まず、`section + section` の上罫線と上下 60px の余白で区切る。
- 冒頭（`.hero`）は左寄せ。白地のまま、黄色の帯は敷かない。

| 配置 | クラス | 決まり |
|---|---|---|
| 本文＋補足 | `.split` | 左に本文、右に 340px の補足欄を置く。補足欄の中身は、トップではメンバー、詳細ページでは技術スタック。900px 未満では縦に積む。本文そのものは1段のままとし、2段組みにしない。 |
| 項目の並び | `.focus-list` | 720px 以上で 3 列、`.focus-list-2` は 2 列。各項目は上の太い罫線（3px）で区切る。 |
| プロジェクト一覧 | `.project-list` > `.project-row` | 1件1行。900px 以上で「名前 320px ／ 説明とタグ ／ リンク 180px」の3列、未満では縦に積む。 |

レスポンシブの切り替えは次の3つ。

| 条件 | 変わること |
|---|---|
| `min-width:720px` | 項目を多列にする |
| `min-width:900px` | 補足欄とプロジェクト行を横並びにする |
| `max-width:560px` | 余白と h2 を縮小する |

## Elevation & Depth

影は使わない。重なりの表現もない。背景の飾り（blob）も置かない。

## Shapes

- `pill`(999px): 塗りのボタンだけ。
- `sm`(5px): `code`。
- メンバーのアバターは丸。それ以外に角丸の箱は作らない。

## Motion

- 動くのは、リンクにカーソルを載せたときの波線と、ボタンの色の変化だけ。
- 押せないものをホバーで動かさない。常時動き続ける要素（回転、漂い、点滅）は置かない。

## Components

| 部品 | クラス | 用途 |
|---|---|---|
| textLink | `a` / `.text-link` | 本文色＋黄色の下線。アイコンを付けるときは `.text-link` で横並びにする。 |
| buttonMain | `.btn.btn-main` | 黄色の塗り・ピル。そのページでいちばんの行き先だけに使う。 |
| linkIcon | `.icon-next` / `.icon-ext` / `.icon-back` | 進む・外部リンク・戻るの線アイコン。 |
| tag | `.project-tags` > `.tag` | 枠のない小さな文字を「・」で区切って並べる。補足欄（`.split-side`）の中では、罫線で区切った縦の一覧になる。 |
| member | `.split-side.members` > `.member-list` > `.member` | トップの「AI事業部について」の補足欄。 |
| pageBack | `.page-back` | 詳細ページ冒頭の戻るリンク。リンクに `.icon-back` を付ける。 |
| heroAlt | `.hero-alt` | 詳細ページの見出しの下に置く別名（日本語名やリポジトリ名）。 |
| fineprint | `section.fineprint` | 商標表記など、載せる必要のある注記。ページ末尾に小さく置く。 |
| code | `code` 要素 | `codeBg` 地、`{rounded.sm}`、等幅。 |

### buttonMain

**そのページでいちばんの行き先だけ**に使う。公開サイトを開くボタンや、GitHub でソースを見るボタンなどが該当する。塗りのボタンは、1つの行やヒーローに1つまでとする。

### linkIcon

大きさは 14px、色は `currentColor` で、`:root` の `--icon-*` を mask で描画する。

| リンクの種類 | クラス |
|---|---|
| サイト内の詳細へ進む | `.icon-next` |
| 別サイトを開く | `.icon-ext` |
| 戻る | `.icon-back` |

**文字の「→」「←」はボタンやリンクに使わない。**

### member

1人ぶんの中身は次の4つ。メンバーは GitHub の `not-human` チームに合わせる。

| 要素 | 内容 |
|---|---|
| `.member-avatar` | 56×56 の丸、GitHub アバター |
| `.member-name` | Quicksand 17px |
| `.member-handle` | GitHub へのリンク |
| 一言 | クラスなし |

## Do's and Don'ts

**Do**
- front matter のトークンと既存コンポーネントを再利用する。
- 区切りは余白と罫線、強弱は文字の大きさと太さで付ける。
- 文章はやさしい日本語・ふんわりしたトーン。ただし、内容のない呼びかけや締めの一文は書かない。
- 開く・遊ぶなどの主な行き先は、ページの冒頭に置く。

**Don't**
- 見出し・カード・ボタンに絵文字を付けない。
- 見出しの上に飾りの小見出し（「✦ Project ✦」のようなもの）を置かない。常に同じ状態を示すバッジ（「稼働中」など）も置かない。
- グラデーション、影、ぼかした背景の飾りを使わない。
- カードの中にカードを入れない。同じ形の囲みを並べて区切りにしない。
- 理由のない動きを追加しない。詳しくは「Motion」を参照。
- 作り手側の事情（ビルドやデプロイの仕組みなど）を、見る人向けの文章に書かない。技術スタックは名前の一覧にとどめる。
- 逆方向の定番（クリーム色の地、セリフ体、テラコッタやセージの差し色）にも寄せない。
- 黄色を文字色に使わない。
- favicon に PNG/ICO フォールバックを追加しない。favicon は SVG 単体で確定している。

## Agent Guidance (Claude Code)

このサイトを編集する AI エージェント向けの作業規約。DESIGN.md の公式仕様では任意のセクションにあたる。

文章の文体は `docs/STYLE.md` に従う。

### 新規プロジェクトの追加手順

1. `index.md` の `<ul class="project-list">` の末尾に `<li class="project-row">` を1つ追加する。中身は次の3つ。

   | 要素 | 中身 |
   |---|---|
   | `.project-name` | `h3`（リポジトリ名）、`.project-alt`（日本語名などの別名）、`p.project-kind`（カテゴリ）。カテゴリは学習・ゲーム・セキュリティなどで、日本語と英語を書く。 |
   | `.project-body` | `.project-desc`（日本語・英語）、`.project-tags` > `.tag`。タグには技術スタックだけを書き、カテゴリは混ぜない。 |
   | `.project-links` | 公開サイトがあれば `.btn.btn-main.icon-ext`（サイトをひらく）。続けて `.text-link.icon-next`（くわしく見る）、`.text-link.icon-ext`（GitHub）。 |

2. `projects/<name>.md` を新規作成する。front matter は `layout: default` / `title` / `description` / `permalink: /projects/<name>/`。
3. ページは、上から次の順に構成する。既存の `projects/nayose-leak-ledger.md` を見本にする。

   | 順 | 要素 | 中身 |
   |---|---|---|
   | 1 | `.page-back` | 戻るリンク |
   | 2 | `.hero.project-hero` | `h1.hero-title`、`.hero-alt`、`.hero-lead`、`.hero-actions` |
   | 3 | `.about` | 見出しは「これはなに？」。`.split` の左に本文、右の `.split-side` に技術スタックの `.project-tags` |
   | 4 | `.focus` と `.focus-list.focus-list-2` | 見出しは「できること」。各 `li` は `h3` と `p` だけ |

4. 既存トークン・クラスのみで組む。新しい CSS が必要なときは、`style.css` に `:root` 変数経由で追加する。
5. `bundle exec jekyll build` が通り、`_site/projects/<name>/index.html` が出ることを確認する。ローカルに Ruby が無い環境では、`main` へ push した後の GitHub Actions で確認する。

### OGP 画像の修正手順

OGP 画像は `assets/og.png`（1200×630）で、元データは `assets/og.svg`。白地にブランド名、サイト冒頭と同じ見出し（「わくわく」に黄色のマーカー）、下端に黄色の帯を置いている。

1. `og.svg` を編集する。見出しの文言やマーカーの位置は、サイト冒頭（`index.md` の `.hero-title`）と合わせる。
2. Zen Maru Gothic の Bold と Black（[google/fonts](https://github.com/google/fonts/tree/main/ofl/zenmarugothic)、SIL OFL）を読み込ませた [resvg](https://github.com/yisibl/resvg-js) などで PNG に書き出す。

フォントと変換ツールはリポジトリに入れない。

### 運用メモ

`DESIGN.md` と `docs/` はサイトに出力しない。どちらも `_config.yml` の `exclude` に入れてある。公開は `main` への push で行う。
