---
name: ui-neo-brutalism
description: ネオブルータリズム（太い黒枠・ずらした硬い影・ポップな原色・傾いた見出し）の UI を新規サイトに再現するスキル。「ネオブルータリズム」「ポップで太い枠のUI」「ずれた影のカード」「かわいいブルータリスト」と頼まれたときに使う。Recreates a neo-brutalist UI (3px ink borders, hard offset shadows, flat pastel cards, rotated highlighted headings, springy hover) on a new site.
---

# Neo-Brutalism UI

太い黒枠、ぼかさない影、ベタ塗りの明るい色、少し傾いた見出しで「ポップで手触りのある」画面を作る UI タイプです。値は実在のデザイン（https://skills.lapius7.com/4）から抽出しました。

## 使い方

1. `assets/neo-brutalism.css` をコピーして読み込む。クラス名はすべて `nb-` で始まる。
2. `assets/example.html` をひな形にして、中身を差し替える。
3. フォントを読み込む（下記）。枠の太さ・影の量・色は CSS 変数とクラスに入っているので変えない。

## フォント

| 用途 | フォント |
|---|---|
| 見出し・カードの題 | Space Grotesk 700（Google Fonts は 700 まで） |
| 本文・ボタン（日本語もここ） | M PLUS Rounded 1c 400 / 700 |

見出しは `clamp(2.4rem, 8vw, 6rem)`、行間 1.2、letter-spacing -.02em。本文 15px、行間 1.8、weight 400。ボタン・タブ・タグ・見出しは weight 700。元のデザインは 500 / 800 と書いているが、読み込む字形が 400 / 700 だけなので実際の見た目はこの値になる。

## デザイントークン

| 変数 | 値 | 使いどころ |
|---|---|---|
| `--background` | `#e8e0ff` | ページ背景（薄い紫） |
| `--surface` | `#fff` | パネル、入力欄、ボタン |
| `--ink` | `#14111f` | 文字・すべての枠線・すべての影 |
| `--text-secondary` / `--text-muted` | `#2f2a45` / `#5b5473` | 説明文 |
| `--pink` | `#ff4f8b` | 主ボタン、見出しのハイライト |
| `--mint` | `#6ee7b7` | 2 つ目のハイライト |
| `--yellow` | `#ffd23f` | 選択中、ピル、コピーボタン |
| `--orange` | `#ff9f1c` | 警告・補助 |
| `--card-1`〜`--card-5` | `#ffd6e7` `#c6f0dc` `#ffe28a` `#cfd8ff` `#ffc9a8` | カード背景。1 から順に繰り返す |

黒（`--ink`）は純黒にしない。文字・枠・影はすべてこの色で揃える。

## 構造のルール

- 枠は **3px solid `--ink`**（小さいタグ・コピーボタンだけ 2px）。
- 影は **ぼかさず右下にずらす**。`box-shadow: Xpx Xpx var(--ink)`。大きさの段階: タブ 3px、ボタン 4px、見出しのハイライト 5px、パネル 6px、カード 7px。
- 角丸: タブ・入力 12px、ボタン 14px、パネル 20px、カード 22px、ピル・タグ 999px、見出しのハイライト 14px。
- 幅は `max-width: 76rem`、左右 24px、上 48px、下 160px。カードは `repeat(auto-fill, minmax(18.5rem, 1fr))`、間隔 28px。
- 見出しの強調語は `<mark>`（ピンク、`rotate(-2deg)`）と `<mark class="b">`（ミント、`rotate(2deg)`）。ヒーロー上部のピルは黄色で `rotate(-3deg)`。
- カードの背景は 5 色を順番に。カードのタグ（小さなピル）は白。

## アニメーション

押すと沈み、浮かせるとせり上がる動きが核です。イージングは `cubic-bezier(.34, 1.56, .64, 1)`（行き過ぎて戻る）で、`transform` と `box-shadow` に使う。

| 要素 | 値 |
|---|---|
| ボタン ホバー | `translate(-2px,-2px)`、影 4px → 6px（.2s） |
| ボタン 押下 | `translate(3px,3px)`、影 1px |
| タブ ホバー | `translate(-1px,-1px)`、影 3px → 5px |
| タブ 選択中 | 黄色、`translate(2px,2px)`、影 1px（押し込まれた状態） |
| カード ホバー | `translate(-4px,-4px) rotate(-.6deg)`、影 7px → 11px（.25s） |
| カード 押下 | `translate(4px,4px)`、影 2px |
| 登場: ピル | 回転 -6deg・拡大 0 から（.5s） |
| 登場: 見出しの語 | 下 40px から上がる、語ごとに 0.1s ずつ遅延（.55s） |
| 登場: カード | 縮小 .6・回転 ±4deg（交互）から、遅延 `0.2s + min(行番号, 8) × 0.05s`（.5s） |

`prefers-reduced-motion: reduce` では動きを止める（CSS に入っている）。

## やってはいけないこと

- ぼかした影（`blur` のある `box-shadow`）、半透明、細い枠、グラデーションを使わない。
- 枠・影の色を `--ink` 以外にしない。影の方向を混ぜない（常に右下）。
- パステルを増やしすぎない。色はトークンの範囲だけを使い、1 画面でカードの背景が 5 色を超えないようにする。
- 見出しを傾けすぎない（±3deg まで）。本文は傾けない。
- 動かすのは `transform` と `box-shadow` だけにして、レイアウトを動かさない。

## 確認

`assets/example.html` を開き、ホバーで影が伸びて要素が浮くこと、押すと沈むこと、カードが交互の向きで弾むように現れることを確かめる。
