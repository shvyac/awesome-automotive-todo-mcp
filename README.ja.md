# Awesome Automotive ToDo MCP

[English](README.md) | **日本語**

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> 自動車開発の要件ツリーから ToDo を展開し、担当・マイルストーンを動的に変更し、PDCA で Rule・ノウハウを蓄積する仕組みを、MCP(Model Context Protocol)で運用するための GitHub リソース集です。

Maintained under the **shvtech** brand. バッジは GitHub の統計(⭐ スター数・最新リリース日 YYYY/MM/DD・最終コミット)を示し、[shvyac/b](https://github.com/shvyac/b) が毎日更新します。分類は検索結果とメンテナの判断に基づきます。

## Contents

- [コンセプト](#コンセプト)
- [1. 要件ツリー・トレーサビリティ](#1-要件ツリートレーサビリティ)
- [2. ToDo・プロジェクト管理](#2-todoプロジェクト管理)
- [3. 工程表・マイルストーン](#3-工程表マイルストーン)
- [4. 担当の動的割当・負荷分析](#4-担当の動的割当負荷分析)
- [5. PDCA・Rule 改訂・ノウハウ蓄積](#5-pdcarule-改訂ノウハウ蓄積)
- [6. MCP サーバ](#6-mcp-サーバ)
- [7. Obsidian 連携](#7-obsidian-連携)
- [8. ToDo・タスク管理(汎用)](#8-todoタスク管理汎用)
- [Awesome リスト(関連)](#awesome-リスト関連)
- [Gaps(未解決の領域)](#gaps未解決の領域)
- [Contributing](#contributing)
- [License](#license)
- [shvyac の awesome リスト](#shvyac-の-awesome-リスト)

## コンセプト

```
INPUT情報 ──▶ ToDo ──▶ OUTPUT成果物
(要求・デザイン・図面)  ▲ ▲   (議事録・レポート・データ・図面・仕様書)
        Rule/Guide/KnowHow   Tools/Resources
              │
   PDCA(担当者 → レビュアー/チーフ → マネージャー/リーダー)→ Rule改訂・Tool改良
```

| 要素 | 内容 |
|---|---|
| 要件ツリー | 市場要求から要件を多階層に分解し、系統図で管理 |
| ToDo | Input / Rule・ノウハウ / Tools / Output の4要素で定義 |
| 動的運用 | 担当割当とマイルストーンを状況に応じて変更 |
| PDCA | 結果から Rule 改訂・Tool 改良を行い、全車種で蓄積 |
| 知識の届け方 | 「探す知識」(システム=Passive、ユーザー=Active)から「届く知識」(システム=Active、ユーザー=Passive)へ。全部を並べず、いまの ToDo に必要なものだけを厳選して届ける。判断は人が行う |
| MCP | AI(Claude など)が上記を読み書き・再計画する |

## 1. 要件ツリー・トレーサビリティ

- [doorstop](https://github.com/doorstop-dev/doorstop) ![](https://shvyac.github.io/b/doorstop-dev/doorstop.svg) - Git で要件を管理し、トレーサビリティを確保する。
- [TestLink](https://github.com/TestLinkOpenSourceTRMS/testlink-code) ![](https://shvyac.github.io/b/TestLinkOpenSourceTRMS/testlink-code.svg) - テストと要件の管理システム。

車両全体・社内システム全体といった大規模な要件ツリーの管理、開発後の更新(as-built 同期、ベースライン)、AI/MCP での運用については、姉妹リスト [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) ![](https://shvyac.github.io/b/shvyac/awesome-requirements-system-ai.svg) も参照してください。

## 2. ToDo・プロジェクト管理

- [OpenProject](https://github.com/opf/openproject) ![](https://shvyac.github.io/b/opf/openproject.svg) - 主要なオープンソース PM ソフト。親子タスクとガントに対応。17.2 から MCP サーバを標準搭載(Enterprise アドオン、Professional プラン以上)。2026年12月に 18.0 を公開。
- [Kaneo](https://github.com/usekaneo/kaneo) ![](https://shvyac.github.io/b/usekaneo/kaneo.svg) - ボードとガント、GitHub 連携、時間記録、MCP 対応。
- [Plane](https://github.com/makeplane/plane) ![](https://shvyac.github.io/b/makeplane/plane.svg) - Jira / Linear のオープンソース代替。ワークアイテム、サイクル(スプリント)、モジュール、ページ、タイムライン(ガント)表示。自前運用可。
- [It's a Plan](https://github.com/croffasia/itsaplan) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/croffasia/itsaplan.svg) - オープンソース(AGPL-3.0)・自前運用可の Linear / Plane 代替。課題、サイクル、ガント、イニシアチブ、Docs を備え、人と AI エージェントが並んで作業でき、MCP サーバ(OAuth サインイン)にも対応。一部機能は有料の Team / Pro プラン。
- [Planka](https://github.com/plankanban/planka) ![](https://shvyac.github.io/b/plankanban/planka.svg) - 自前運用できるカンバン。
- [Kanboard](https://github.com/kanboard/kanboard) ![](https://shvyac.github.io/b/kanboard/kanboard.svg) - 軽量カンバン。
- [Leantime](https://github.com/Leantime/leantime) ![](https://shvyac.github.io/b/Leantime/leantime.svg) - 目標ドリブンなプロジェクト管理。MCP サーバ プラグイン(v3.18)で AI アシスタントから ToDo・Wiki・目標・スタンドアップを扱える。Jira / CSV からのインポートに対応。
- [Taiga](https://github.com/taigaio/taiga-back) ![](https://shvyac.github.io/b/taigaio/taiga-back.svg) - アジャイル向け(Scrum / Kanban)。

## 3. 工程表・マイルストーン

- [OpenProject](https://github.com/opf/openproject) ![](https://shvyac.github.io/b/opf/openproject.svg) - ガントと依存関係を扱える。
- [Kaneo](https://github.com/usekaneo/kaneo) ![](https://shvyac.github.io/b/usekaneo/kaneo.svg) - 軽量なガント表示。

## 4. 担当の動的割当・負荷分析

- [Paca](https://github.com/Paca-AI/paca) ![](https://shvyac.github.io/b/Paca-AI/paca.svg) - 人と AI エージェントが同じボード・スプリントで協働する。ガント表示、アナリスト役エージェントによるタスク下書き(Refinement)。MCP 対応。
- [scrumboy](https://github.com/markrai/scrumboy) ![](https://shvyac.github.io/b/markrai/scrumboy.svg) - プロジェクト横断の負荷・フロー分析。MCP/エージェント自動化に対応。

## 5. PDCA・Rule 改訂・ノウハウ蓄積

- [atlas-mcp-server](https://github.com/cyanheads/atlas-mcp-server) ![](https://shvyac.github.io/b/cyanheads/atlas-mcp-server.svg) - Projects / Tasks / Knowledge の3層構造(Neo4j)。ToDo とノウハウの蓄積に近い設計。2025年7月以降更新なし。
- [storybloq](https://github.com/Storybloq/storybloq) ![](https://shvyac.github.io/b/Storybloq/storybloq.svg) - 計画・引き継ぎ・レビュー証跡を repo 内に保持し、セッションをまたいで再開できる。決定事項(ruling)・機能一覧・用語集も記録できる。
- [Task Orchestrator](https://github.com/jpicklyk/task-orchestrator) ![](https://shvyac.github.io/b/jpicklyk/task-orchestrator.svg) - 永続的なワークアイテム、依存グラフ、品質ゲート、実行者の記録を備えた MCP サーバ。エージェントが出すべき成果物をスキーマで定義し、満たさない呼び出しはブロックする。5.0(2026年12月)で、決定事項・席(seat)・実行ステップを設定で明示的に宣言する方式になった。

## 6. MCP サーバ

- [Plane MCP Server](https://github.com/makeplane/plane-mcp-server) ![](https://shvyac.github.io/b/makeplane/plane-mcp-server.svg) - Plane 公式の MCP サーバ(ワークアイテム、サイクル、モジュール、プロジェクト。v0.3.7 でダッシュボード、保存ビュー、メンバー管理を追加)。
- [openproject-mcp-server (AndyEverything)](https://github.com/AndyEverything/openproject-mcp-server) ![](https://shvyac.github.io/b/AndyEverything/openproject-mcp-server.svg) - OpenProject API v3 と連携。
- [openproject-mcp (kar-thik)](https://github.com/kar-thik/openproject-mcp) ![](https://shvyac.github.io/b/kar-thik/openproject-mcp.svg) - 89 ツール(work package、時間記録、レポートなど)。HTTP 運用でユーザーごとの API キーに対応(v0.5.1)。
- [openproject-ce-mcp (jtauschl)](https://github.com/jtauschl/openproject-ce-mcp) ![](https://shvyac.github.io/b/jtauschl/openproject-ce-mcp.svg) - OpenProject Community Edition 向け。
- [op-mcp (LS-Instruments)](https://github.com/LS-Instruments/op-mcp) ![](https://shvyac.github.io/b/LS-Instruments/op-mcp.svg) - OpenProject API v3 向け MCP サーバ(旧 openproject-mcp-server。旧リンクはリダイレクト)。work package・添付・バージョン・プロジェクト(テンプレートからコピー)・Wiki ページを操作。PyPI と Claude Desktop 拡張で提供。
- [todoist-mcp-server](https://github.com/abhiz123/todoist-mcp-server) ![](https://shvyac.github.io/b/abhiz123/todoist-mcp-server.svg) - Todoist 連携。2025年4月以降更新なし。
- [mcp-tasks (flesler)](https://github.com/flesler/mcp-tasks) ![](https://shvyac.github.io/b/flesler/mcp-tasks.svg) - Markdown / JSON / YAML 形式のタスク管理。
- [mcp-github-project-manager (kunwarVivek)](https://github.com/kunwarVivek/mcp-github-project-manager) ![](https://shvyac.github.io/b/kunwarVivek/mcp-github-project-manager.svg) - GitHub Projects を PM 基盤にする MCP サーバ。PRD から issue 生成、マイルストーン・スプリント、要件トレーサビリティ、クリティカルパス、エージェントのタスクチェックアウト(v7.0.0)。

## 7. Obsidian 連携

- [obsidian-tasks](https://github.com/obsidian-tasks-group/obsidian-tasks) ![](https://shvyac.github.io/b/obsidian-tasks-group/obsidian-tasks.svg) - Obsidian 用のタスク管理プラグイン。
- [vault-cortex](https://github.com/aliasunder/vault-cortex) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/aliasunder/vault-cortex.svg) - ローカル/リモート(OAuth 2.1)で使える単体の Obsidian MCP サーバ。ハイブリッド検索、構造化メモリ、タスク管理に対応し、Vault 内の ToDo を AI が読み書きできる。

## 8. ToDo・タスク管理(汎用)

- [Vikunja](https://github.com/go-vikunja/vikunja) ![](https://shvyac.github.io/b/go-vikunja/vikunja.svg) - ToDo 中心、REST API 対応。
- [tududi](https://github.com/chrisvel/tududi) ![](https://shvyac.github.io/b/chrisvel/tududi.svg) - GTD 志向のタスク・プロジェクト管理。MCP クライアント向けの OAuth サインインに対応(v2.1.8)。
- [Super Productivity](https://github.com/super-productivity/super-productivity) ![](https://shvyac.github.io/b/super-productivity/super-productivity.svg) - タイムボクシングと時間記録つき。Jira / GitLab / GitHub / OpenProject / Azure DevOps と連携。
- [Taskwarrior](https://github.com/GothenburgBitFactory/taskwarrior) ![](https://shvyac.github.io/b/GothenburgBitFactory/taskwarrior.svg) - コマンドライン型。

## Awesome リスト(関連)

- [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) ![](https://shvyac.github.io/b/shvyac/awesome-requirements-system-ai.svg) - 階層的な要件ツリー(車両全体・社内IT全体)の管理と更新、AI/MCP での運用に使える OSS の一覧。(姉妹リスト)
- [awesome-selfhosted](https://github.com/awesome-selfhosted/awesome-selfhosted) ![](https://shvyac.github.io/b/awesome-selfhosted/awesome-selfhosted.svg) - 「Task Management & To-do Lists」「Software Development - Project Management」カテゴリあり。
- [awesome-project-management (shahedbd)](https://github.com/shahedbd/awesome-project-management) ![](https://shvyac.github.io/b/shahedbd/awesome-project-management.svg) - PM 全般のリソース集。
- [awesome-project-management (brianjking)](https://github.com/brianjking/awesome-project-management) ![](https://shvyac.github.io/b/brianjking/awesome-project-management.svg)
- [awesome-agile-essentials](https://github.com/SaadAAkash/awesome-agile-essentials) ![](https://shvyac.github.io/b/SaadAAkash/awesome-agile-essentials.svg) - アジャイル関連。

## Gaps(未解決の領域)

調査時点で、次の機能をまとめて備えたリポジトリは見つかっていません。

- [ ] マイルストーンの自動再計算(依存・負荷・遅延を反映)
- [ ] 担当の自動割当(スキル・負荷・依存を考慮)
- [ ] PDCA 結果から Rule への反映と版管理(例: Rule 1.0 → 1.1 → 1.2)
- [ ] 全車種横断の結果 DB と検索
- [ ] 要件ツリー(系統図)から ToDo を自動展開する仕組み
- [ ] ToDo ごとに、必要な Rule・ノウハウだけを厳選して自動で届ける仕組み

## Contributing

Pull request や issue を歓迎します。追加するリソースは、次のいずれかに当てはまるものにしてください。

- 要件・ToDo・工程・割当・PDCA・ノウハウのいずれかを扱う
- MCP 対応、または MCP 経由で操作できる

## License

This work is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). Credit: **shvtech**.

[![CC BY 4.0](https://licensebuttons.net/l/by/4.0/88x31.png)](https://creativecommons.org/licenses/by/4.0/)

## shvyac の awesome リスト

[shvyac](https://github.com/shvyac) が管理しているキュレーションリストの一覧:

- [awesome-ai-dev-tools](https://github.com/shvyac/awesome-ai-dev-tools) ![](https://shvyac.github.io/b/_/awesome-ai-dev-tools.svg)
- [awesome-ai-image-video-music](https://github.com/shvyac/awesome-ai-image-video-music) ![](https://shvyac.github.io/b/_/awesome-ai-image-video-music.svg)
- [awesome-AI-Powered-Executive-Dashboards](https://github.com/shvyac/awesome-AI-Powered-Executive-Dashboards) ![](https://shvyac.github.io/b/_/awesome-AI-Powered-Executive-Dashboards.svg)
- [awesome-ai-tool-for-mechanical-engineering](https://github.com/shvyac/awesome-ai-tool-for-mechanical-engineering) ![](https://shvyac.github.io/b/_/awesome-ai-tool-for-mechanical-engineering.svg)
- [awesome-audio-softwares](https://github.com/shvyac/awesome-audio-softwares) ![](https://shvyac.github.io/b/_/awesome-audio-softwares.svg)
- [awesome-automotive-cae](https://github.com/shvyac/awesome-automotive-cae) ![](https://shvyac.github.io/b/_/awesome-automotive-cae.svg)
- [awesome-automotive-todo-mcp](https://github.com/shvyac/awesome-automotive-todo-mcp) ![](https://shvyac.github.io/b/_/awesome-automotive-todo-mcp.svg)
- [awesome-azure-ai-dynamics365-security](https://github.com/shvyac/awesome-azure-ai-dynamics365-security) ![](https://shvyac.github.io/b/_/awesome-azure-ai-dynamics365-security.svg)
- [awesome-ballroom-dance](https://github.com/shvyac/awesome-ballroom-dance) ![](https://shvyac.github.io/b/_/awesome-ballroom-dance.svg)
- [awesome-cad-cam-cae](https://github.com/shvyac/awesome-cad-cam-cae) ![](https://shvyac.github.io/b/_/awesome-cad-cam-cae.svg)
- [awesome-cms-ai](https://github.com/shvyac/awesome-cms-ai) ![](https://shvyac.github.io/b/_/awesome-cms-ai.svg)
- [awesome-compute-cluster-ai](https://github.com/shvyac/awesome-compute-cluster-ai) ![](https://shvyac.github.io/b/_/awesome-compute-cluster-ai.svg)
- [awesome-dashboards-visualization](https://github.com/shvyac/awesome-dashboards-visualization) ![](https://shvyac.github.io/b/_/awesome-dashboards-visualization.svg)
- [awesome-ghost-artists](https://github.com/shvyac/awesome-ghost-artists) ![](https://shvyac.github.io/b/_/awesome-ghost-artists.svg)
- [awesome-hamradio](https://github.com/shvyac/awesome-hamradio) ![](https://shvyac.github.io/b/_/awesome-hamradio.svg)
- [awesome-hpc](https://github.com/shvyac/awesome-hpc) ![](https://shvyac.github.io/b/_/awesome-hpc.svg)
- [awesome-iso27001-isms-tools](https://github.com/shvyac/awesome-iso27001-isms-tools) ![](https://shvyac.github.io/b/_/awesome-iso27001-isms-tools.svg)
- [awesome-local-llm](https://github.com/shvyac/awesome-local-llm) ![](https://shvyac.github.io/b/_/awesome-local-llm.svg)
- [awesome-m5stack-arduino](https://github.com/shvyac/awesome-m5stack-arduino) ![](https://shvyac.github.io/b/_/awesome-m5stack-arduino.svg)
- [awesome-map-gis](https://github.com/shvyac/awesome-map-gis) ![](https://shvyac.github.io/b/_/awesome-map-gis.svg)
- [awesome-mcp-ai](https://github.com/shvyac/awesome-mcp-ai) ![](https://shvyac.github.io/b/_/awesome-mcp-ai.svg)
- [awesome-meshless-cae](https://github.com/shvyac/awesome-meshless-cae) ![](https://shvyac.github.io/b/_/awesome-meshless-cae.svg)
- [awesome-online-services](https://github.com/shvyac/awesome-online-services) ![](https://shvyac.github.io/b/_/awesome-online-services.svg)
- [awesome-open-source-solvers](https://github.com/shvyac/awesome-open-source-solvers) ![](https://shvyac.github.io/b/_/awesome-open-source-solvers.svg)
- [awesome-osint-ai](https://github.com/shvyac/awesome-osint-ai) ![](https://shvyac.github.io/b/_/awesome-osint-ai.svg)
- [awesome-physical-ai-kaizen](https://github.com/shvyac/awesome-physical-ai-kaizen) ![](https://shvyac.github.io/b/_/awesome-physical-ai-kaizen.svg)
- [awesome-quantum](https://github.com/shvyac/awesome-quantum) ![](https://shvyac.github.io/b/_/awesome-quantum.svg)
- [awesome-redmine-ai](https://github.com/shvyac/awesome-redmine-ai) ![](https://shvyac.github.io/b/_/awesome-redmine-ai.svg)
- [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) ![](https://shvyac.github.io/b/_/awesome-requirements-system-ai.svg)
- [awesome-reverse-engineering-ai](https://github.com/shvyac/awesome-reverse-engineering-ai) ![](https://shvyac.github.io/b/_/awesome-reverse-engineering-ai.svg)
- [awesome-trading-stock](https://github.com/shvyac/awesome-trading-stock) ![](https://shvyac.github.io/b/_/awesome-trading-stock.svg)
- [awesome-vpn-router-security](https://github.com/shvyac/awesome-vpn-router-security) ![](https://shvyac.github.io/b/_/awesome-vpn-router-security.svg)
- [awesome-web-app-design](https://github.com/shvyac/awesome-web-app-design) ![](https://shvyac.github.io/b/_/awesome-web-app-design.svg)
