<div align="center">

<p align="center"><a href="README.md">English</a> | <b>日本語</b></p>

<h1 align="center">UI Template SKILL</h1>

<h3 align="center">UI のタイプを AI エージェントに渡して、新しいサイトで再現させる。</h3>

<p align="center">Terminal・Neo-Brutalism・Minimal の 3 つの SKILL です。1 つの SKILL が 1 つの UI タイプで、色・フォント・間隔・影・動きを正確な値で載せています。そのまま使える CSS と HTML の例も付いています。</p>

<p align="center">
<img alt="skills: 3" src="https://img.shields.io/badge/skills-3-5cff8a?style=flat-square&labelColor=0a0e0b">
<img alt="plain CSS" src="https://img.shields.io/badge/CSS-no%20framework-ff4f8b?style=flat-square&logo=css3&logoColor=white">
<img alt="Agent Skills" src="https://img.shields.io/badge/Agent%20Skills-SKILL.md-ffd23f?style=flat-square&labelColor=14111f">
<img alt="Claude Code" src="https://img.shields.io/badge/Claude%20Code-ready-e8833a?style=flat-square">
</p>

<p align="center">
<a href="#使い方">使い方</a> · <a href="#3-つの-skill">3 つの SKILL</a> · <a href="#skill-の構成">構成</a> · <a href="#元にしたデザイン">元にしたデザイン</a>
</p>

</div>

## 使い方

[skills CLI](https://github.com/vercel-labs/skills) で 3 つまとめて入れます。

```sh
pnpm dlx skills add Lapius7/ui-template-skill
```

手でコピーする場合は、使いたい SKILL をエージェントの skills フォルダに置きます。

```sh
git clone https://github.com/Lapius7/ui-template-skill
cp -r ui-template-skill/skills/ui-terminal ~/.claude/skills/
```

あとは、タイプの名前を挙げて頼むだけです。

> `ui-neo-brutalism` の見た目で、ランディングページを作って。

## 3 つの SKILL

| SKILL | 見た目 | プレビュー |
|---|---|---|
| `ui-terminal` | 黒に近い背景に蛍光グリーン、IBM Plex Mono、走査線、`ls -l` 風の一覧、`[ ボタン ]`、点滅するキャレット | <img src="docs/images/terminal.png" alt="Terminal のプレビュー" width="320"> |
| `ui-neo-brutalism` | 3px の黒枠、ぼかさない影、ベタ塗りのパステルカード、傾いた強調語、弾むホバー | <img src="docs/images/neo-brutalism.png" alt="Neo-Brutalism のプレビュー" width="320"> |
| `ui-minimal` | 白地、細い文字、広い字間、1px の罫線、ゆっくりしたぼかし表示、ホバーで開く行 | <img src="docs/images/minimal.png" alt="Minimal のプレビュー" width="320"> |

<details>
<summary>各 SKILL が決めている値</summary>

| | Terminal | Neo-Brutalism | Minimal |
|---|---|---|---|
| フォント | IBM Plex Mono（日本語は Plex Sans JP） | Space Grotesk、M PLUS Rounded 1c | Zen Kaku Gothic New、Inter |
| 背景 | `#0a0e0b` | `#e8e0ff` | `#fff` |
| アクセント | `#5cff8a` | `#ff4f8b` `#6ee7b7` `#ffd23f` | なし（文字の太さだけ） |
| 角 | 角丸なし | 12〜22px | なし |
| 影 | なし（文字の発光のみ） | 3〜11px、ぼかさない | なし |
| 動き | 0.2s の linear スライド、`steps(1)` のキャレット | 行き過ぎて戻るイージング `cubic-bezier(.34,1.56,.64,1)` | ゆっくりした `cubic-bezier(.16,1,.3,1)`、1.1〜1.6s |

</details>

## SKILL の構成

```text
skills/ui-<タイプ>/
├── SKILL.md          # トークン、レイアウト、コンポーネント、動き、禁止事項
└── assets/
    ├── <タイプ>.css   # 素の CSS。変数とコンポーネント、接頭辞つきのクラス
    └── example.html  # すべての部品を使った小さなページ
```

エージェントは `SKILL.md` を読み、CSS をコピーし、`example.html` を新しいサイトの中身に合わせて直します。クラス名には接頭辞（`t-`・`nb-`・`mn-`）が付いているので、ほかのスタイルと併用できます。

> [!NOTE]
> 例のフォントは Google Fonts から読み込みます。オフラインで動かすときは、自分のサーバーに置いてください。

## 元にしたデザイン

値は [skills.lapius7.com](https://skills.lapius7.com) の 3 つのデザイン（`/2` Terminal、`/4` Neo-Brutalism、`/10` Minimal）から取っています。サイト固有の内容は含みません。
