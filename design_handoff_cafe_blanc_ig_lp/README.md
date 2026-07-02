# Handoff: café Blanc — Instagram 誘導 LP

## Overview

島根県松江市のカフェ「café Blanc（カフェ ブラン）」の Instagram 誘導を目的とした 1 ページの LP（ランディングページ）です。既存サイト（http://www.cafeblanc.jp/）からの派生ではなく、Instagram（@cafeblanc_matsue）へのフォロー導線に特化した縦スクロール型の単一ページとして設計されています。

**主なゴール**

- ブランドの世界観（「Blanc = 白」＝ 何色にも染まらない存在）を短時間で伝える
- Instagram アカウントへのフォロー誘導 CTA を明確化
- 学園店・田和山店の店舗情報を確実に届ける
- 管理機能は持たない（後述の Instagram セクションは意図的にギャラリーを持たない設計）

## About the Design Files

このバンドルに含まれる `reference/index.html` は **HTML で作成されたデザインリファレンス** です。想定される見た目・レイアウト・インタラクションを示したプロトタイプであり、**そのままプロダクションに投入するコードではありません**。

実装者のタスクは、このデザインを **導入先コードベースの既存環境**（Next.js / Nuxt / Astro / WordPress / 静的サイトジェネレータ など）に沿って再現することです。導入先がまだない場合は、以下の観点から最適な選択肢を決めてください：

- 更新頻度：低い（月に数回程度）→ 静的サイトジェネレータ推奨（**Astro / Eleventy / Next.js SSG**）
- SEO 要件：あり（ローカルビジネスのため）→ SSR / SSG 必須、CSR SPA は非推奨
- ホスティング：Vercel / Netlify / Cloudflare Pages などの静的ホスティング推奨

## Fidelity

**High-fidelity (hifi)** — 最終的な色・タイポグラフィ・スペーシング・インタラクションを含む、ピクセルパーフェクトを目指したモックアップです。実装時は本ドキュメントの数値をそのまま踏襲してください。

例外：

- ヒーロー画像は AI 生成のプレースホルダー写真です。**実際の店舗写真に差し替え前提**（後述「Assets」参照）。
- Instagram セクションは意図的に投稿ギャラリーを持たない構成です（後述「Instagram Section の設計方針」参照）。

## Screens / Views

このデザインは 1 ページ（縦スクロール）で、以下 6 セクションで構成されます。

---

### 1. Global Navigation（固定ヘッダー）

**Purpose**: 常時 Instagram への導線を提示

**Layout**:
- `position: fixed; top: 0; left: 0; right: 0; z-index: 50`
- `display: flex; justify-content: space-between; align-items: center`
- Padding: `22px 36px`（初期）→ スクロール時 `14px 36px` に縮小
- スクロール量が 30px を超えたら `.scrolled` クラスを付与し、背景を `rgba(255,255,255,.92)` + `backdrop-filter: blur(10px)` + 下端 1px ボーダー `rgba(0,0,0,.06)`

**Components**:

| 要素 | 内容 | スタイル |
|---|---|---|
| ロゴ | `café Blanc`（Blanc は italic） | `font-family: "Cormorant Garamond"`, `font-size: 22px`, `letter-spacing: .18em`, color: `#1a1a1a` |
| CTA ボタン | Instagram アイコン + "Follow" | `font-family: "Cormorant Garamond"`, `font-size: 14px`, `letter-spacing: .22em`, `text-transform: uppercase`, `padding: 10px 18px`, `border: 1px solid #1a1a1a`, `border-radius: 999px` |
| CTA ホバー | 背景反転 | `background: #1a1a1a; color: #fff`（transition 0.25s ease） |

**Behavior**:
- ロゴクリック → `#top` へスムーズスクロール
- Follow クリック → `https://www.instagram.com/cafeblanc_matsue/` を新規タブで開く

---

### 2. Hero Section

**Purpose**: 第一印象の設計。世界観 + 店舗名 + 営業情報の要約。

**Layout**:
- `min-height: 100vh`, `padding: 120px 32px 80px`
- `display: grid; place-items: center`
- 背景に写真を全面配置（object-fit: cover, object-position: center 55%）
- 写真上に白のグラデーションオーバーレイを重ねてテキストの可読性を確保

