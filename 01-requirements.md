# 要件定義書: Syncthing-based Knowledge Sync System

**Document ID**: REQ-2025-12-10-001
**Author**: product-strategist
**Date**: 2025-12-10
**Version**: 1.0.0
**Status**: Draft

**関連エージェント**: knowledge-curator, research-scout, infra-engineer

---

## 1. プロジェクト概要

### 1.1 プロジェクト名

**Syncthing-based Knowledge Sync System** - Obsidian マルチデバイス同期システム

### 1.2 背景と目的

Aoi-factoryプロジェクトは、Obsidianベースのナレッジベースを中心としたAI駆動型開発システムです。現在、ナレッジベースの編集はMac環境でのみ行われており、iPhone（移動中）での編集ができない制約があります。

本システムは、**Joi Ito氏のようなシステム**を参考に、以下を実現します：

1. **iPhoneでのストレスフリーな編集**: Git操作不要、Obsidianライクな体験
2. **自動同期**: Syncthing（P2P分散同期）による3デバイス間同期
3. **AIエージェント処理**: VPS上でファイル変更を監視し、knowledge-curatorが自動処理
4. **Git履歴管理**: VPS上で1時間ごとに自動commit（監査証跡）

### 1.3 スコープ

**In-Scope**:
- iPhone、Mac、VPS間のファイル同期（Syncthing）
- iPhoneアプリ「Möbius Sync」の利用
- VPS上のファイル監視（inotify）
- VPS上での自動Git commit（hourly）
- knowledge-curatorとの連携

**Out-of-Scope**:
- Syncthing Relay Server自前構築（公式Relayを利用）
- iOSネイティブアプリ開発（既存アプリ利用）
- リアルタイム通知（Push Notification）

### 1.4 成功基準

| 指標 | 目標値 | 測定方法 |
|-----|-------|---------|
| **同期遅延** | < 5秒（Wi-Fi）、< 30秒（LTE） | Syncthing Web UIログ |
| **iPhoneでの編集ストレス** | 0回/日（Git操作不要） | ユーザーフィードバック |
| **Git commit漏れ** | 0回/週 | VPS cronログ確認 |
| **競合発生率** | < 1回/月 | Syncthingコンフリクトログ |
| **knowledge-curator処理成功率** | > 95% | .claude/knowledge-base/reports/updates/ |

---

## 2. コアユースケース

### UC-1: iPhoneでの移動中編集

**アクター**: プロジェクトオーナー（移動中）

**前提条件**:
- iPhoneに「Möbius Sync」アプリインストール済み
- Syncthing設定完了（Mac, VPS, iPhoneの3デバイス接続済み）
- iPhoneがWi-FiまたはLTE接続中

**メインフロー**:
1. ユーザーがiPhoneの「Möbius Sync」アプリを開く
2. Obsidian Vaultフォルダ（Aoi-factory/）をブラウズ
3. 編集したいMarkdownファイルを選択
4. 内容を編集（例: `.claude/agents/02-strategy/product-strategist.md`に要件追加）
5. 保存
6. **[自動]** Syncthingがバックグラウンドで変更を検出
7. **[自動]** Mac、VPSへ同期開始（< 5秒）
8. **[自動]** VPS上のinotifyが変更を検出
9. **[自動]** knowledge-curatorがトリガーされる（変更内容に応じて）
10. **[自動]** 1時間後、VPS cronが変更をGit commitする

**事後条件**:
- Mac、VPSのファイルが更新されている
- Git履歴に変更が記録されている（1時間以内）

**例外フロー**:
- **E1**: iPhoneがオフライン → Syncthingがキューイング、オンライン復帰時に同期
- **E2**: Macも同じファイルを編集中 → Syncthing競合ファイル生成（`.sync-conflict-YYYYMMDD-HHMMSS`）

---

### UC-2: VPS上での自動処理（knowledge-curator連携）

**アクター**: VPS上のファイル監視システム

**前提条件**:
- VPS上でSyncthing稼働中
- inotify-toolsインストール済み
- knowledge-curatorエージェント定義済み

