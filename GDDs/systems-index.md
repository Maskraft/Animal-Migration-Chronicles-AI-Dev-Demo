# システム索引: Animal Migration Chronicles

> **ステータス**: ドラフト
> **作成日**: 2026-03-27
> **最終更新**: 2026-06-02
> **元コンセプト**: GDDs/game-concept.md

---

## 概要

> [!NOTE]
> 本リポジトリはAI開発プロセス紹介用のデモ版リポジトリです。そのため、一部の設計ドキュメント（GDD）やソースコードは本パッケージに含まれておらず、一覧表内の設計ドキュメントへのリンクが切れている箇所があります（現在閲覧可能な設計書は `map-data-model.md` および本 `systems-index.md` のみとなっています）。

**Animal Migration Chronicles** は、戦略探索 / Rogue-lite 型のゲームです。コアループは「手続き的に生成された大きなマップ上で、限られたスタミナを使って都市を訪れ、特定の動物キャラクターに合う住処を探す」ことを中心に構成されています。システム設計では、手続き的マップ生成とレンダリング、都市属性と情報開示、キャラクターの好みとのマッチングと適合度計算、スタミナ資源管理、1プレイの進行制御と結果処理、モバイル向けタッチ操作とレスポンシブ UI を扱う必要があります。4つの設計支柱である「標準解はない」「旅そのものに価値がある」「不完全な情報が楽しさになる」「気軽だが意味がある」は、すべてのシステム設計の方向性を制約します。

---

## システム一覧

| # | システム名 | カテゴリ | 優先度 | 設計ドキュメント | 依存先 |
|---|-------------|----------|----------|------------|------------|
| 1 | マップデータモデル | Core | MVP | [map-data-model.md](map-data-model.md) | — |
| 2 | キャラクターデータモデル | Core | MVP | [character-data-model.md](character-data-model.md) | — |
| 3 | 都市データモデル | Core | MVP | [city-data-model.md](city-data-model.md) | — |
| 4 | レスポンシブレイアウトシステム | UI | MVP | [ui-layout.md](ui-layout.md) | — |
| 5 | シーン管理システム | Core | MVP | [play-scenes.md](play-scenes.md) | — |
| 6 | 入力システム | Core | MVP | [play-input.md](play-input.md) | — |
| 7 | 保存システム | Persistence | Vertical Slice | [play-storage.md](play-storage.md) | — |
| 8 | オーディオシステム | Audio | Full Vision | — | — |
| 9 | 手続き的大陸マップ生成 | Gameplay | MVP | [map-generation.md](map-generation.md) | マップデータモデル, 都市データモデル |
| 10 | スタミナ機構 | Gameplay | MVP | [play-stamina.md](play-stamina.md) | キャラクターデータモデル |
| 11 | キャラクター嗜好マッチングシステム | Gameplay | MVP | [character-city-matching.md](character-city-matching.md) | キャラクターデータモデル, 都市データモデル |
| 12 | 大陸マップ情報システム | Gameplay | MVP | [map-exploration.md](map-exploration.md) | 都市データモデル, 手続き的大陸マップ生成 |
| 13 | 都市内探索システム | Gameplay | MVP | [city-exploration.md](city-exploration.md) | 都市データモデル, スタミナ機構, キャラクター嗜好マッチングシステム |
| 14 | マップレンダリングシステム | Core | MVP | [map-rendering.md](map-rendering.md) | 手続き的大陸マップ生成, シーン管理システム |
| 15 | カメラ制御システム | Core | MVP | [play-camera.md](play-camera.md) | マップレンダリングシステム, 入力システム |
| 16 | 移動 / 経路探索システム | Gameplay | MVP | [map-movement.md](map-movement.md) | 手続き的大陸マップ生成, スタミナ機構, 入力システム |
| 17 | 結果処理システム | Gameplay | MVP | [play-ending.md](play-ending.md) | キャラクター嗜好マッチングシステム, スタミナ機構 |
| 18 | 新規プレイ初期化システム | Gameplay | MVP | [play-init.md](play-init.md) | 手続き的大陸マップ生成, スタミナ機構, シーン管理システム |
| 19 | ゲーム進行管理 | Gameplay | MVP | [play-flow.md](play-flow.md) | 新規プレイ初期化システム, 移動 / 経路探索システム, 結果処理システム, シーン管理システム |
| 20 | ゲーム HUD | UI | MVP | [ui-hud.md](ui-hud.md) | スタミナ機構, カメラ制御システム, レスポンシブレイアウトシステム |
| 21 | 都市情報 UI | UI | MVP | [ui-city-info.md](ui-city-info.md) | 都市データモデル, 大陸マップ情報システム, レスポンシブレイアウトシステム |
| 22 | 結果 UI | UI | MVP | [ui-ending.md](ui-ending.md) | 結果処理システム, レスポンシブレイアウトシステム |
| 23 | キャラクター解放システム | Progression | MVP | [character-unlock.md](character-unlock.md) | キャラクターデータモデル, 都市データモデル, 保存システム, 結果処理システム |
| 24 | 移住記録カードシステム | Meta | MVP（コアインターフェース）+ VS（完全機能） | [play-journal.md](play-journal.md) | 結果処理システム, 保存システム, メタ進行の永続化 |
| 25 | メタ進行の永続化 | Persistence | Alpha | [play-meta.md](play-meta.md) | 保存システム, キャラクター解放システム, 移住記録カードシステム |
| 26 | キャラクター選択 UI | UI | MVP | [ui-character-select.md](ui-character-select.md) | キャラクターデータモデル, キャラクター解放システム, レスポンシブレイアウトシステム |
| 27 | チュートリアル / ガイドシステム | Gameplay | Vertical Slice | — | 手続き的大陸マップ生成, ゲーム進行管理 |
| 28 | 都市特殊イベントシステム | Gameplay | Vertical Slice | — | 都市データモデル, 都市内探索システム |
| 29 | 移住記録カード共有 | Meta | Vertical Slice | — | 移住記録カードシステム |
| 30 | ナラティブテキストシステム | Gameplay | Alpha | — | キャラクターデータモデル, 都市データモデル, キャラクター嗜好マッチングシステム |

