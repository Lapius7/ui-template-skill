---
name: ui-terminal
description: ターミナル風（緑の蛍光色・等幅フォント・走査線）の UI を新規サイトに再現するスキル。「ターミナル風のサイト」「CLI っぽい UI」「ls -l みたいな一覧」「ハッカー風・レトロ端末」と頼まれたときに使う。Recreates a terminal-style UI (phosphor green on near-black, monospace, CRT scanlines, `ls -l` lists, `[ buttons ]`, blinking caret) on a new site.
---

# Terminal UI

黒に近い背景、蛍光グリーン、等幅フォント、走査線で「シェルの画面」を作る UI タイプです。サイトの内容は何でもよく、見た目と動きだけをこのスキルの値どおりに再現します。値は実在のデザイン（https://skills.lapius7.com/2）から抽出したものです。

## 使い方

1. `assets/terminal.css` をプロジェクトにコピーして読み込む。クラス名はすべて `t-` で始まる。
2. `assets/example.html` をひな形にして、中身（項目名・説明・リンク）を差し替える。
3. フォントを読み込む（下記）。色・余白・動きは CSS 変数とクラスに入っているので、値を勝手に変えない。

## フォント

| 用途 | フォント |
|---|---|
| すべて | IBM Plex Mono 400 / 500（日本語は IBM Plex Sans JP 400 / 500 をフォールバックに） |

`font-family: "IBM Plex Mono", "IBM Plex Sans JP", ui-monospace, monospace`。本文 14px、行間 1.7。見出しだけ大きくする（`clamp(1.8rem, 5vw, 3.2rem)`、weight 500、letter-spacing -.02em）。太字は 500 か 600 まで。

## デザイントークン

| 変数 | 値 | 使いどころ |
|---|---|---|
| `--background` | `#0a0e0b` | 全体の背景（`html` にも指定する） |
| `--surface` | `#0e1511` | カード、タイトルバー |
| `--surface-muted` | `#12201a` | コマンド欄 |
| `--foreground` | `#c3f7d3` | 本文 |
| `--text-secondary` | `#94c9a6` | 説明文 |
| `--text-muted` | `#5f8f72` | パーミッション、日付、`#` の記号 |
| `--border` / `--border-subtle` / `--border-strong` | `#245a3a` / `#1b3a29` / `#3a8a5a` | 罫線 |
| `--accent` | `#5cff8a` | プロンプト、選択中、フォーカス、ボタン |
| `--info` | `#6cb4ff` | ファイル名、ディレクトリ名、cwd |
| `--warn` | `#ffb454` | 数値、件数、状態 |
| `--row-hover` | `#12301f` | 行のホバー背景 |

角丸は使わない（すべて 0）。影は付けない。発光は `text-shadow: 0 0 8px rgb(92 255 138 / .6)` だけで、選択中のタブとホバー中の名前にのみ使う。

## レイアウト

- 幅は `max-width: 68rem`、左右 24px、上 40px、下 160px。1 カラムで縦に積む。詳細ページは `64rem`。
- 上から「ブート文（`<pre>`、`--text-muted`）→ プロンプト行 → コントロール → `ls -l` 風の一覧 → 末尾のプロンプト行とキャレット」の順。
- 一覧は 5 列の grid（`11ch 4ch 8ch minmax(14ch,26ch) 1fr`、列間 16px）。各行は上下 4px の padding、`white-space: nowrap`、はみ出しは `text-overflow: ellipsis`。幅 50rem 未満ではパーミッション・日付・説明を隠し、`4ch 1fr` の 2 列にする。
- ディレクトリ相当の項目は名前の末尾に `/`、パーミッションは `drwxr-xr-x`、ファイルは `-rw-r--r--`。

## コンポーネント

- **プロンプト**: `<b>user@host</b>:<em>~</em>$ コマンド`。`b` は `--accent`、`em` は `--info`、引数名は `--text-muted`。
- **タブ**: 角括弧で囲む `[all] [tools]`（`::before`/`::after`）。選択中だけ `--accent` と発光。背景は付けない。
- **検索**: 先頭に緑の `grep`、入力欄は下だけの破線 `1px dashed var(--border)`。並び替えは `--sort=` の接頭辞を付けたテキストボタン。
- **ボタン**: 枠 1px の `--accent`、前後に `[ ` ` ]`。ホバーで塗りつぶし（背景 accent・文字は背景色）。
- **カード**: `1px dashed var(--border)`、padding 20px、見出しの前に `## `。ページ見出しの前は `# `。
- **タイトルバー**: `1px solid var(--border)` の枠、左右にテキスト、色は `--accent`。
- **走査線**: `body::after` で固定オーバーレイ。`repeating-linear-gradient(0deg, rgb(0 0 0/.18) 0 1px, transparent 1px 3px)`、`mix-blend-mode: multiply`、`pointer-events: none`、z-index 90。

## アニメーション

| 動き | 値 |
|---|---|
| ブート文のフェードイン | 0.4s |
| 一覧の行 | 透明＋左へ -8px から 0 へ、0.2s `linear`、遅延 `0.3s + 行番号 × 0.07s`（`style="--i:N"`） |
| キャレット | 幅 .55em・高さ 1.05em の塊、`steps(1)` で 1s ごとに点滅 |
| ホバー | 背景 .15s、色 .2s。左に 2px の `--accent` を `inset` の box-shadow で出す |

`prefers-reduced-motion: reduce` では時間を 0.01ms にして止める（CSS に入っている）。

## やってはいけないこと

- 角丸、ぼかし影、グラデーション背景、白い背景を使わない。
- 蛍光グリーン以外を主役にしない。青（`--info`）と橙（`--warn`）は脇役に限る。
- 等幅以外のフォントを本文に使わない。
- 発光を全体に付けない。走査線の濃度を上げて文字を読みにくくしない。
- 本物のターミナルを装う場合でも、入力できないものを入力できそうに見せない。クリックできる行は必ずリンクかボタンにする。

## 確認

`assets/example.html` をブラウザで開き、行の遅延表示・キャレットの点滅・ホバー時の左バーと発光・幅 50rem 未満での列の省略を確かめる。
