# 手動インストール

playbook を使わず、各部品を手作業でインストールすること。リリース
tarball (リリースがタグ付けされた後) とソースビルドは同じ経路に
供給されます。[入手とインストール](../installation/getting-and-installing.md)
を参照してください。

## 管理側

1. ビルド: `backend/` で `cargo build --release` するか、管理
   tarball を展開します。
2. 環境変数で設定します (または Node 式キー名の `REFLEXION_CONFIG`
   JSON オーバーレイ): `DATABASE_URL` (PostgreSQL URL、または
   デフォルトの組み込み SQLite)、確認メールが流れるようメーラ設定
   (`MAILER_PROVIDER`、`MAILER_HOST`、`MAILER_PORT`、...)、そして
   任意で TLS ペア (`HTTPS_CERT` / `HTTPS_CERT_KEY`)。トークン
   シークレットについては、実際の `USER_SECRET_KEY` /
   `DEVICE_SECRET_KEY` 値を設定するか、初回起動時の生成に任せて
   未設定のままにします。開発用プレースホルダを明示的に設定すると
   起動が拒否されます。[運用](operations.md) を参照してください。
3. バイナリを実行します。スキーマ (と、無い場合は SQLite ファイル)
   を作成し、`httpPort` (デフォルト 3000) で待ち受けます。TLS ペアが
   設定されている場合は `httpsPort` (デフォルト 3443) でも HTTPS を
   提供し、デフォルトで HTTP をそちらへリダイレクトします。
4. frontend バンドルを自身の静的サーバで配信し (または Dioxus CLI で
   ビルド/配信し)、そのオリジンを backend の `CORS_WHITELIST` に
   追加し、ログイン画面を backend URL に向けます。backend 自身は
   frontend を配信しません。

再現可能な経路は管理 Ansible (`ansible/management/`) です: 専用
ユーザ下の systemd サービス、モード 0600 の環境ファイル、
プレースホルダシークレットの拒否、任意の TLS ペアと frontend dist
の配置。その最初の実実行はまだ残っています。

## エッジ側

Edge Ansible は、手動経路のチェックリストをコードにしたものです。
その内容は順に: ターゲットチェック (ベアメタルモード)。FD.io
リポジトリからピン留めされた VPP をインストール (keyring ファイル +
`signed-by`、apt ピン + hold) し、hugepages とレンダリングされた
`startup.conf` (`.baseline` コピー付き) を用意。Ubuntu アーカイブ
から FRR を、*または* zebra-rs apt リポジトリから zebra-rs
(+ cradle-rs) をピン留めしてインストール。任意で Docker、
PF_RING/ntopng、strongSwan をプロビジョニング。自己アップグレードが
使うバージョン管理された agent レイアウトとランチャをインストール。
`reflexion-agent` と `reflexion-agent-ui` ユニット、および `fwkill`
を `/usr/local/sbin` にインストール。同じことを手作業で行うことは
可能です — `ansible/edge/` 配下の playbook が正確な記録です — そして
`teardown.yml` は vfio-pci NIC のアンバインドを含めてそれを逆転
させます。