---

## カテゴリ

| カテゴリ | 説明 | このゲームに含まれるシステム |
|----------|-------------|----------------------|
| **Core** | ほかのすべてのシステムが動作するための基盤フレームワーク | シーン管理、入力、マップデータモデル、キャラクターデータモデル、都市データモデル、マップレンダリング、カメラ制御 |
| **Gameplay** | コアループを駆動するプレイシステム | 手続き的大陸マップ生成、スタミナ機構、キャラクター嗜好マッチング、大陸マップ情報システム、移動 / 経路探索、結果処理、新規プレイ初期化、ゲーム進行管理、都市内探索システム、チュートリアル / ガイドシステム、都市特殊イベントシステム、ナラティブテキストシステム |
| **Progression** | プレイをまたぐ成長と解放 | キャラクター解放システム |
| **Persistence** | データの永続化 | 保存システム、メタ進行の永続化 |
| **UI** | プレイヤーインターフェース | レスポンシブレイアウト、ゲーム HUD、都市情報 UI、結果 UI、キャラクター選択 UI |
| **Audio** | サウンドと音楽 | オーディオシステム |
| **Meta** | コアループ外の追加システム | 移住記録カードシステム、移住記録カード共有 |

---

## 優先度階層

| 階層 | 定義 | 目標マイルストーン | システム数 | 設計優先度 |
|------|------------|------------------|---------------|----------------|
| **MVP** | コアループが遊べる最小構成。「これは面白いか？」を検証できる状態 | 2週間: 最初のプレイアブルプロトタイプ | 23（#24 のコアインターフェースは MVP） | Design FIRST |
| **Vertical Slice** | 完整な体験断面。解放機構、ソーシャル共有、特殊イベント、チュートリアルを含む | 1か月 | 4（#22 チュートリアル + #24 完全機能がこの階層にまたがる） | Design SECOND |
| **Alpha** | 全機能。完全なメタ進行管理とナラティブテキスト | 2か月 | 2 | Design THIRD |
| **Full Vision** | 磨き込み。雰囲気を支えるオーディオ | 3か月以上 | 1 | Design as needed |

---

## 依存関係マップ

