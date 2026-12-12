# ローカルエッジ UI

`reflexion-agent ui` はエッジのローカルセットアップ UI — 元の
flexiEdge の :8080 インタフェースに相当するもの — を agent
バイナリのモードとして提供するため、デバイスが登録される前でも
動作します。Edge Ansible はこれを `reflexion-agent-ui` ユニット
としてインストールします (デフォルトで有効。
`edge_agent_ui: false` で無効化)。その見た目は元のデザイン言語 —
ダークなサイドバー、白いトップバー、白いカード、ピル型の
ステータスバッジ — に従い、ブランディングは reflexion 独自です。

## ページ

- **Home** — デバイス情報: ホスト名、OS/カーネル、agent と
  プロトコルの版数、デバイス ID、登録状態とブローカー、適用済み
  設定バージョン、自己アップグレード状態、そして agent / VPP / FRR
  サービス状態を running/stopped のピルで表示します。
- **System Checker** — flexiWAN のシステム要件 (OS、CPU、メモリ、
  ディスク、hugepages、サービス状態、NIC 数、backend への到達性)
  に対するホストの状態。各行は Passed / Warning / Failed のピルです。
  安全な修正がある行には、確認ページの先に **Fix** ボタンが
  提供されます: 実行時に `vm.nr_hugepages` を引き上げる
  (VPP 実行中は不可)、または停止中の vpp / routing / agent
  サービスを起動する、といったものです。チェッカーはパッケージの
  インストール、ネットワーク設定の変更、インタフェースのバインドを
  一切行いません。
- **Interfaces** — ホストの実インタフェース一覧 (MAC、MTU、
  キャリア、ドライバ、アドレス)。root で実行している場合、管理者は
  インタフェースごとに静的 IPv4 アドレス、ゲートウェイ、DNS を
  設定できます。保存すると UI 所有の netplan ファイル
  (`/etc/netplan/60-reflexion-ui.yaml`、タイムスタンプ付き
  バックアップを保持) を書き、`netplan generate` で検証し、
  失敗時は以前のファイルを復元します。
- **Settings** — 登録状態と登録フォーム: 組織トークンを入力すると、
  CLI の `register` リクエストとまったく同じものが実行されます。
  その後、frontend でデバイスを承認してください。
- **Troubleshoot** — `reflexion-agent` と `reflexion-agent-ui` の
  ジャーナル (行数、部分文字列フィルタ) に加え、**Download all
  logs**: ジャーナル、チェッカー結果、インタフェース一覧、版数を
  まとめた `.tar.gz` です。アイデンティティ、UI パスワード、
  トークンは決して含まれません。
- **Advanced** — サービスごとの再起動 (ホワイトリストのユニット
  のみ) を備えた System Services テーブル、**Clear Device
  Configuration** (適用済み設定を削除、登録は保持) と **Reset
  Device** (アイデンティティ + 適用済み設定を削除。先に frontend で
  デバイスを削除してください)。どちらの危険なアクションも確認
  ページの先にあります。

## アクセス制御

`REFLEXION_UI_PASSWORD` か、状態ディレクトリ内の `ui-password`
ファイルで管理者パスワードを設定してください。すると UI は
`/login` にログインフォーム (ユーザ `admin`) を提供し、12 時間の
サーバ側セッションを保持します。パスワードが設定されていない場合、
UI はループバックのみにバインドし、ログインを省略します。LAN
アドレス上で未認証で提供されることは決してありません。デフォルトでは
平文 HTTP で話します。`--https-cert` / `--https-cert-key`
(または対応する環境変数 / Edge Ansible 変数) を設定すると、同じ
ポートで HTTPS のみを提供します。半端に設定された、または読み取れない
証明書ペアは起動を拒否します。HTTPS 形態であっても、インターネットに
面したサービスではなく、信頼できる管理セグメント上のセットアップ
ツールとして扱ってください。

![架空のデモデータを含むローカルエッジ UI のホームページ](../assets/images/agent-home.png)

*Home: デバイス情報、登録状態、サービスピル (デモキャプチャ。
そのホストには systemd ユニットがインストールされておらず、
ピルはその旨を表示しています)。*

![ローカルエッジ UI のシステムチェッカー](../assets/images/agent-system-checker.png)

*System Checker: Passed / Warning / Failed の行。安全な修正を
提供する行には Fix が付きます。*

![ローカルエッジ UI のトラブルシュートページ](../assets/images/agent-troubleshoot.png)

*Troubleshoot: ユニットのジャーナルと全ログダウンロード。*

![ローカルエッジ UI の詳細設定ページ](../assets/images/agent-advanced.png)

*Advanced: サービステーブルとクリア/リセットの危険ゾーン。*

![ローカルエッジ UI のログインページ](../assets/images/agent-login.png)

*Login (ユーザ `admin`、設定済みの管理者パスワード)。*
