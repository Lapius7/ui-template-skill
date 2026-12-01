<div align="center">

<p align="center">
  <img src="docs/images/overview.png" alt="Terminal・Neo-Brutalism・Minimal の UI プレビュー" width="100%">
</p>

<p align="center"><a href="README.md">English</a> | <b>日本語</b></p>

<h1 align="center">UI Template SKILL</h1>

<h3 align="center">UI のタイプを指定するだけで、AI エージェントが新しいサイトにその見た目を作る。</h3>

<p align="center">Terminal・Neo-Brutalism・Minimal の 3 つのエージェント用スキルです。1 つのスキルが 1 つの UI タイプで、色・フォント・間隔・影・動きを正確な値で載せています。そのまま使える CSS と HTML の例も付いています。</p>

<p align="center">
  <img alt="Skills: 3" src="https://img.shields.io/badge/skills-3-5cff8a?style=flat-square&labelColor=0a0e0b">
  <img alt="Plain CSS" src="https://img.shields.io/badge/CSS-no%20framework-ff4f8b?style=flat-square&logo=css3&logoColor=white">
  <img alt="Agent Skills" src="https://img.shields.io/badge/Agent%20Skills-SKILL.md-ffd23f?style=flat-square&labelColor=14111f">
  <a href="https://github.com/Lapius7/ui-template-skill/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/Lapius7/ui-template-skill?style=flat-square&color=e3b341&logo=github"></a>
  <a href="https://github.com/Lapius7/ui-template-skill/commits/main"><img alt="Last commit" src="https://img.shields.io/github/last-commit/Lapius7/ui-template-skill?style=flat-square&color=3b82f6"></a>
</p>

<p align="center">
  <a href="#使い方">使い方</a> ·
  <a href="#3-つのスキル">3 つのスキル</a> ·
  <a href="#スキルの構成">構成</a> ·
  <a href="#注意">注意</a>
</p>

</div>

---

エージェントには、見た目の名前を挙げて頼みます。たとえば「`ui-neo-brutalism` の見た目でランディングページを作って」です。エージェントはスキルを読み、CSS をコピーして、例のページを自分のサイトの中身に差し替えます。

## 特長

- **1 スキルが 1 タイプ。** 見た目を選ぶだけで、スタイルが混ざりません。
- **正確な値。** 色の 16 進値、文字の太さ、枠の太さ、影のずれ、イージング、遅延を、説明ではなく数値で書いています。
- **すぐ使える部品。** スキルごとに素の CSS と HTML の例が付きます。フレームワークもビルドも要りません。
- **やってはいけないこと。** 見た目が崩れる例（Neo-Brutalism でぼかした影を使うなど）を、スキルごとに挙げています。
- **動きを減らす設定。** どの CSS も `prefers-reduced-motion` に従います。

## 使い方

[skills CLI](https://github.com/vercel-labs/skills) で 3 つまとめて入れます。

```sh
pnpm dlx skills add Lapius7/ui-template-skill
```

1 つだけ使うなら、エージェントの skills フォルダにコピーします。

```sh
git clone https://github.com/Lapius7/ui-template-skill
cp -r ui-template-skill/skills/ui-terminal ~/.claude/skills/
```

## 3 つのスキル

| スキル | 見た目 |
|---|---|
| `ui-terminal` | 黒に近い背景に蛍光グリーン、IBM Plex Mono、走査線、`ls -l` 風の一覧、`[ ボタン ]`、点滅するキャレット |
| `ui-neo-brutalism` | 3px の黒枠、ぼかさない影、ベタ塗りのパステルカード、傾いた強調語、弾むホバー |
| `ui-minimal` | 白地、細い文字、広い字間、1px の罫線、ゆっくりしたぼかし表示、ホバーで開く行 |

<details>
<summary>各スキルが決めている値</summary>

| | Terminal | Neo-Brutalism | Minimal |
|---|---|---|---|
| フォント | IBM Plex Mono（日本語は Plex Sans JP） | Space Grotesk、M PLUS Rounded 1c | Zen Kaku Gothic New、Inter |
| 背景 | `#0a0e0b` | `#e8e0ff` | `#fff` |
| アクセント | `#5cff8a` | `#ff4f8b` `#6ee7b7` `#ffd23f` | なし（文字の太さだけ） |
| 角 | 角丸なし | 12〜22px | なし |
| 影 | なし（文字の発光のみ） | 3〜11px、ぼかさない | なし |
| 動き | 0.2s の linear スライド、`steps(1)` のキャレット | 行き過ぎて戻るイージング `cubic-bezier(.34,1.56,.64,1)` | ゆったりした `cubic-bezier(.16,1,.3,1)`、1.1〜1.6s |

</details>

## スキルの構成

```text
skills/ui-<タイプ>/
├── SKILL.md          # トークン、レイアウト、部品、動き、禁止事項
└── assets/
    ├── <タイプ>.css   # 素の CSS。変数と部品、接頭辞つきのクラス
    └── example.html  # すべての部品を使った小さなページ
```

クラス名には接頭辞（`t-`・`nb-`・`mn-`）が付くので、ほかのスタイルと併用できます。

## 注意

> [!NOTE]
> 例のフォントは Google Fonts から読み込みます。オフラインで動かすときは、自分のサーバーに置いてください。

> [!NOTE]
> 値は [skills.lapius7.com](https://skills.lapius7.com) の 3 つのデザイン（`/2` Terminal、`/4` Neo-Brutalism、`/10` Minimal）から取りました。詳細ページ用のクラス（`.t-bar`、`.nb-panel`、`.mn-detail`）とスマホ幅は、元のデザインとの見比べをしていません。

## コントリビュート

Issue と Pull Request を歓迎します。[CONTRIBUTING.md](CONTRIBUTING.md) を読んでください。セキュリティ上の問題は [SECURITY.md](SECURITY.md) の方法で報告してください。
