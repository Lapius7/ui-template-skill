---
name: ui-minimal
description: ミニマル（白地・細い文字・広い余白・1px の罫線だけ）の UI を新規サイトに再現するスキル。「ミニマルなサイト」「余白を活かした静かな UI」「文字だけのシンプルな一覧」と頼まれたときに使う。Recreates a minimal UI (white, light-weight type, wide letter-spacing, hairline rules only, slow blur-in and hover-expand motion) on a new site.
---

# Minimal UI

白い背景、細い文字、広い字間と余白、1px の罫線だけで「静かな」画面を作る UI タイプです。装飾はなく、動きはゆっくりした出現と、ホバーで説明が開く程度です。値は実在のデザイン（https://skills.lapius7.com/10）から抽出しました。

## 使い方

1. `assets/minimal.css` をコピーして読み込む。クラス名はすべて `mn-` で始まる。
2. `assets/example.html` をひな形にして、中身を差し替える。
3. フォントを読み込む（下記）。余白・字間・動きは CSS 変数とクラスに入っているので変えない。

## フォント

| 用途 | フォント |
|---|---|
| すべて | Zen Kaku Gothic New 300 / 400（Latin のフォールバックに Inter 300 / 400） |

本文の weight は **300**（細字）。400 は小見出しだけ。太字は使わない。本文 15px、行間 2。大見出しは `clamp(2rem, 5vw, 3.2rem)`、行間 1.4、letter-spacing .08em。

## デザイントークン

| 変数 | 値 | 使いどころ |
|---|---|---|
| `--background` | `#fff` | 背景 |
| `--foreground` | `#151515` | 文字、選択中の下線 |
| `--text-secondary` | `#555` | 説明文 |
| `--text-muted` | `#9a9a9a` | キャプション、種別、非選択のタブ |
| `--border` | `#d9d9d9` | 入力欄の下線 |
| `--border-subtle` | `#ececec` | 一覧の罫線、セクションの境界 |
| `--surface-muted` | `#f6f6f6` | コード欄の背景（唯一の塗り） |
| `--ease` | `cubic-bezier(.16, 1, .3, 1)` | すべての動き |

アクセント色はない。色は文字の濃淡だけで作る。

## レイアウト

- 本文幅は `max-width: 44rem` の 1 カラム、左右 24px。上の余白は **`22vh`**（詳細ページは `14vh`）、下は 200px。
- 上から「キャプション（12px、letter-spacing .3em、`--text-muted`）→ 大見出し → コントロール（上 72px・下 32px）→ 一覧 → 薄いフッターの文字」。
- 一覧は罫線だけ。各行は `padding: 20px 0`、上に `1px solid --border-subtle`、最後の行だけ下にも引く。左に名前（20px、letter-spacing .04em）、右に種別（11px、letter-spacing .24em、`--text-muted`）を baseline で揃える。
- 枠・塗り・影・角丸は使わない。区切りは罫線と余白だけ。
- フッターは大きな文字を `opacity: .25` で置く程度に留める。

## コンポーネント

- **タブ**: 枠も背景もない文字。非選択は `--text-muted`、選択中は `--foreground` と `box-shadow: 0 1px var(--foreground)` の下線。間隔 24px。
- **検索**: 下線だけの入力欄（`1px solid --border`、幅 11rem）。フォーカスで下線が `--foreground` に変わる。
- **リンクボタン**: 下線 1px だけ。ホバーで letter-spacing が .1em → .2em に広がる。
- **セクション**: 上に 1px の罫線、padding 24px 0 8px、見出しは weight 400・letter-spacing .1em。
- **コード欄**: `--surface-muted` の塗りだけ（枠なし）。

## アニメーション

すべてゆっくりで、`--ease` を使う。

| 動き | 値 |
|---|---|
| キャプションのフェードイン | 1.6s |
| 大見出し | 透明＋`blur(14px)` から鮮明に、1.6s、0.2s 遅れ |
| 一覧の行 | 下 12px・`blur(8px)`・透明から、1.1s、遅延 `0.5s + min(行番号, 8) × 0.09s` |
| 行のホバー／フォーカス | 説明が開く（`grid-template-rows: 0fr → 1fr`、.6s、同時に opacity .4s）。行の `padding-left` が 0 → 14px（.5s） |
| タブ・入力 | 色・下線 .3s |

`prefers-reduced-motion: reduce` では動きを止める（CSS に入っている）。

## やってはいけないこと

- 影、角丸、アクセントカラー、背景画像、グラデーション、アイコンを足さない。
- weight 500 以上を使わない。大きな文字ほど細くする。
- 余白を詰めない。見出しの上の `22vh` と行の `padding: 20px 0` を削らない。
- ホバーで色を反転させない。動きは余白と説明の展開だけにする。
- 動きを速くしない（1 秒未満の出現を作らない。操作への反応は .3〜.6s）。

## 確認

`assets/example.html` を開き、見出しがぼかしから現れること、行が順に浮かぶこと、ホバーで説明が開いて行が少し右へ動くことを確かめる。
