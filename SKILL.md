---
name: dads-design-system
description: Creates and applies a web design system aligned with Japan Digital Agency Design System (DADS). Use when the user mentions デジタル庁デザインシステム, DADS, ガバメント/公共系UI, アクセシビリティ（JIS X 8341-3 / WCAG）, デザイントークン, スタイルガイド, またはデザインシステム構築を依頼したとき。
---

# DADS Design System（デジタル庁DADS準拠）スキル

このスキルは、デジタル庁デザインシステム（DADS）を「プラットフォーム型デザインシステム」として解釈し、**対象サイト固有のスタイルガイド**（ブランド/トーン&マナー/情報設計）に落とし込んだ上で、**トークン→スタイル→コンポーネント→検証→ドキュメント**の順で実装するための手順を提供します。

## 参照（公式・全件インデックス）

### ガイダンス（スタイルガイドの前提）

- スタイルガイド: `https://design.digital.go.jp/dads/guidance/style-guides/`

### Foundation（基本デザイン）全件

- カラー: `https://design.digital.go.jp/dads/foundations/color/`
  - アクセシビリティ: `https://design.digital.go.jp/dads/foundations/color/accessibility/`
- タイポグラフィ: `https://design.digital.go.jp/dads/foundations/typography/`
  - アクセシビリティ: `https://design.digital.go.jp/dads/foundations/typography/accessibility/`
- アイコン: `https://design.digital.go.jp/dads/foundations/icon/`
- レイアウト: `https://design.digital.go.jp/dads/foundations/layout/`
- リンクテキスト: `https://design.digital.go.jp/dads/foundations/link-text/`
- 余白: `https://design.digital.go.jp/dads/foundations/spacing/`
- 角の形状: `https://design.digital.go.jp/dads/foundations/corner-shapes/`
- エレベーション: `https://design.digital.go.jp/dads/foundations/elevation/`

### コンポーネント全件（概要ページ）

コンポーネントは必ず該当ページ（必要なら`/accessibility/`も）を読んでから実装します。

- アコーディオン: `https://design.digital.go.jp/dads/components/accordion/`
- イメージスライダー: `https://design.digital.go.jp/dads/components/image-slider/`
- インプットテキスト: `https://design.digital.go.jp/dads/components/input-text/`
- 引用ブロック: `https://design.digital.go.jp/dads/components/blockquote/`
- カード: `https://design.digital.go.jp/dads/components/card/`
- 箇条書きリスト: `https://design.digital.go.jp/dads/components/list/`
- カルーセル: `https://design.digital.go.jp/dads/components/carousel/`
- 緊急時バナー: `https://design.digital.go.jp/dads/components/emergency-banner/`
- グローバルメニュー: `https://design.digital.go.jp/dads/components/global-menu/`
- 検索ボックス: `https://design.digital.go.jp/dads/components/search-box/`
- スクロールトップボタン: `https://design.digital.go.jp/dads/components/scroll-top-button/`
- ステップナビゲーション: `https://design.digital.go.jp/dads/components/step-navigation/`
- 説明リスト: `https://design.digital.go.jp/dads/components/description-list/`
- セレクトボックス: `https://design.digital.go.jp/dads/components/select/`
- チェックボックス: `https://design.digital.go.jp/dads/components/checkbox/`
- チップタグ: `https://design.digital.go.jp/dads/components/chip-tag/`
- チップラベル: `https://design.digital.go.jp/dads/components/chip-label/`
- ディスクロージャー: `https://design.digital.go.jp/dads/components/disclosure/`
- ディバイダー: `https://design.digital.go.jp/dads/components/divider/`
- テーブルコントロール: `https://design.digital.go.jp/dads/components/table-control/`
- テーブル／データテーブル: `https://design.digital.go.jp/dads/components/table/`
- テキストエリア: `https://design.digital.go.jp/dads/components/textarea/`
- ドロワー: `https://design.digital.go.jp/dads/components/drawer/`
- ノティフィケーションバナー: `https://design.digital.go.jp/dads/components/notification-banner/`
- パンくずリスト: `https://design.digital.go.jp/dads/components/breadcrumb/`
- ハンバーガーメニューボタン: `https://design.digital.go.jp/dads/components/hamburger-menu-button/`
- 日付ピッカー／カレンダー: `https://design.digital.go.jp/dads/components/date-picker/`
- ファイルアップロード／ドロップエリア: `https://design.digital.go.jp/dads/components/file-upload/`
- プログレスインジケーター: `https://design.digital.go.jp/dads/components/progress-indicator/`
- ページナビゲーション: `https://design.digital.go.jp/dads/components/page-navigation/`
- ヘッダーコンテナ: `https://design.digital.go.jp/dads/components/header-container/`
- ボタン: `https://design.digital.go.jp/dads/components/button/`
- ボトムナビゲーション: `https://design.digital.go.jp/dads/components/bottom-navigation/`
- メガメニュー: `https://design.digital.go.jp/dads/components/mega-menu/`
- メニューリスト: `https://design.digital.go.jp/dads/components/menu-list/`
- メニューリストボックス: `https://design.digital.go.jp/dads/components/menu-list-box/`
- モーダルダイアログ: `https://design.digital.go.jp/dads/components/dialog/`
- モバイルメニュー: `https://design.digital.go.jp/dads/components/mobile-menu/`
- ユーティリティリンク: `https://design.digital.go.jp/dads/components/utility-link/`
- ラジオボタン: `https://design.digital.go.jp/dads/components/radio/`
- ランゲージセレクター: `https://design.digital.go.jp/dads/components/language-selector/`
- リソースリスト: `https://design.digital.go.jp/dads/components/resource-list/`