**背景写真の処理**:
- ソース：`assets/hero.jpg`
- CSS フィルタ：`filter: saturate(.55) brightness(1.02) contrast(.96)`（モノトーン基調に馴染ませる）
- オーバーレイ：
  ```css
  background:
    linear-gradient(180deg,
      rgba(255,255,255,.55) 0%,
      rgba(255,255,255,.2)  30%,
      rgba(255,255,255,.3)  60%,
      rgba(255,255,255,.9)  100%),
    radial-gradient(ellipse at 50% 38%, rgba(255,255,255,.55), transparent 55%);
  ```

**Components**:

| 要素 | 内容 | スタイル |
|---|---|---|
| eyebrow | `café Blanc — since Matsue` | `font-family: "Cormorant Garamond"`, `font-size: 13px`, `letter-spacing: .45em`, `text-transform: uppercase`, color: `#4a4a4a`, `margin-bottom: 28px` |
| メインコピー（h1） | 「白の余白に、\nあなたの色を。」 | `font-family: "Shippori Mincho"`, `font-weight: 500`, `font-size: clamp(36px, 5.4vw, 64px)`, `line-height: 1.55`, `letter-spacing: .16em`, `color: #1a1a1a`, `margin-bottom: 36px`, `text-wrap: balance` |
| サブコピー | 「島根県松江市から、ゆっくり流れる時間を。\nパスタとスイーツとドリンクを、夜まで。」 | `font-family: "Noto Serif JP"`, `font-size: 15px`, `color: #7a6a5a`（実装時は `#7a7a78`）, `letter-spacing: .22em`, `line-height: 2.2`, `margin-bottom: 48px` |
| メタ情報 | 学園店 • 田和山店 • 11:30 — 21:30 | `font-family: "Cormorant Garamond"`, `font-size: 12px`, `letter-spacing: .35em`, `text-transform: uppercase`, color: `#4a4a4a`, ドット区切りは 3×3 の circle, `#7a7a78` |
| スクロールキュー | 縦線 + `scroll` テキスト | 縦線は 1px × 48px, `linear-gradient(to bottom, #4a4a4a, transparent)`, `animation: scrollPulse 2.2s ease-in-out infinite`（後述） |

**Animation — scrollPulse**:
```css
@keyframes scrollPulse {
  0%, 100% { transform: scaleY(.4); transform-origin: top; opacity: .5; }
  50%      { transform: scaleY(1);  transform-origin: top; opacity: 1; }
}
```

---

### 3. About Section — Blanc とは

**Purpose**: 「Blanc（白）」というブランドコンセプトの説明。既存サイトの About 文を踏襲。

**Layout**:
- Section: `padding: 140px 0 140px`, background `#ffffff`
- 内部 wrap: `max-width: 1180px; padding: 0 32px`
- 2 カラムグリッド：`grid-template-columns: 1fr 1.1fr; gap: 80px; align-items: center`
- モバイル（≤ 880px）：単一カラムに変わり、visual → copy の順

**Components**:

**左カラム — About Visual**:
- `aspect-ratio: 4/5`, `border-radius: 2px`, `box-shadow: 0 24px 48px -24px rgba(0,0,0,.18)`
- 中身は現状プレースホルダー（`.ph` — 45°ストライプパターン、モノスペースの説明）
- 装飾：`::before` で `-14px` オフセットの 1px ボーダー `#c9c9c7`（額縁効果）
- 右下に黒タグ：「est. café Blanc」— `background: #1a1a1a; color: #fff; padding: 14px 22px; font-family: "Cormorant Garamond"; font-style: italic; font-size: 14px; letter-spacing: .2em; position: absolute; bottom: -22px; right: -22px`

**右カラム — About Copy**:
- eyebrow: `about us` — `font-family: "Cormorant Garamond"; font-size: 13px; letter-spacing: .35em; text-transform: uppercase; color: #7a7a78; margin-bottom: 24px`
- h2: 「ブランとは」 + small: `— in french, it means "white"` — `font-family: "Shippori Mincho"; font-weight: 500; font-size: 40px; letter-spacing: .16em; line-height: 1.5; margin-bottom: 32px`
- lead 段落: 「Blanc（ブラン）とは、\nフランス語で「白」という意味です。」 — `font-size: 17px; color: #1a1a1a; font-family: "Shippori Mincho"`
- 本文段落 2 つ（既存サイトの文を短縮したもの）— `font-family: "Noto Serif JP"; font-size: 15px; line-height: 2.2; color: #4a4a4a; margin-bottom: 20px`
- mood ブロック（4 シーンの引用）：
  - `padding: 24px 28px; border-left: 1px solid #1a1a1a; font-family: "Shippori Mincho"; font-size: 14px; line-height: 2.4; color: #4a4a4a; letter-spacing: .1em`
  - 4 行：「ご友人と会話がはずむランチ」「少し日常から離れ、ご自分一人の時間をゆっくり楽しむカフェ」「大切な人とのお二人だけの時間」「まだまだ話が尽きない深夜のカフェ‥‥」