**メインフロー**:
1. **[自動]** Syncthingが変更を受信（iPhone or Macから）
2. **[自動]** inotifyがファイルイベントを検出
3. **[自動]** ファイルパスを解析（例: `.claude/knowledge-base/regulations/`）
4. **[自動]** 変更内容を検証
   - CRITICAL/HIGH変更: knowledge-curatorをトリガー
   - MEDIUM/LOW変更: 週次レビューキューに追加
5. **[自動]** knowledge-curatorが処理実行
6. **[自動]** 処理結果をログに記録

**事後条件**:
- ナレッジベースの整合性が維持されている
- 処理ログが記録されている

---

## 3. ペルソナ分析

### ペルソナ: Aoi-factoryプロジェクトオーナー

**基本情報**:
- **職業**: 一人会社経営者、AI/SaaS開発者
- **年齢**: 30-40代
- **技術レベル**: 高（Docker, Git, Python, Node.js, AI/LLM精通）

**利用環境**:
- **主要デバイス**: Mac（開発用）、iPhone（移動中）
- **作業場所**: 自宅オフィス（Mac）、移動中（iPhone）、カフェ（Mac or iPhone）
- **ネットワーク**: 自宅Wi-Fi、iPhone LTE/5G、公共Wi-Fi

**ペインポイント（現状の課題）**:
1. **移動中にナレッジベース編集不可**: iPhoneでGit操作は非現実的
2. **アイデア記録のタイムラグ**: 移動中のメモはiPhone Notes → 後でMacでObsidianに転記（二度手間）
3. **Git競合のストレス**: Mac ⇔ VPS間の同期でたまに競合発生
4. **監査証跡の不完全性**: Obsidian Git Pluginの15分毎コミットでは、細かい変更履歴が欠落

**ニーズ**:
1. **iPhoneでのストレスフリー編集**: Obsidianライクな体験、Git操作不要
2. **自動同期**: 編集後5秒以内に全デバイスで反映
3. **AIエージェント自動処理**: VPS上でknowledge-curatorが変更を検知・処理
4. **完全な監査証跡**: 全変更をGit履歴に記録（hourly commit）

**ゴール**:
- **短期**: iPhone編集 → VPS反映を実現（1週間以内）
- **中期**: knowledge-curatorとの完全連携（2週間以内）
- **長期**: 「Joi Ito氏のようなシステム」の完全再現（1ヶ月以内）

---

## 4. ユーザージャーニーマップ

### シナリオ: 移動中のアイデア記録 → VPS自動処理 → Mac確認

#### Phase 1: 移動中（iPhone） - 所要時間: 2-3分

| ステップ | ユーザー行動 | システム反応 | 感情 |
|---------|------------|------------|------|
| 1. アイデア思いつく | 電車内で新機能のアイデアを思いつく | - | 😊 興奮 |
| 2. Möbius Sync起動 | iPhoneでアプリを開く | アプリ起動（1秒） | 😊 期待 |
| 3. ファイル編集 | `.claude/knowledge-base/ideas/new-feature.md`を開く | Markdown編集画面表示 | 😊 満足 |
| 4. 保存 | 保存ボタンをタップ | ファイル書き込み完了 | 😊 達成感 |

#### Phase 2: 自動同期（バックグラウンド） - 所要時間: 5-30秒

| ステップ | ユーザー行動 | システム反応 |
|---------|------------|------------|
| 5. Syncthing検出 | - | iPhoneのSyncthingが変更検出（< 5秒） |
| 6. VPSへ同期 | - | iPhone → VPS同期開始（Wi-Fi: 5秒, LTE: 30秒） |
| 7. Macへ同期 | - | VPS → Mac同期（Macが起動中の場合） |

#### Phase 3: VPS処理（自動） - 所要時間: 10-60秒