### 実装リソース（公式）

- リソース: `https://design.digital.go.jp/dads/resources/`
- コードスニペット（React版）Storybook: `https://design.digital.go.jp/dads/react/`
- コードスニペット（HTML版）Storybook: `https://design.digital.go.jp/dads/html/`

## 成果物（推奨の最小構成）

プロジェクト内に次を作成・維持します（名前はプロジェクトに合わせて調整可）。

- `docs/design-system/STYLE_GUIDE.md`
- `docs/design-system/TOKENS.md`
- `docs/design-system/COMPONENTS.md`
- `src/styles/tokens.css`（または同等の場所）
- `src/styles/typography.css`（または同等の場所）
- `src/components/ui/`（コンポーネント実装）

ドキュメントは「意思決定（なぜそうしたか）」を残し、運用で破綻しない形にします。

## 作業ルール（このスキルのデフォルト）

- **スコープ厳守**: 目的外の既存コード変更はしない。
- **1ファイルずつ**: 1ファイル変更したらビルド/型チェック等で破綻を即座に検知する（プロジェクトの`build`/`lint`等に従う）。
- **フォールバック禁止**: 明示指示がない限り、複雑化するフォールバック処理は入れない。
- **サーバー制御しない**: 明示指示がない限り、勝手にプロセスを起動/killしない。

## ワークフロー（DADS準拠の作り方）

### 0) 入力を集める（最小限）

- 対象の種類: コーポレート/行政手続き/業務システム/管理画面 など
- ブランド要素: ロゴ、ブランドカラー、トーン&マナー（ただし**ブランド色がコントラストを満たさない可能性**を前提にする）
- 必須コンポーネント: 画面一覧から必要最小限を決める（YAGNI）
- 技術スタック: CSS変数、Tailwind、CSS-in-JS、React/Vue等

### 1) スタイルガイドを作る（DADSの前提を反映）

DADSはプラットフォーム型であり、各サイトはスタイルガイドとして再定義が必要です（`style-guides`参照）。

`STYLE_GUIDE.md`に以下を確定事項として記載します。

- ブランド/トーン&マナー（言葉の温度感、装飾の強さ、強調ルール）
- カラースキーム（キーカラー/共通カラー/機能カラー/セマンティックカラー）
- タイポグラフィ（フォント、最小文字サイズ、行高、見出し階層）
- 角丸/余白/標高（必要なら。DADS側のFoundationを参照して拡張）

### 2) デザイントークンを定義する（色・文字）

#### 2-1) カラー（DADS準拠の要点）

`color/`の考え方で、最低限次を定義します。

- **キーカラー**: Primary / Secondary / Tertiary / Background
  - Primaryは主要背景に対して**テキスト用途で4.5:1以上**を満たせる色相・明度にする
  - Secondary/Tertiaryは**非テキスト用途で3:1以上**、テキスト用途なら**4.5:1以上**