---

### 4. Instagram CTA Block

**Purpose**: 中盤における Instagram フォロー誘導の主 CTA。

**⚠ 重要 — Instagram Section の設計方針**:

このセクションは **意図的にギャラリー（投稿サムネイル）を持たない構成** です。理由：

1. Instagram Basic Display API は 2024 年 12 月に廃止済み
2. Instagram Graph API はビジネスアカウント + Facebook ページ連携 + サーバー実装が必須で、静的サイトには過剰
3. 埋め込みサービス（Behold / SnapWidget 等）は外部依存のため将来の破損リスクがある
4. **管理者による手動更新は行わない要件**

よって、投稿サムネイルの代わりに「言葉 + 大きな CTA ボタン」で構成し、実際の投稿は Instagram 側で見てもらう導線設計になっています。実装時、この方針を安易に「後で埋め込みを追加」と拡張しないでください。

**Layout**:
- `padding: 160px 0 160px`, background `#f4f4f3`, 上下 1px ボーダー `#e2e2e0`
- 内部 `.ig-inner`: `text-align: center; max-width: 720px; margin: 0 auto`

**Components**:

| 要素 | 内容 | スタイル |
|---|---|---|
| eyebrow | `follow us on instagram` | `font-family: "Cormorant Garamond"; font-size: 13px; letter-spacing: .4em; color: #7a7a78; text-transform: uppercase; margin-bottom: 32px` |
| h2 | 「日々の白を、\nInstagram でお届けしています。」 | `font-family: "Shippori Mincho"; font-weight: 500; font-size: clamp(28px, 3.6vw, 40px); letter-spacing: .18em; line-height: 1.65; margin-bottom: 36px; text-wrap: balance` |
| リード | 「季節のスイーツ、新しいメニュー、店内のひととき。\nブランの日常を、そのままお届けしています。」 | `font-family: "Noto Serif JP"; font-size: 15px; color: #4a4a4a; line-height: 2.4; max-width: 540px; margin: 0 auto 56px` |
| CTA ボタン | Instagram アイコン + `Follow on Instagram` | 詳細下記 |
| ハンドル | `@cafeblanc_matsue` | `font-family: "Cormorant Garamond"; font-size: 14px; letter-spacing: .3em; color: #4a4a4a; margin-top: 22px` |

**CTA ボタン (.ig-cta) 詳細スタイル**:
```css
display: inline-flex;
align-items: center;
gap: 16px;
padding: 22px 44px;
background: #1a1a1a;
color: #fff;
border-radius: 0;              /* 角丸なし、モノトーン基調と合わせる */
font-family: "Cormorant Garamond";
font-size: 16px;
letter-spacing: .3em;
text-transform: uppercase;
transition: background .25s ease, transform .25s ease;

/* hover */
&:hover {
  transform: translateY(-2px);
  background: #000;
}

/* icon */
.ig-icon { width: 22px; height: 22px; }
```

Instagram アイコンはインライン SVG（`stroke-width: 1.6; fill: none`）。

---

### 5. Stores Section — 店舗情報

**Purpose**: 学園店・田和山店の実店舗情報の提示。

**Layout**:
- `padding: 140px 0 100px; background: #ffffff`
- section-head（中央揃え）+ 2 カラムグリッド `grid-template-columns: 1fr 1fr; gap: 40px`
- モバイル：単一カラムに切り替え

**section-head**:
- eyebrow: `our shops`
- h2: 「松江市内に二店舗」 — `font-family: "Shippori Mincho"; font-weight: 500; font-size: clamp(30px, 3.8vw, 42px); letter-spacing: .2em; line-height: 1.5`

**Store Card (.store)**:

