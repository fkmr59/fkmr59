# てるみっと（terumitt）

Web アプリを、画面からインフラまで一人で作って、そのまま運用もしています。作ったものはだいたい [terumitt-dev](https://github.com/terumitt-dev) に置いてあります。

[![X](https://img.shields.io/badge/X-@terumitt__7101-000000?logo=x&logoColor=white)](https://x.com/terumitt_7101)
[![Blog](https://img.shields.io/badge/Blog-go--lilaregard.com-1f6feb)](https://go-lilaregard.com)

<!-- terumitt-dev でのコミットも、このアカウントの貢献として数えられる -->
![GitHub Streak](https://streak-stats.demolab.com/?user=fkmr59&theme=onedark)

## Works

### myblog（公開中）— [go-lilaregard.com](https://go-lilaregard.com)

個人ブログです。アプリもインフラも CI/CD も監視も、全部自分で作って運用しています。

- **アプリ:** Rails 8.1（API）、React + TypeScript、Go（X への自動投稿）
- **インフラ:** AWS の上に Kubernetes を自前で組んでいます（kubeadm）。Terraform で管理して、公開は Cloudflare Tunnel（サーバー側に入口を開けない）
- **CI/CD・監視:** Drone CI → Amazon ECR → Keel で自動デプロイ。Prometheus と Grafana で見ています

運用で悩んで決めたことも、いくつか。

- 踏み台サーバーをやめて、接続を AWS Systems Manager にまとめました。入口が減って、お金も浮きました。
- 安さだけなら NAT インスタンスですが、AWS のおすすめで手間も少ない NAT Gateway を残しました。
- PostgreSQL 18 → 19 の更新は、本番の手順をまるごと手元の Kubernetes で試してから本番でやりました。ついでに、同じメンテナンスの時間でデータベースのディスクを暗号化しています。
- 入口に使っていた Ingress NGINX が、公式にサポート終了になりました。サポートが終わる前に Traefik に移しています。本番と同じ設定を手元で試して、戻せる形で並行稼働させてから切り替えました。

リポジトリ: [backend](https://github.com/terumitt-dev/myblog-backend) / [frontend](https://github.com/terumitt-dev/myblog-frontend) / [dispatch](https://github.com/terumitt-dev/myblog-dispatch)（インフラの定義は非公開）

### ミツアミ（開発の初期）

「理性」「感情」「本能」の 3 つの AI が質問に賛成・反対を出して、多数決で答えを返す仕組みを作ろうとしています。ユニットごとに、言語も推論の仕組みも変える設計です。

今は雛形の段階で、動くのはヘルスチェックだけ。多数決と AI の推論はこれからです。

- **予定の構成:** 司令塔は Rails API、理性は Python、感情は Go、本能は Rust、画面は React

リポジトリ: [backend](https://github.com/terumitt-dev/mitsuami-backend) / [frontend](https://github.com/terumitt-dev/mitsuami-frontend) / [理性](https://github.com/terumitt-dev/mitsuami-unit-python) / [感情](https://github.com/terumitt-dev/mitsuami-unit-go) / [本能](https://github.com/terumitt-dev/mitsuami-unit-rust)

### bokke-soul（開発中）

点群（レーザースキャン）の世界を歩き回る、ソウルライク風の探索ゲームです。建設や測量の現場で使う点群データを、掃除して、メッシュにして、軽くして、歩ける世界にしています。

- **遊べるところ:** 篝火で休んで復活地点を決める、剣と回避の戦闘、骸骨の敵、夜になると湧く敵、点群から立てた木（幹に当たり判定あり）、地域をまたいで歩ける世界
- **技術:** Godot（GDScript）、点群の加工は Python

手元では歩き回って戦えます。公開・配布はこれからです。

リポジトリ: [bokke-soul](https://github.com/terumitt-dev/bokke-soul)

### ScissAIhands（開発中）

Final Cut Pro の編集を、Claude Code や Codex から MCP 経由で手伝わせるツールです。素材の音と動きから見せ場の候補を拾い、マーカーやスローを入れた下書きの FCPXML を作ります。仕上げは人が FCP で行い、処理は手元の Mac で完結します。

音から見せ場を拾う、マーカーやスローを入れる、粗編集を作る、過去の編集のくせを当てはめる、といったことが手元の Mac でできます。画面アプリも作っているところです。未確認の部分は README に書いています。

- **技術:** Python、MCP、ffmpeg、FCPXML

リポジトリ: [scissaihands](https://github.com/terumitt-dev/scissaihands)

### kanji-note（幹事ノート）（公開中）— [kanji.go-lilaregard.com](https://kanji.go-lilaregard.com/)

飲み会の幹事さん向けの Web アプリです。候補日の投票（OK・調整中・ごめん）、アレルギーや食べたいものの聞き取り、決まった日のお知らせ文づくり、傾斜つきの割り勘と集金チェックまでできます。参加する人はログインいらずで、回答は幹事さん自身の Google スプレッドシートに入ります。

- **技術:** TypeScript、静的サイト、Google Apps Script

リポジトリ: [kanji-note](https://github.com/terumitt-dev/kanji-note)

## AI との開発

AI を相棒にして開発しています。調べる・書く・確かめるは AI と一緒に。何を作るか、本番をどう変えるかは、自分で決めます。

- **設計・実装・調査:** Claude Code と一緒に進めています。たとえば PostgreSQL の更新では、本番の手順をそのまま手元で試して、このままだと本番で失敗するところを見つけて、直してから本番に流しました。
- **レビュー:** PR を出すと、Claude と Codex がレビューしてくれます。両方 OK のときだけ自動で承認されて、マージは自分でします。レビューの観点は `CLAUDE.md` と `AGENTS.md` に書いてあります。
- **AI を組み込む:** クラウド型の AI（Claude Code など）を道具として使っています。ScissAIhands は、Claude Code や Codex から使えるツール（MCP）として作っています。ミツアミは、手元で動く AI とクラウドの AI を組み合わせる形を目指していて、今は設計の段階です。
- **気をつけていること:** パスワードや鍵は AI に渡しません。マージや本番の更新みたいに本番に響く操作は、中身を自分で見てから実行します。

## Skills

| 分野 | 使っているもの |
|---|---|
| 言語 | Ruby、TypeScript、Go、Python、GDScript |
| フレームワーク | Ruby on Rails、React、Godot |
| インフラ | AWS、Kubernetes、Terraform、Cloudflare、Docker、PostgreSQL |
| CI/CD・監視 | Drone CI、GitHub Actions、Prometheus、Grafana |
| AI | Claude Code、Codex、MCP |
