# システム要件

## エッジホスト

エッジの対象は **Ubuntu 26.04** です。検証済みの形態は VM です。
ベアメタルは明示的なオプトインと管理インタフェース保護チェックにより
設計上サポートされていますが、ベアメタルでの実行はまだ一度も
検証されていません。サイジングは元の flexiEdge の指針に従い、
agent のローカル System Checker もこれを強制します:

- CPU: 最低 2 コア、QoS ワークロードでは 3 コア以上。VPP の
  ポーリングモードドライバはビジーポーリングを行うため、メインコア、
  ワーカー、管理用の余裕を見込むこと。VPP データプレーンの VM では
  4 vCPU が実用上の下限です。
- メモリ: 最低 4 GiB、推奨 8 GiB。VPP のデフォルトの
  hugepage 予約だけで 1024 x 2 MiB = 2 GiB を占めます。
- ディスク: 最低 16 GiB。
- ネットワーク: 少なくとも 2 つのインタフェース (WAN + LAN)。
  物理ポート 3 つ (管理、WAN、LAN) が余裕のあるベアメタルの
  形態です。DPDK にはポーリングモードドライバを持つ PCIe NIC と
  IOMMU が必要です。USB NIC には DPDK の経路がありません。VM では
  virtio-net がテスト済みのタイプで、DPDK のバインドには vfio-pci を
  使います (`dpdk_mode: vm-nic`)。デフォルトの `no-pci` モードは
  tap/af_packet/virtio-user を使います。
- Hugepages: playbook はデフォルトで 1024 x 2 MiB を設定します
  (`vpp_nr_hugepages`)。

オプションのホストプロビジョニング: コンテナアプリケーション用の
Docker (`edge_docker`)、`monitorntop` 用の PF_RING/ntopng
(`edge_ntop`。Secure Boot では DKMS モジュールの MOK 署名が
必要になる場合があります)、カーネル系 IKEv2 用の strongSwan
(`edge_strongswan`)。いずれもオプトインで、デフォルトはオフです。

## 管理ホスト

backend は単一のバイナリとその設定からなります。必要なのは
PostgreSQL か、あるいは何も要りません。組み込み SQLite 形態が
デフォルトで、初回起動時にファイルを作成します。実測に基づく
SQLite の指針は次のとおりです: 実測ホストでは 250 台まで余裕があり、
オペレータの読み取り負荷が混ざると 500 台で飽和が始まり、
500 台を超える範囲は未実測で PostgreSQL 移行の閾値となります。
[運用](../guides/operations.md) を参照してください。アカウント確認
メール用に到達可能な SMTP サーバが必要です (評価用途なら mailpit の
ようなローカルのキャプチャサーバで十分です)。frontend は自身の
静的サーバで配信する静的 Web バンドルか、デスクトップビルド
(通常の WebKit/GTK ライブラリが必要で、現時点ではパッケージ化
されておらず CI でのコンパイル検証のみ) です。