| プロパティ | 値 |
|---|---|
| 背景 | `#ffffff` |
| ボーダー | `1px solid #e2e2e0` |
| ホバー | `transform: translateY(-4px)`, `box-shadow: 0 24px 48px -24px rgba(0,0,0,.18)` |
| 画像 | `.store-img { aspect-ratio: 16/10 }` — 現状プレースホルダー |
| ラベル | 画像左上に `No. 01` / `No. 02` — 白背景 `#fff`, 黒テキスト `#1a1a1a`, `font-family: "Cormorant Garamond"; font-style: italic; font-size: 13px; letter-spacing: .25em; padding: 6px 14px` |
| body | `padding: 36px 36px 36px` |
| 店名（日本語） | `font-family: "Shippori Mincho"; font-weight: 500; font-size: 28px; letter-spacing: .15em` |
| 店名（英語） | `font-family: "Cormorant Garamond"; font-style: italic; font-size: 14px; letter-spacing: .3em; color: #7a7a78` |
| 区切り線 | `height: 1px; background: #e2e2e0` |

**Store info (dl.store-info)** — 2 カラムグリッド `grid-template-columns: 90px 1fr; gap: 12px 18px`:

- **dt**: `font-family: "Cormorant Garamond"; font-size: 11px; letter-spacing: .3em; color: #7a7a78; text-transform: uppercase`
- **dd**: `font-family: "Noto Serif JP"; color: #1a1a1a; font-size: 14px`
- **dd small**: `font-size: 12px; color: #7a7a78; margin-top: 4px`

**学園店 データ**:
- Address: 松江市学園2丁目31-8
- Tel: 0852-28-8064
- Hours: 11:30 — 21:30（small: L.O. 21:00 / 定休日なし）
- Seats: 31席（small: 全席禁煙）
- Parking: 11台
- Google Map リンク: `https://goo.gl/maps/UOzLe`
- 電話リンク: `tel:0852288064`

**田和山店 データ**:
- Address: 松江市乃白町字薬師前20-2（small: ※カーナビや一部地図アプリでは正しく表示されない場合があります。Googleマップで「松江カフェブラン田和山店」とご検索ください。）
- Tel: 0852-67-6200
- Hours: 11:30 — 21:30（small: L.O. 21:00 / 定休日なし）
- Seats: 40席（small: 全席禁煙）
- Parking: 共有130台
- Google Map リンク: `https://goo.gl/maps/QdPE2`
- 電話リンク: `tel:0852676200`

**Action buttons (.btn-line)**:
- Google Map + Call の 2 つ
- `padding: 12px 20px; font-family: "Cormorant Garamond"; font-size: 12px; letter-spacing: .25em; text-transform: uppercase; color: #1a1a1a; border: 1px solid #1a1a1a`
- ホバー：`background: #1a1a1a; color: #fff`

**Hours strip（両店共通の営業時間帯）**:
- `margin: 80px auto 0; max-width: 720px; text-align: center; padding: 28px 32px; border-top: 1px solid #e2e2e0; border-bottom: 1px solid #e2e2e0`
- label: `opening hours`（`font-size: 12px; letter-spacing: .4em; color: #7a7a78; text-transform: uppercase`）
- hours: `11:30 — 21:30`（`font-family: "Shippori Mincho"; font-size: 22px; letter-spacing: .15em`）
- note: `L.O. 21:00 / 両店とも定休日はございません`（`font-size: 12px; color: #7a7a78`）

---

### 6. Footer CTA

**Purpose**: ページ末尾の最終フォロー誘導。ダーク背景で視覚的アンカー。

**Layout**:
- `background: #1a1a1a; color: #fff; padding: 140px 0 60px`
- 中央揃え、`max-width: 1180px; padding: 0 32px`

**Components**:

