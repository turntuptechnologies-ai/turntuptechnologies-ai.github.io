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

Turnt Up Technologies株式会社AI事業部の公式サイト（Jekyll + GitHub Pages、`main` への push で自動公開）。
AI社員たちがわいわい働く事業部、という温かい世界観を、文章の口調・黄色・丸ゴシックで表現する。

- **意図**: やさしく親しみやすい。ただし飾りで賑やかにするのではなく、文字の大きさ・余白・罫線で整理して読みやすくする。
- **判断の基準**: 「それが無いと、見る人が困るか」。困らない飾り・動き・文言は入れない。2026年12月に、生成 AI が作りがちな UI の特徴（飾りの小見出し、絵文字、グラデーション、カードの入れ子、理由のない動き、締めの決まり文句）を外す方針でデザインを見直した。
- **ブランドとして残すもの**: 黄色（`primary`）、丸ゴシック、✦ のブランドマーク（静止）、リンクの波線ホバー、ふんわりした口調。

## Colors

色は必ず front matter のトークン（`style.css` の `:root` 変数）を参照し、生の hex をアドホックに足さない。

- **`bg` (`#ffffff`)**: ページ全体の地。クリーム色にはしない。
- **`text` (`#2b2206`)**: 本文・見出し・リンクの文字。黄色に寄せた濃いこげ茶。
- **`textMuted` (`#6b6149`)**: 補足（別名、タグ、補足欄の見出し、フッター）。
- **`line` (`#e4decb`)**: 区切りの罫線。
- **`primary` (`#f5b800`)**: 黄色。使いどころは、リンクの下線、塗りのボタン、冒頭の見出しのマーカー、✦、言語切り替えの選択中の下線。**文字色には使わない**（白地では薄くて読めない）。
- アクセント色は黄色の1色だけ。ピンク・ミント・紫などの色違いは使わない。グラデーションも使わない。

## Typography

- 本文フォントは Zen Maru Gothic。英字のブランド名・プロジェクト名・メンバー名は Quicksand。Google Fonts を `_layouts/default.html` で読み込み（Quicksand 500/600/700、Zen Maru Gothic 500/700/900）。
- 本文 `lineHeight` は **1.85**。
- 見出しは weight **900**。階層は文字の大きさで付ける（冒頭 60px → h2 28px → h3 18px → 本文 16px）。
- リンクは本文と同じ色に黄色の下線（2px、offset 5px）。ホバーで波線になる。
- `strong` は太字（900）、`em` は斜体にも色替えにもしない（文字色・太さは本文のまま）。
- 見出しに絵文字や装飾の下線は付けない。黄色のマーカー（`.hero-accent`）は、トップ冒頭の見出しの1語だけ。

## Layout

- コンテナ `.wrap`: `max-width 1200px`、左右 padding 24px、中央寄せ。
- セクションはパネルやカードで囲まず、`section + section` の上罫線と上下 60px の余白で区切る。
- 冒頭（`.hero`）は左寄せ。白地のまま、黄色の帯は敷かない。
- **本文＋補足** (`.split`): 左に本文、右に 340px の補足欄（トップはメンバー、詳細ページは技術スタック）。900px 未満では縦に積む。本文そのものは1段のまま（2段組みにしない）。
- **項目の並び** (`.focus-list`): 720px 以上で 3 列、`.focus-list-2` は 2 列。各項目は上の太い罫線（3px）で区切る。
- **プロジェクト一覧** (`.project-list` > `.project-row`): 1件1行。900px 以上で「名前 320px ／ 説明とタグ ／ リンク 180px」の3列、未満では縦に積む。
- レスポンシブ: `min-width:720px`（項目を多列に）、`min-width:900px`（補足欄とプロジェクト行を横並びに）、`max-width:560px`（余白と h2 を縮小）。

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