> **矢印の規約**: `A → B` は A が B に依存することを表します。設計時には、依存する双方の設計ドキュメントを同期して更新する必要があります。

```
┌─────────────────────────────────────────────────────────┐
│                    FOUNDATION LAYER                       │
│                                                          │
│   [シーン管理システム] [入力システム]   [保存システム]    │
│   [マップデータモデル] [キャラクターデータモデル] [都市データモデル] │
│   [レスポンシブレイアウトシステム]                       │
└────────────────────────────┬────────────────────────────┘
                             │
┌────────────────────────────▼────────────────────────────┐
│                   CORE GAMEPLAY LAYER                    │
│                                                          │
│   [手続き的大陸マップ生成] [スタミナ機構] [キャラクター嗜好マッチングシステム] │
│   [大陸マップ情報システム] [都市内探索システム]           │
└────────────────────────────┬────────────────────────────┘
                             │
┌────────────────────────────▼────────────────────────────┐
│                     FEATURE LAYER                        │
│                                                          │
│   [マップレンダリングシステム] [カメラ制御システム] [移動 / 経路探索システム] │
│   [結果処理システム] [新規プレイ初期化システム] [ゲーム進行管理] │
│   [キャラクター解放システム] [チュートリアル / ガイドシステム] [都市特殊イベントシステム] │
└────────────────────────────┬────────────────────────────┘
                             │
┌────────────────────────────▼────────────────────────────┐
│                      UI LAYER                            │
│                                                          │
│   [ゲーム HUD]       [都市情報 UI]    [結果 UI]           │
│   [キャラクター選択 UI]                                  │
└─────────────────────────────────────────────────────────┘

          POST-FEATURE（Feature + Persistence に依存）
                    ↕（双方向同期が必要）
          [移住記録カードシステム] [メタ進行の永続化]
          [移住記録カード共有]     [ナラティブテキストシステム]
```

### 階層とカテゴリの対応

| Layer | 対応カテゴリ | 説明 |
|-------|---------|------|
| Foundation | Core | 基盤フレームワークシステム。外部依存なし |
| Core Gameplay | Gameplay（コア部分） | コアループを駆動するプレイシステム |
| Feature | Gameplay（機能部分）/ Progression | プレイ機能とプレイをまたぐ成長 |
| UI | UI | プレイヤーインターフェース |
| Post-Feature | Meta / Persistence | コアループ外の追加システム |

---

## 推奨設計順序

| 順序 | システム | 優先度 | Layer | ステータス | 担当エージェント | 見積もり工数 |
|-------|--------|----------|-------|--------|----------|-------------|
| 1 | マップデータモデル | MVP | Foundation | Approved | game-designer | S |
| 2 | キャラクターデータモデル | MVP | Foundation | Approved | game-designer | L |
| 3 | 都市データモデル | MVP | Foundation | Approved | game-designer | S |
| 4 | 手続き的大陸マップ生成 | MVP | Core | Approved | game-designer, engine-programmer | L |
| 5 | スタミナ機構 | MVP | Core | Approved | systems-designer | S |
| 6 | キャラクター嗜好マッチングシステム | MVP | Core | Approved | systems-designer | M |
| 7 | 大陸マップ情報システム | MVP | Core | Approved | game-designer | M |
| 8 | 都市内探索システム | MVP | Core | Approved | game-designer | M |
| 9 | 入力システム | MVP | Foundation | Approved | engine-programmer | S |
| 10 | シーン管理システム | MVP | Foundation | Approved | engine-programmer | S |
| 11 | レスポンシブレイアウトシステム | MVP | Foundation | Approved | ui-programmer | M |
| 12 | マップレンダリングシステム | MVP | Feature | Approved | engine-programmer, technical-artist | M |
| 13 | カメラ制御システム | MVP | Feature | Approved | engine-programmer | S |
| 14 | 移動 / 経路探索システム | MVP | Feature | Approved | gameplay-programmer | M |
| 15 | 結果処理システム | MVP | Feature | Approved | game-designer, gameplay-programmer | M |
| 16 | 新規プレイ初期化システム | MVP | Feature | Approved | gameplay-programmer | S |
| 17 | ゲーム進行管理 | MVP | Feature | Approved | gameplay-programmer | M |
| 18 | ゲーム HUD | MVP | UI | Approved | ui-programmer, ux-designer | M |
| 19 | 都市情報 UI | MVP | UI | Approved | ui-programmer, ux-designer | M |
| 20 | 結果 UI | MVP | UI | Approved | ui-programmer, ux-designer | M |
| 21 | キャラクター解放システム | MVP | Feature | Approved | game-designer, gameplay-programmer | M |
| 22 | チュートリアル / ガイドシステム | Vertical Slice | Feature | Not Started | game-designer, ux-designer | M |
| 23 | キャラクター選択 UI | MVP | UI | Approved | ui-programmer, ux-designer | S |
| 24 | 保存システム | Vertical Slice | Foundation | Approved | engine-programmer | S |
| 25 | 移住記録カードシステム | MVP+VS | Post-Feature | Approved | game-designer, ui-programmer | M |
| 26 | 都市特殊イベントシステム | Vertical Slice | Feature | Not Started | game-designer, systems-designer | M |
| 27 | 移住記録カード共有 | Vertical Slice | Post-Feature | Not Started | ui-programmer | S |
| 28 | メタ進行の永続化 | Alpha | Post-Feature | Designed | engine-programmer | M |
| 29 | ナラティブテキストシステム | Alpha | Feature | Not Started | narrative-director, writer | L |
| 30 | オーディオシステム | Full Vision | Foundation | Not Started | audio-director, sound-designer | L |