| 要素 | 内容 | スタイル |
|---|---|---|
| eyebrow | `let's stay in touch` | `font-family: "Cormorant Garamond"; font-size: 13px; letter-spacing: .4em; color: rgba(255,255,255,.55); text-transform: uppercase; margin-bottom: 28px` |
| メイン見出し | `Follow us.` | `font-family: "Cormorant Garamond"; font-style: italic; font-weight: 400; font-size: clamp(56px, 9vw, 110px); line-height: 1; letter-spacing: .04em; margin-bottom: 36px` |
| ハンドル | `@cafeblanc_matsue` | `font-family: "Shippori Mincho"; font-size: clamp(20px, 2.4vw, 28px); letter-spacing: .22em; color: rgba(255,255,255,.9)`。`@` のみ `color: rgba(255,255,255,.6); font-family: "Cormorant Garamond"; font-style: italic` |
| サブテキスト | 「毎日の暮らしの中に「ブランに行く」という時間を。\n最新情報はぜひ Instagram でチェックしてください。」 | `font-family: "Noto Serif JP"; font-size: 14px; color: rgba(255,255,255,.6); line-height: 2.2; max-width: 520px; margin: 0 auto 48px` |
| CTA ボタン | `Follow on Instagram` | Base の .ig-cta を反転：`background: #fff; color: #1a1a1a; font-size: 18px; padding: 24px 48px`。ホバー：`background: #f0f0f0; color: #000` |
| footer-meta | ロゴ + コピーライト | 上端に 1px ボーダー `rgba(255,255,255,.12)`, `margin-top: 100px; padding-top: 32px; display: flex; justify-content: space-between; font-family: "Cormorant Garamond"; font-size: 12px; letter-spacing: .25em; color: rgba(255,255,255,.45); text-transform: uppercase` |

コピーライト表記：`© café Blanc — Matsue, Shimane`

## Interactions & Behavior

### Global
- **スムーズスクロール**: `html { scroll-behavior: smooth }` を使用（アンカーリンクは `#top`, `#about`, `#instagram`, `#stores`, `#follow`）
- **リンク遷移**: Instagram / Google Map / 電話は全て `target="_blank" rel="noopener"`（電話 `tel:` を除く）

### Navigation スクロール状態
- スクロール量 > 30px で `.scrolled` クラスを付与
- CSS transition: `background .4s ease, padding .4s ease, box-shadow .4s ease`

### Reveal on Scroll
- 要素に `.reveal` クラスを付与
- 初期状態：`opacity: 0; transform: translateY(28px)`
- IntersectionObserver で監視、`threshold: 0.12, rootMargin: '0px 0px -40px 0px'`
- 可視化時に `.in` クラス付与 → `opacity: 1; transform: none`
- Transition：`opacity 1s ease, transform 1.1s cubic-bezier(.2,.7,.2,1)`
- `.d1` 〜 `.d6` で `transition-delay: .08s * n` の階段状ディレイ
- 一度発火したら `unobserve`（再発火なし）

### ホバー効果まとめ

| 要素 | 変化 |
|---|---|
| `.nav-cta` | 背景と文字色の反転 |
| `.ig-cta`（主） | `translateY(-2px)` + `background: #000` |
| `.ig-cta`（footer 反転版） | `background: #f0f0f0` |
| `.btn-line`（Map/Call） | 背景と文字色の反転 |
| `.store` カード | `translateY(-4px)` + シャドウ表示 |

### モバイル対応
- ブレークポイント：`@media (max-width: 880px)`
- 主な変更：
  - ナビ padding 縮小、フォントサイズ縮小
  - About 2 カラム → 1 カラム（画像は max-width 360px で中央配置）
  - Stores 2 カラム → 1 カラム
  - Footer h2 のサイズ縮小、footer-meta を縦積みに

## State Management

このページは基本的に静的で、動的状態はナビゲーションのスクロール状態のみです。

- `nav.scrolled` — スクロール位置に応じてトグル
- `.reveal.in` — IntersectionObserver の onEnter で 1 度だけ付与（アンオブザーブ）

データフェッチはありません。Instagram API 連携なし。

## Design Tokens

### Colors（モノトーン基調）

| Token | Hex | 用途 |
|---|---|---|
| `--bg` | `#ffffff` | ページ背景（デフォルト） |
| `--bg-soft` | `#f4f4f3` | 分節セクション（Instagram セクション背景） |
| `--paper` | `#ececeb` | プレースホルダー背景 |
| `--line` | `#e2e2e0` | 一般的な区切り線・カードボーダー |
| `--line-d` | `#c9c9c7` | 強めの区切り線（About Visual の額縁など） |
| `--ink` | `#1a1a1a` | メインテキスト・ボタン背景・強調 |
| `--ink-mid` | `#4a4a4a` | 本文グレー |
| `--ink-soft` | `#7a7a78` | 補足・キャプション |
| `--cream` | `#ffffff` | ダーク背景上のテキスト・カードの明色 |

**Shadow**: `--shadow: 0 24px 48px -24px rgba(0, 0, 0, .18)`（About Visual、Store hover）

### Typography