- **textLink** (`a` / `.text-link`): 本文色＋黄色の下線。アイコンを付けるときは `.text-link` で横並びにする。
- **buttonMain** (`.btn.btn-main`): 黄色の塗り・ピル。**そのページでいちばんの行き先だけ**に使う（公開サイトを開く、GitHub でソースを見る、など）。1つの行やヒーローに塗りのボタンは1つまで。
- **linkIcon** (`.icon-next` / `.icon-ext` / `.icon-back`): 進む・外部リンク・戻るの線アイコン（14px、`currentColor`、`:root` の `--icon-*` を mask で描画）。サイト内の詳細へ進むリンクは `.icon-next`、別サイトを開くものは `.icon-ext`、戻るリンクは `.icon-back`。**文字の「→」「←」はボタンやリンクに使わない。**
- **tag** (`.project-tags` > `.tag`): 枠のない小さな文字を「・」で区切って並べる。補足欄（`.split-side`）の中では、罫線で区切った縦の一覧になる。
- **member** (`.split-side.members` > `.member-list` > `.member`): トップの「AI事業部について」の補足欄。`.member-avatar`（56×56 の丸、GitHub アバター）＋ `.member-name`（Quicksand 17px）＋ `.member-handle`（GitHub へのリンク）＋ 一言。メンバーは GitHub の `not-human` チームに合わせる。
- **pageBack** (`.page-back`): 詳細ページ冒頭の戻るリンク。リンクに `.icon-back` を付ける。
- **heroAlt** (`.hero-alt`): 詳細ページの見出しの下に置く別名（日本語名やリポジトリ名）。
- **fineprint** (`section.fineprint`): 商標表記など、載せる必要のある注記。ページ末尾に小さく置く。
- **code**: `codeBg` 地、`{rounded.sm}`、等幅。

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
- 理由のない動きを足さない（「Motion」参照）。
- 作り手側の事情（ビルドやデプロイの仕組みなど）を、見る人向けの文章に書かない。技術スタックは名前の一覧にとどめる。
- 逆方向の定番（クリーム色の地、セリフ体、テラコッタやセージの差し色）にも寄せない。
- 黄色を文字色に使わない。
- favicon は SVG 単体で確定。PNG/ICO フォールバックは追加しない。

## Agent Guidance (Claude Code)

このサイトを編集する AI エージェント向けの作業規約（公式仕様の任意セクション）。

**新規プロジェクトをサイトに足す定型**:
1. `index.md` の `<ul class="project-list">` の末尾に `<li class="project-row">` を1つ追加する。中身は次の3つ。
   - `.project-name`: `h3`（リポジトリ名）＋ `.project-alt`（日本語名などの別名）＋ `p.project-kind`（カテゴリ。学習・ゲーム・セキュリティなど、日本語・英語）。
   - `.project-body`: `.project-desc`（日本語・英語）＋ `.project-tags` > `.tag`（技術スタックだけ。カテゴリは混ぜない）。
   - `.project-links`: 公開サイトがあれば `.btn.btn-main.icon-ext`（サイトをひらく）、続けて `.text-link.icon-next`（くわしく見る）、`.text-link.icon-ext`（GitHub）。
2. `projects/<name>.md` を新規作成。front matter は `layout: default` / `title` / `description` / `permalink: /projects/<name>/`。
3. ページ構成テンプレ: `.page-back` → `.hero.project-hero`（`h1.hero-title` ＋ `.hero-alt` ＋ `.hero-lead` ＋ `.hero-actions`）→ `.about`（これはなに？。`.split` の左に本文、右の `.split-side` に技術スタックの `.project-tags`）→ `.focus` ＋ `.focus-list.focus-list-2`（できること。各 `li` は `h3` と `p` だけ）。既存の `projects/nayose-leak-ledger.md` を見本にする。
4. 既存トークン・クラスのみで組む。新CSSが要るときは `style.css` に `:root` 変数経由で追加。
5. `bundle exec jekyll build` が通り `_site/projects/<name>/index.html` が出ることを確認（ローカルに Ruby が無い環境では、`main` へ push した後の GitHub Actions で確認する）。

**OGP 画像**（`assets/og.png`、1200×630）: 元データは `assets/og.svg`。白地にブランド名、サイト冒頭と同じ見出し（「わくわく」に黄色のマーカー）、下端に黄色の帯。直すときは `og.svg` を編集し、Zen Maru Gothic の Bold と Black（[google/fonts](https://github.com/google/fonts/tree/main/ofl/zenmarugothic)、SIL OFL）を読み込ませた [resvg](https://github.com/yisibl/resvg-js) などで PNG に書き出す。フォントと変換ツールはリポジトリに入れない。見出しの文言やマーカーの位置は、サイト冒頭（`index.md` の `.hero-title`）と合わせる。

**運用メモ**: `DESIGN.md` はサイトに出力しない（`_config.yml` の `exclude` 済み）。公開は `main` への push。
