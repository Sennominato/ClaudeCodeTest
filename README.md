# 株式会社せんのみなと — インサイドセールス部門

人事採用コンサルティング事業部 インサイドセールス（IS）部門の運用フレームワーク・ドキュメントリポジトリ

---

## 部門概要

採用コンサルティングサービスの新規顧客獲得を目的としたインサイドセールス部門です。

**ターゲットセグメント:**

| セグメント | 対象 | 主な担当ロール |
|-----------|------|--------------|
| 首都圏エンタープライズ | 大量採用企業（年間50名以上） | BDR → フィールドセールス連携 |
| 地方中堅企業 | 年間採用5名以上の中堅企業 | SDR + Online Sales（完結型） |

---

## ドキュメント構成

```
docs/
├── 00-overview/       … 部門チャーター・組織図・ターゲット定義・用語集
├── 01-roles/          … BDR / SDR / Online Sales のロール定義・プレイブック
├── 02-processes/      … リードライフサイクル・資格審査・引継ぎプロセス
├── 03-kpi/            … KPI体系・各ロール指標・セグメント別KPI
├── 04-enablement/     … オンボーディング・研修・コーチング
├── 05-tools/          … テクノロジースタック・CRM設定ガイド
├── 06-operations/     … ミーティング体制・データ規約・ナーチャリング
└── 07-management/     … マネジメントガイド・採用計画・予算・QBR

templates/             … 週次レポート・議事録・引継ぎフォーム等のテンプレート
```

---

## クイックリンク

### はじめに読むべきドキュメント
1. [部門チャーター](docs/00-overview/department-charter.md) — ミッション・ビジョン・スコープ
2. [組織図](docs/00-overview/org-structure.md) — チーム構成・レポートライン
3. [ターゲットセグメント](docs/00-overview/target-segments.md) — ICP定義
4. [用語集](docs/00-overview/glossary.md) — 共通用語の定義

### ロール別ガイド
- **BDR**: [ロール定義](docs/01-roles/bdr/role-definition.md) | [プレイブック](docs/01-roles/bdr/playbook.md) | [トークスクリプト](docs/01-roles/bdr/talk-scripts.md)
- **SDR**: [ロール定義](docs/01-roles/sdr/role-definition.md) | [プレイブック](docs/01-roles/sdr/playbook.md) | [トークスクリプト](docs/01-roles/sdr/talk-scripts.md)
- **Online Sales**: [ロール定義](docs/01-roles/online-sales/role-definition.md) | [プレイブック](docs/01-roles/online-sales/playbook.md)

### プロセス
- [リードライフサイクル](docs/02-processes/lead-lifecycle.md)
- [リード資格審査](docs/02-processes/lead-qualification.md)
- [IS→営業 引継ぎプロセス](docs/02-processes/handoff-process.md)

### KPI
- [KPI体系（フレームワーク）](docs/03-kpi/kpi-framework.md)
- [BDR KPI](docs/03-kpi/bdr-kpis.md) | [SDR KPI](docs/03-kpi/sdr-kpis.md) | [Online Sales KPI](docs/03-kpi/online-sales-kpis.md)

### テンプレート
- [引継ぎフォーム](templates/handoff-form.md)
- [架電ログ](templates/call-log.md)

---

## 組織体制

| レイヤー | ロール | 主な責務 |
|---------|--------|---------|
| 実行（フロントライン） | BDR / SDR / Online Sales | 商談創出・リード対応・クロージング |
| 戦略・支援（イネーブルメント） | Sales Enablement / リサーチ / ナーチャリング | 教育・標準化・リスト作成・リード育成 |
| 管理・技術（オペレーション） | Sales Ops / ISマネージャー | ツール管理・KPI分析・チームマネジメント |