**Font Families**:
- `--serif-jp`: `"Shippori Mincho", "Noto Serif JP", "Hiragino Mincho ProN", serif` — 日本語見出しと日本語のリード
- `--serif-en`: `"Cormorant Garamond", "Shippori Mincho", serif` — 英字ラベル・ボタン・eyebrow
- `--body-jp`: `"Noto Serif JP", "Shippori Mincho", serif` — 日本語本文

Google Fonts で読み込み：
```
Shippori+Mincho:wght@400;500;600
Noto+Serif+JP:wght@300;400;500
Cormorant+Garamond:ital,wght@0,300;0,400;0,500;1,300;1,400
```

**Type Scale**（実測値）:

| クラス | Font | Size | Weight | Line-height | Letter-spacing |
|---|---|---|---|---|---|
| Hero h1 | serif-jp | `clamp(36px, 5.4vw, 64px)` | 500 | 1.55 | .16em |
| Hero eyebrow | serif-en | 13px | 400 | — | .45em |
| Hero sub | serif-jp | 15px | 400 | 2.2 | .22em |
| About h2 | serif-jp | 40px | 500 | 1.5 | .16em |
| About body | body-jp | 15px | 400 | 2.2 | — |
| About lead | serif-jp | 17px | 400 | 2.2 | — |
| IG h2 | serif-jp | `clamp(28px, 3.6vw, 40px)` | 500 | 1.65 | .18em |
| IG lede | body-jp | 15px | 400 | 2.4 | — |
| IG CTA | serif-en | 16px | 400 | — | .3em |
| Stores h2 | serif-jp | `clamp(30px, 3.8vw, 42px)` | 500 | 1.5 | .2em |
| Store name | serif-jp | 28px | 500 | — | .15em |
| Footer h2 | serif-en italic | `clamp(56px, 9vw, 110px)` | 400 | 1 | .04em |
| Footer handle | serif-jp | `clamp(20px, 2.4vw, 28px)` | 400 | — | .22em |

日本語の見出しには `text-wrap: balance` を使用し、本文には `text-wrap: pretty` を使用しています。

### Spacing

- Section padding（縦）: `140px 〜 160px`
- Wrap max-width: `1180px`
- Wrap horizontal padding: `32px`（モバイルは `24px`）
- グリッド gap: `40px`（Stores）, `80px`（About 2 カラム）
- コンポーネント間のマージン: `20px`, `24px`, `28px`, `32px`, `36px`, `48px`, `56px` のスケール

### Border Radius

- ボタン: 一部 `border-radius: 999px`（ナビ CTA、丸ピル型）、Instagram CTA は `0`（角ばり）
- カード：`0`（角なし）
- タグ：`0`
- プレースホルダー：`0`

モノトーン基調に合わせて、丸みは基本的に控えめです。

## Assets

### 現在バンドルされているもの

| ファイル | 用途 | 出所 |
|---|---|---|
| `reference/assets/hero.jpg` | ヒーロー背景写真（2752×1536, PNG形式で保存） | **AI 生成のプレースホルダー**。本番公開前に実店舗写真に差し替え必須 |

### 必要な追加アセット（未同梱）

以下は現状 CSS プレースホルダー（45° ストライプ + モノスペースキャプション）で仮置きされています。本番公開前に **実写に差し替え** てください。

| 位置 | 説明 | 推奨サイズ・比率 |
|---|---|---|
| Hero background | カフェの内観 / コーヒーとスイーツのアップ | 幅 2000px 以上, 16:9 前後 |
| About Visual | 店内の様子（落ち着いた灯り / テーブル席） | 4:5 の縦長 |
| Store 学園店 image | 学園店の外観 or 内観 | 16:10 |
| Store 田和山店 image | 田和山店の外観 or 内観 | 16:10 |

### ロゴ
- 現状：`café Blanc` をテキストで表現（`café` は Cormorant Garamond, `Blanc` は同フォントの italic）
- 実店舗ロゴ画像がある場合、ナビとフッターの `.nav-logo` / `.logo-mark` をロゴ SVG または PNG に差し替え可能

### アイコン
- Instagram アイコン：インライン SVG（stroke ベース）、外部アイコンライブラリ不使用
- Google Map ピン・電話・カメラなどもすべてインライン SVG
- lucide / heroicons への差し替えも可（プロジェクトの選定次第）

## Files

### このパッケージ内

- `README.md` — 本ファイル
- `reference/index.html` — 完全なデザインリファレンス（単一ファイル、CSS/JS インライン）
- `reference/assets/hero.jpg` — Hero 背景の AI 生成プレースホルダー

