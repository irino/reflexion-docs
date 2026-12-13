# reflexion の入手とインストール

reflexion はプレリリースであり、まだリリースがタグ付けされて
いないため、現時点の経路はソースからのビルドです。配布の仕組みは
整っています: `vX.Y.Z` タグにより、ビルド来歴の証明
(build-provenance attestation) 付きで、2 つの tarball と
`SHA256SUMS` が GitHub Releases に公開されます。

- `reflexion-management-<version>-x86_64-unknown-linux-gnu.tar.gz`
  — `bin/reflexion-backend` と静的な `frontend/` バンドル。
- `reflexion-edge-<version>-x86_64-unknown-linux-gnu.tar.gz`
  — `bin/reflexion-agent` と、`vpp-plugins/` 配下のreflexion
  VPPプラグイン（multilink、LAN NAT）。ビルド対象のピン留め
  VPPを名指しする `manifest.json` 付きです。CIがピン留めVPP
  パッケージに対してビルドし、プラグイン無しで構築された
  tarballは欠落をmanifestで宣言します。エッジスタックの残りは
  Edge Ansibleから来ます。Ansibleは配備前にmanifestを
  インストール済みVPPピンと照合し、ロードを検証します。

展開前にダウンロードを検証してください:

```sh
sha256sum -c SHA256SUMS
tar xzf reflexion-management-<version>-x86_64-unknown-linux-gnu.tar.gz
reflexion-management-<version>/bin/reflexion-backend --version
```

バイナリには glibc 2.39 以降が必要です。tarball は以下と同じ
手動および Ansible の経路に供給されます。変わるのはバイナリの
入手元だけで、設定方法は変わりません。

## ソース / Ansible 経路

- **Backend**: `backend/` で `cargo build --release` するか、
  `ansible/management/` の管理 Ansible を使います。これはバイナリを
  専用ユーザ下の systemd サービスとしてインストールし、モード 0600 の
  環境ファイルをレンダリングし、プレースホルダのシークレットを拒否し、
  TLS ペアと frontend dist を配置できます。backend は初回起動時に
  スキーマを作成し、TLS を自前で終端できます。
- **Frontend**: Dioxus CLI 0.7 でビルドする
  (`dx serve --platform web`、または `--features desktop` の
  デスクトップビルド) か、リリース tarball の静的バンドルを
  ホストします。ビルドの前提条件は、安定版 Rust ツールチェーンと
  `wasm32-unknown-unknown` ターゲットです。backend は frontend を
  配信しません。静的サーバのオリジンを backend の CORS ホワイト
  リストに追加してください。
- **Edge**: `edge/agent/` で agent をビルドするか、エッジ tarball
  から取得し、Ubuntu 26.04 に対して Edge Ansible を実行します。
  [インストールガイド](../guides/baremetal-vm.md) を参照してください。
  ピン留めされたサードパーティ版数 (VPP、FRR、zebra-rs、cradle-rs) は
  [互換性](../overview/compatibility.md) に記載されています。

元の ISO/仮想アプライアンスのダウンロードフローに相当するものは
reflexion にはまだありません。インストールメディアとアプライアンス
イメージは文書化された手順ではなく、未決項目のままです。