- **共通カラー**: Neutralグラデ（文字/境界/背景）
- **機能カラー**:
  - リンクは慣習に沿った青（Default）と紫（Visited）を基準にし、**下線**等で「色だけに依存しない」識別を徹底
  - Hover/Active等のステートは一貫した規則で設計
- **セマンティックカラー**: Success（緑）/ Error（赤）/ Warning（警告）

アクセシビリティ要件は`color/accessibility/`を採用します。

- **テキスト/文字画像**: 24px等の例外規定に頼らず、原則 **4.5:1以上**
- **非テキスト（枠線、アイコン、フォーカスインジケーター等）**: **3:1以上**
- **前景色を指定したら背景色も指定**（ブラウザ/ユーザー設定で破綻しないため）
- **色覚多様性**: 色のみで状態/意味を伝えない（形状・ラベル・アイコン・テキストを併用）

#### 2-2) タイポグラフィ（DADS準拠の要点）

`typography/`の考え方で、最低限次を定義します。

- フォント: `Noto Sans JP` と `Noto Sans Mono`（ただしシステムフォントも許容）
- 本文/GUIの基準: **16 CSS px以上**（14pxは例外）
- 行高: 本文は **1.5倍以上**を基本（用途別に調整）
- 日本語のイタリック: 可読性が落ちるため **最小限**（`typography/accessibility/`）
- 文章ブロック幅: **全角40文字程度**を目安（レスポンシブで崩れない設計）
- テキスト装飾: リンクの下線など、慣習とアクセシビリティを尊重（安易に消さない）

### 3) トークンを実装に落とす（CSS変数を基本にする）

推奨: CSSカスタムプロパティ（Design Token）を一次ソースにし、必要ならTailwind等へマッピングします。

最低限の粒度で作ります（KISS/DRY）。

- `--color-fg-default` / `--color-bg-default`
- `--color-border-default`
- `--color-link` / `--color-link-visited`
- `--color-semantic-success|error|warning-*`
- `--font-sans` / `--font-mono`
- `--text-body-size` / `--text-body-line-height` など

「ボタン用Primary」などコンポーネント専用トークンは、**本当に必要になるまで作らない**（YAGNI）。

### 4) コンポーネントを作る（必ずDADSの該当ページを読んでから）

各コンポーネントは、DADSサイトの個別仕様（概要/アクセシビリティ/リソース）に従います。

実装の基本方針:

- **セマンティクス優先**（buttonはbutton、表はtable、フォーム要素はlabel/aria等を適切に）
- **状態設計を先に固定**: Default / Hover / Active / Focus-visible / Disabled / Loading
- **フォーカス可視化**: フォーカスインジケーターも非テキスト要素として**3:1**を満たす
- **タッチターゲット**: ボタン等は目安として**44 CSS px以上**（DADSボタンの要点）
- **色だけで区別しない**: 重要度/差異は形状や装飾（例: テキストボタンの下線）でも示す

例: ボタンはDADSの3種（塗り/アウトライン/テキスト）を基本に、必要最小限のvariantで提供します（`button/`参照）。

例: テーブルはレイアウト目的で使わず、説明リスト等で足りるならそちらに寄せます（`table/`参照）。

例: ドロワーはモード（モーダル）を持ち、背面操作不可・閉じる導線・オーバーレイ等を遵守します（`drawer/`参照）。

### 5) 検証（アクセシビリティを落とさない）

- コントラスト（テキスト4.5:1 / 非テキスト3:1）
- キーボード操作（Tab順、Escで閉じる等、フォーカストラップ）
- フォーカス可視化（`:focus-visible`中心）
- 文字サイズ変更/レスポンシブ（崩れない）

### 6) ドキュメント化（運用できる形にする）

以下を必ず残します。

- **なぜそのトークン/variantが必要か**
- **使ってよい場面/だめな場面（Do/Don't）**
- **アクセシビリティ要件（満たすべき指標）**

## 依頼の受け方（このスキルを使うときの定型）

ユーザーから「DADS準拠で作って」と言われたら、まず次を短く提示し、合意できたら着手します。

- **対象プロダクトのスタイルガイドを先に確定**（DADSはそのままブランドにならない）
- **最小コンポーネントセット**の合意（最初から全部作らない）
- **トークンを一次ソース**にして拡張性を確保