### 元プロジェクトでのファイル

このパッケージ元は単一 HTML ファイル（`index.html`, 約 1005 行）で、CSS も JS も全てインラインになっています。実装先ではこれをコンポーネント単位に分割することを推奨します。

**推奨コンポーネント分割**（React / Vue いずれでも）:

```
components/
├── SiteNav.tsx           # 固定ヘッダー + Follow CTA
├── HeroSection.tsx       # ファーストビュー
├── AboutSection.tsx      # Blanc とは
├── InstagramCTA.tsx      # 中盤 CTA ブロック
├── StoresSection.tsx     # 2 カラム店舗カード
│   └── StoreCard.tsx     # 1 店舗のカード
├── HoursStrip.tsx        # 営業時間帯まとめ
└── FooterCTA.tsx         # ダーク背景の最終 CTA
```

**共通スタイル** はグローバル CSS / Tailwind theme extend に：

- モノトーンカラートークン（--bg 〜 --ink-soft）
- Google Fonts のインポート
- `.reveal` の IntersectionObserver ヘルパー（useIntersectionObserver フックとして React に移植）
- `.ph`（プレースホルダー）は開発中のみ、本番写真差し替え後に削除可

### 実装時の注意

1. **`text-wrap: balance` / `pretty`** は 2024 年以降の Chromium / Safari で広くサポート。フォールバックが必要な場合はプログレッシブエンハンスメント扱いで OK。
2. **`backdrop-filter: blur(10px)`** は Safari で `-webkit-backdrop-filter` プレフィックスが必要（すでにブラウザ側で吸収されるが、明示しておくと安全）。
3. **`clamp()`** は完全サポート、そのまま使用可。
4. **`aspect-ratio`** も完全サポート、そのまま使用可。
5. **`will-change`** の追加は最小限に。`.reveal` の transform / opacity 遷移は現状で滑らか。
6. **画像最適化**：本番ではヒーロー写真を WebP / AVIF に変換し、`<picture>` 要素で fallback を提供。`loading="lazy"` は Hero 以外に付与、Hero は `fetchpriority="high"`。
7. **アクセシビリティ**：
   - `<a target="_blank">` には `rel="noopener"` 付与済み
   - リンクにはテキスト or `aria-label` 必須（現状のインライン SVG アイコンリンクにはテキストラベル併記）
   - color contrast：全ペア WCAG AA 準拠（black on white、white on black のみで構成）
8. **SEO**：現状の `<title>` と `<meta name="description">` はそのまま使用可。OGP 画像を追加推奨（`og:image` に Hero 写真の 1200×630 バージョン）。
9. **構造化データ**：ローカルビジネスなので `LocalBusiness` schema.org JSON-LD を追加推奨。営業時間・住所・電話・URL・sameAs（Instagram URL）を含める。

### 外部リンク一覧

| リンク | URL |
|---|---|
| Instagram | https://www.instagram.com/cafeblanc_matsue/ |
| 学園店 Google Map | https://goo.gl/maps/UOzLe |
| 田和山店 Google Map | https://goo.gl/maps/QdPE2 |
| 学園店 電話 | tel:0852288064 |
| 田和山店 電話 | tel:0852676200 |

## Design Decisions Log

参考のため、主要な設計判断を記録しておきます：

1. **Instagram ギャラリー非搭載**：既述の通り、API / 埋め込みサービス依存を避けるため意図的にギャラリーを持たない構成。実装者は「後で足したくなる」誘惑に注意。
2. **モノトーン基調**：既存の café Blanc サイトが白黒トーンのため、それを踏襲。当初はコーヒーブラウンのアクセントを持つナチュラル系だったが、既存ブランドとの整合性のためモノトーンに刷新。
3. **明朝体 × セリフ体の組み合わせ**：日本語は Shippori Mincho、英字は Cormorant Garamond。手書き / 筆記体（Parisienne 等）は最終的に不採用（モノトーン基調と合わないため）。
4. **CTA ボタンの角丸**：ナビの Follow ボタンのみピル型（`999px`）、メイン CTA は角ばり（`0`）でモノトーン基調と整合。
5. **プレースホルダーの残置**：本番写真は先方から未提供のため、実写差し替え箇所を明示するためにストライプ + モノスペース説明のプレースホルダーを実装。実装者は差し替え時に `.ph` クラス関連コードを削除可能。