---

## 循環依存

- 循環依存は見つかっていません。すべての依存関係は Foundation → Core Gameplay → Feature → UI → Post-Feature の一方向に流れます。

---

## 高リスクシステム

| システム | リスク種別 | リスク内容 | 対策 |
|--------|-----------|-----------------|------------|
| 手続き的大陸マップ生成 | Technical | ランダム生成によって「退屈で平坦な大陸」が生まれる可能性があります。各マップに面白い地理的構造を持たせる制約ロジックが必要であり、技術的に最も不確実なシステムです。 | 早期プロトタイプ検証（`/prototype 手続き的大陸マップ生成`）、生成制約ルールの定義、フォールバック案（手作業テンプレート + ランダム変種）の準備 |
| 都市データモデル | Design | ランダム属性の分布が不適切だと、一部の都市が明らかに劣って見え、「標準解はない」という支柱を壊します。属性次元数も、深さと認知負荷のバランスを取る必要があります。 | 各都市が少なくとも一部の次元で特徴を持つよう属性生成制約を定義する。MVP ではまず 5 次元を使い、プロトタイプテスト後に調整する |
| キャラクター嗜好マッチングシステム | Design | 適合度の式が透明すぎると、プレイヤーが最適解を計算できてしまい、探索の楽しさを損ないます。逆に不透明すぎると、選択に意味がないように感じられます。 | 複数のマッチング式候補を設計し、プロトタイプテストで「感じ取れるが正確には計算できない」バランス点を探す |
| モバイル端末の性能 | Technical | 低価格帯の Android 端末では、WebGL 性能が大陸マップを滑らかに描画するには不足する可能性があります。 | 性能低下時の方針（Canvas fallback、マップの分割読み込み）を定義し、早期に対象端末でテストする |

---

## 進捗トラッカー

| 指標 | 数 |
|--------|-------|
| 特定済みシステム総数 | 30 |
| 設計ドキュメント着手済み | 25 / 30 |
| 設計ドキュメントレビュー済み | 25 / 30 |
| 設計ドキュメント承認済み | 24 / 30 |
| MVP システム設計済み | 23 / 23 |
| Vertical Slice システム設計済み | 1 / 4 |
| 全システム設計済み | 25 / 30 |

---

## 次のステップ

- `/design-system システム名` で各システムを設計する
- 完了した GDD に対して `/design-review` を実行し、品質を検証する
- 最もリスクの高いシステムをできるだけ早くプロトタイプ検証する（`/prototype 手続き的大陸マップ生成`）
- MVP システムの設計がすべて完了したら `/gate-check pre-production` を実行する
- 最初の実装スプリントを計画する（`/sprint-plan new`）