| ステップ | システム反応 |
|---------|------------|
| 8. inotify検出 | VPS inotifyが変更検出 |
| 9. knowledge-curator起動 | エージェント実行開始 |
| 10. ドキュメント整合性チェック | 関連ドキュメントとの整合性確認 |
| 11. 関連エージェントに通知 | product-strategist, risk-assessorに通知 |

---

## 5. 成功指標（KPI）

### 5.1 定量的指標

| カテゴリ | KPI | 目標値 | 測定方法 | 測定頻度 |
|---------|-----|--------|---------|---------|
| **同期パフォーマンス** | 同期遅延（Wi-Fi） | < 5秒 | Syncthing Web UI | 日次 |
| | 同期遅延（LTE） | < 30秒 | Syncthing Web UI | 日次 |
| | 同期成功率 | > 99% | Syncthingログ解析 | 週次 |
| **ユーザー体験** | iPhoneでの編集回数 | > 10回/週 | ユーザーフィードバック | 週次 |
| | Git操作回数（手動） | 0回/週 | ユーザーフィードバック | 週次 |
| | 競合発生率 | < 1回/月 | Syncthing conflict ログ | 月次 |
| **AI処理** | knowledge-curator処理成功率 | > 95% | `.agents/logs/knowledge-curator-*.log` | 週次 |

---

## 6. 制約条件

### 6.1 技術的制約

| 制約 | 詳細 | 対策 |
|-----|------|------|
| **iOSバックグラウンド制限** | iOSアプリはバックグラウンド動作に制約（15分まで） | Möbius Syncは「Background App Refresh」で対応済み |
| **iPhone LTE速度** | LTE環境では同期に30秒程度かかる場合あり | Wi-Fi推奨、LTE時は遅延を許容 |
| **VPS リソース** | Contabo VPS（CPU: 4コア、RAM: 8GB）のリソース制約 | knowledge-curator処理をキューイング |

---

## 7. ビジネス価値

### 7.1 直接的価値

| 価値 | Before（現状） | After（導入後） | 改善率 |
|-----|---------------|----------------|-------|
| **移動中の生産性** | 0（編集不可） | 10回/週の編集可能 | +∞% |
| **アイデア記録漏れ** | 50%（後で忘れる） | 10%（即座に記録） | -80% |
| **Git操作時間** | 5分/日（手動commit） | 0分/日（自動化） | -100% |
| **監査証跡完全性** | 80%（15分毎） | 100%（hourly） | +20% |

### 7.2 ROI分析（投資対効果）

#### 初期投資（Time to Value: 1週間）

| 項目 | 工数 | コスト（人件費換算） |
|-----|------|-------------------|
| Syncthing設定（3デバイス） | 4時間 | ¥10,000 |
| Möbius Syncセットアップ | 1時間 | ¥2,500 |
| VPS inotify設定 | 2時間 | ¥5,000 |
| knowledge-curator連携 | 4時間 | ¥10,000 |
| auto-commit.sh作成 | 2時間 | ¥5,000 |
| テスト・ドキュメント | 3時間 | ¥7,500 |
| **合計** | **16時間** | **¥40,000** |

#### 継続的価値（月間）

| 項目 | Before | After | 削減時間 | コスト削減 |
|-----|--------|-------|---------|-----------|
| 手動Git commit | 20分/週 × 4週 = 80分 | 0分 | 80分/月 | ¥3,300 |
| iPhone → Mac転記 | 30分/週 × 4週 = 120分 | 0分 | 120分/月 | ¥5,000 |
| Git競合解決 | 20分/月 | 5分/月 | 15分/月 | ¥600 |
| **合計削減時間** | - | - | **215分/月** | **¥8,900/月** |

#### ROI計算

```
ROI = (年間削減コスト - 初期投資) / 初期投資 × 100

年間削減コスト = ¥8,900/月 × 12ヶ月 = ¥106,800
初期投資 = ¥40,000

ROI = (¥106,800 - ¥40,000) / ¥40,000 × 100 = 167%
```

**投資回収期間**: 4.5ヶ月

**結論**: 半年以内に初期投資を回収し、以降は純粋な生産性向上効果を享受

---

