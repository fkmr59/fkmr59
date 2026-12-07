# てるみっと（terumitt）

Web アプリを、画面からインフラまで一人で作って運用しています。作ったものは主に [terumitt-dev](https://github.com/terumitt-dev) に置いています。

[![X](https://img.shields.io/badge/X-@terumitt__7101-000000?logo=x&logoColor=white)](https://x.com/terumitt_7101)
[![Blog](https://img.shields.io/badge/Blog-go--lilaregard.com-1f6feb)](https://go-lilaregard.com)

<!-- terumitt-dev でのコミットも、このアカウントの貢献として数えられる -->
![GitHub Streak](https://streak-stats.demolab.com/?user=fkmr59&theme=onedark)

## Works

### myblog — [go-lilaregard.com](https://go-lilaregard.com)

個人ブログ。アプリ、インフラ、CI/CD、監視まで、設計から運用までを一人で担当しています。

- **アプリ:** Rails 8.1（API）、React + TypeScript、Go（X への投稿の連携）
- **インフラ:** AWS 上に Kubernetes を自前で構築（kubeadm）、Terraform、Cloudflare Tunnel で公開（サーバーへの入口を開けない）
- **CI/CD・監視:** Drone CI → Amazon ECR → Keel で自動デプロイ、Prometheus と Grafana

運用で判断したことの例です。

- 踏み台サーバーを廃止して、接続を AWS Systems Manager に一本化しました。入口を減らし、費用も下げています。
- 費用だけなら NAT インスタンスの方が安くなりますが、AWS が推奨し、運用の手間が少ない NAT Gateway を選びました。
- PostgreSQL 18 → 19 の更新は、手元の Kubernetes で手順をそのまま予行してから本番で行い、同じ停止時間の中でデータベースのディスクを暗号化しました。

リポジトリ: [backend](https://github.com/terumitt-dev/myblog-backend) / [frontend](https://github.com/terumitt-dev/myblog-frontend) / [dispatch](https://github.com/terumitt-dev/myblog-dispatch)（インフラの定義は非公開）

### ミツアミ

3 つの AI「理性」「感情」「本能」が質問に賛否を出し、多数決で結論を返す仕組みです。ユニットごとに言語と推論の仕組みを変えています。

- **司令塔:** Rails API
- **理性:** Python（FastAPI、PyTorch）
- **感情:** Go（net/http、llama.cpp）
- **本能:** Rust（axum、ONNX Runtime）
- **画面:** React

リポジトリ: [backend](https://github.com/terumitt-dev/mitsuami-backend) / [frontend](https://github.com/terumitt-dev/mitsuami-frontend) / [理性](https://github.com/terumitt-dev/mitsuami-unit-python) / [感情](https://github.com/terumitt-dev/mitsuami-unit-go) / [本能](https://github.com/terumitt-dev/mitsuami-unit-rust)

### bokke-soul

点群（レーザースキャン）の世界を歩く、ソウルライク風の探索ゲームです。建設・測量の現場で使われる点群データを、掃除・メッシュ化・軽量化して、歩き回れる世界にしています。

- **技術:** Godot（GDScript）、点群の加工は Python

リポジトリ: [bokke-soul](https://github.com/terumitt-dev/bokke-soul)

### kanji-note（幹事ノート）— [kanji.go-lilaregard.com](https://kanji.go-lilaregard.com/)

飲み会の幹事向けの Web アプリです。候補日の投票、決まった日の連絡文づくり、傾斜をつけた割り勘と集金の確認ができます。参加者はログイン不要で、回答は幹事自身の Google スプレッドシートに保存します。

- **技術:** TypeScript、静的サイト、Google Apps Script

リポジトリ: [kanji-note](https://github.com/terumitt-dev/kanji-note)

## AI との開発

AI を相棒にして開発しています。調べる、書く、確かめるは AI と一緒に進め、何を作るか、本番をどう変えるかは自分で判断します。

- **設計・実装・調査:** Claude Code と一緒に進めます。たとえば PostgreSQL の更新では、本番の手順をそのまま手元の Kubernetes で予行し、そのままでは本番で失敗する箇所を見つけて、直してから実行しました。
- **レビュー:** PR ごとに Claude と Codex がレビューします。両方が問題なしと判断したときだけ自動で承認され、マージは自分で行います。レビューの観点は `CLAUDE.md` と `AGENTS.md` に書いています。
- **AI を組み込む:** ミツアミでは、PyTorch、llama.cpp、ONNX Runtime で動くモデルを、それぞれ別の言語のサービスとして動かしています。
- **守っていること:** パスワードや鍵などの秘密は AI に渡しません。本番に影響する操作（マージ、本番の更新の実行）は、自分で内容を確認してから行います。

## Skills

| 分野 | 使っているもの |
|---|---|
| 言語 | Ruby、TypeScript、Go、Python、Rust、GDScript |
| フレームワーク | Ruby on Rails、React、FastAPI、axum、Godot |
| インフラ | AWS、Kubernetes、Terraform、Cloudflare、Docker、PostgreSQL |
| CI/CD・監視 | Drone CI、GitHub Actions、Prometheus、Grafana |
| AI | Claude Code、Codex（PR のレビュー）、PyTorch、llama.cpp、ONNX Runtime |