## 8. 優先順位マトリクス（MoSCoW分析）

### Must-have（必須機能）

| 機能 | 理由 | 実装難易度 | 実装順序 |
|-----|------|-----------|---------|
| **Syncthing 3デバイス接続** | 同期の基盤 | 低 | 1 |
| **iPhoneでのファイル編集** | コアユースケース | 低（Möbius Sync利用） | 2 |
| **VPS inotify監視** | 自動処理のトリガー | 中 | 3 |
| **VPS hourly auto-commit** | Git履歴管理 | 低 | 4 |

### Should-have（重要機能）

| 機能 | 理由 | 実装難易度 | 実装順序 |
|-----|------|-----------|---------|
| **knowledge-curator連携** | AI自動処理 | 中 | 6 |
| **競合通知機能** | ユーザー体験向上 | 中 | 7 |

### Could-have（あれば嬉しい機能）

| 機能 | 実装順序 |
|-----|---------|
| **自動squash commit** | 10 |
| **Slack通知連携** | 11 |

---

## 9. リスク評価

| リスク | 発生確率 | 影響度 | リスクスコア | 緩和策 |
|-------|---------|-------|------------|-------|
| **Möbius Sync App Store削除** | 低（10%） | 高（8/10） | 20 | 代替アプリ（Resiliosync）調査済み |
| **iPhone LTE速度不足** | 中（30%） | 低（3/10） | 18 | Wi-Fi推奨、遅延許容設計 |
| **Git履歴肥大化** | 高（70%） | 低（4/10） | 56 | 月次squash commitで整理 |
| **VPS ストレージ枯渇** | 低（10%） | 高（7/10） | 14 | Cloudflare R2バックアップ |

**総合リスクスコア**: 108 / 400 = **27% (LOW-MEDIUM)**

---

## 10. 実装ロードマップ

### Phase 1: 基盤構築（Week 1）

| タスク | 担当 | 所要時間 | 完了条件 |
|-------|------|---------|---------|
| 1. Syncthing設定（Mac, iPhone, VPS） | infra-engineer | 4時間 | 3デバイス接続確認 |
| 2. Möbius Syncセットアップ | User（手動） | 1時間 | ファイル編集可能 |
| 3. VPS inotify-tools インストール | infra-engineer | 30分 | `inotifywait`コマンド確認 |
| 4. auto-commit.sh作成 | infra-engineer | 2時間 | hourly commit動作確認 |

**マイルストーン**: iPhone → VPS基本同期完了

### Phase 2: AI連携（Week 2）

| タスク | 担当 | 所要時間 |
|-------|------|---------|
| 6. VPS inotify → knowledge-curator連携 | api-integrator | 3時間 |
| 7. knowledge-curator処理ログ実装 | doc-maintainer | 2時間 |

**マイルストーン**: AI自動処理完全稼働

### Phase 3: 運用最適化（Week 3-4）

| タスク | 担当 | 所要時間 |
|-------|------|---------|
| 10. 競合通知機能実装 | api-integrator | 3時間 |
| 11. Syncthing Web UI設定 | infra-engineer | 1時間 |
| 12. ログ集約・監視 | data-analyst | 4時間 |

**マイルストーン**: 本番運用開始

---

## 11. 承認と次のステップ

### 承認者

- **governance-controller** (自動承認待ち)
- **risk-assessor** (リスクスコア: 27% - 承認推奨)
- **User（プロジェクトオーナー）** (最終承認)

### 次のステップ

1. **本文書のレビュー**: risk-assessor, security-architect
2. **技術設計**: tech-architect（システムアーキテクチャ詳細化）
3. **セキュリティ設計**: security-architect（STRIDE脅威モデル）
4. **実装開始**: infra-engineer（Phase 1から順次）

---

**Document Status**: Draft → Review
**Next Review Date**: 2025-12-11
**Approved by**: Pending

---

**Generated by**: product-strategist (Claude Sonnet 4.5)
**Review Required**: risk-assessor, security-architect, tech-architect
**Approval Required**: governance-controller, User
