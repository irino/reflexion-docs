# ベアメタル / VM インストール

Edge Ansible (メインリポジトリの `ansible/edge/`) は Ubuntu 26.04 の
エッジをインストールします。検証済みの形態は VM です。ベアメタルは
明示的なオプトインで、設計上サポートされていますが、実ハードウェア
ではまだ検証されていません。

```sh
cargo build --release            # in edge/agent/, or take the
                                 # agent from the edge tarball
cd ansible/edge
ansible-playbook -i inventory setup.yml
```

playbook は起動順に、VPP (VPP データプレーン用)、ルーティング
コントロールプレーン、ランチャ付きのバージョン管理された agent
レイアウト、そして agent ユニットをインストールします。スタックは
2 つの変数で選びます: `edge_control_plane` (`frr` がデフォルト、
または `zebrars`) と `edge_dataplane` (`vpp-dpdk` がデフォルト、
`vpp-af-xdp`、`vpp-dpdk-afpacket-wan`、`kernel`、`cradle`。
cradle には zebra-rs が必要)。ハイブリッド
`vpp-dpdk-afpacket-wan` プレーン（ED-18a）はLANをDPDKに残し、
全WAN netdevを `edge_af_packet_wan_interfaces` に列挙します
（カーネル所有のまま、qdiscバイパス無効のaf-packetでVPPに接続し、
tc HTBがWAN送出をスケジュールします）。`edge_af_packet_wan_mtu`
がホップ両側のMTUを決め、`edge_af_packet_wan_offloads` が
オフロード選択を明示記録します（既定 `"on"`、性能優先。
GSOスーパーパケットがHTB会計を歪めます。`"off"` はCPU代償と
引き換えに正直な会計）。拒否は対象を名指しします: 管理
インタフェースのWAN列挙、vfio束縛と列挙の二重、空のWANリスト、
`dpdk_mode: no-pci`、未列挙のtype-WANインタフェース、不在・
admin-down・グローバルIP付きの列挙netdev。本プレーンは
実装済みですが実機未検証です。
別のプレーンで再実行すると排他が収束します。以前インストール
された VPP ともう一方のルーティングデーモンは停止・無効化
されます。VPP プレーンでは、playbook はエッジ tarball の
reflexion VPP プラグインを、manifest を VPP ピンと照合した
うえで配備し、ロードを検証します。DPDK の vfio-pci バインドは
永続化され、VPP より前に順序付けられたバインドユニットが
起動時に設定済み PCI デバイスを再バインドします（管理
インタフェースは決して対象にしません）。設定済みデバイスが
無ければ VPP は名指しで失敗します。オプトインのホスト
プロビジョニングは Docker (`edge_docker`)、PF_RING/ntopng
(`edge_ntop`)、strongSwan (`edge_strongswan`)、LTE/WiFi 用
NetworkManager (`edge_networkmanager`) をカバーします。
登録はオペレータの手順です
([初期セットアップ](../management/initial-setup.md))。ローカル UI
ユニットは有効化され、起動されます。

リファレンス VM レイアウト (プロジェクトの Phase 6 環境より):
NIC 1 は管理用 NAT (カーネル側に残す。SSH は Tailscale 経由で到達)、
NIC 2 は WAN としてブリッジ、NIC 3 は LAN として内部ネットワーク上、
いずれも virtio-net、VPP インタフェースではプロミスキャスモードを
許可し、VPP のポーリングが管理経路を飢餓させないよう 4 vCPU。
その最初の実実行は、ピン留めされた VPP daily と FRR が動作する状態で
収束し、agent は同一 VM 上の backend に対して登録と設定適用を行い
ました。実トラフィック検証はまだ残っています。

## ベアメタル

> **ステータス:** 設計上はサポートされていますが、検証による
> サポートはまだです。ベアメタルでの実行は一度も行われておらず、
> 最初の実行は Phase 6 の一部です。最初のホストは本番インストール
> ではなく、コンソールアクセスを備えた検証作業として扱ってください。

`edge_target: baremetal` を設定してください (デフォルトの `vm` は
何も変えません)。何かをインストールする前に、playbook は
インストール前チェックを実行します。とりわけ管理アクセスの保護です:
指定された管理インタフェース (`edge_mgmt_interface`) が存在し、
グローバル IPv4 アドレスを持ち、ダウンしておらず、WAN/LAN リスト、
AF_XDP リスト、DPDK PCI リストのいずれにも現れないこと (PCI
デバイスは `/sys` 経由で、現在のカーネルインタフェースに解決
されます)。VPP/DPDK がホスト管理に使うインタフェースを奪う構成は
拒否されます。vfio noiommu モードはベアメタルでは拒否されます。
ただし `edge_baremetal_allow_unsafe_noiommu: true` が IOMMU のない
ハードウェア上での無制限のデバイス DMA を明示的に受け入れる場合は
除きます。サイジング、LAN 指定の欠落、hugepage の状態、見えない
IOMMU グループは警告を生成します。

可能な限り物理ポートを 3 つ計画してください: 管理 (永遠にカーネル
所有、静的アドレス、SSH)、WAN、LAN。各データプレーンポートの PCI
アドレスを記録してください (`lspci -D`、`ethtool -i`)。インタ
フェース指定はカーネル名であり、チェックは両者を相互検証します。
Ubuntu Server 26.04 をインストールし、インストーラでは管理
インタフェースのみを設定し、OpenSSH を有効化し、WAN/LAN は netplan
で未設定のままにしてください。アドレス付けは agent が所有します。
ヘッドレスホストでは、ハードウェアが提供するなら、初回起動前に
シリアルコンソールをセットアップしてください。

```sh
ansible-playbook -i inventory setup.yml \
    -e edge_target=baremetal \
    -e edge_mgmt_interface=eno1 \
    -e '{"edge_wan_interfaces": ["eno2"],
         "edge_lan_interfaces": ["eno3"],
         "vpp_pci_devices": ["0000:03:00.0", "0000:04:00.0"]}' \
    -e dpdk_mode=vm-nic -e vpp_vfio_noiommu=false
```

(`dpdk_mode=vm-nic` は、列挙された PCI NIC を vfio-pci にバインド
することの歴史的な名前です。ベアメタルでも同じ仕組みです。AF_XDP
またはカーネル系プレーンでは PCI バインドは起きません。)

実行後 — そして再起動後にもう一度 — 検証してください: 管理 SSH が
まだ応答すること。`systemctl status vpp frr reflexion-agent`
(または `zebra-rs`)。hugepages が予約されていること。`lspci -k` が
データプレーン NIC を `vfio-pci` 上に、管理 NIC をそのカーネル
ドライバ上に示すこと。そしてローカル UI の System Checker が緑で
あること。その後に初めてデバイスを登録してください。

復旧: シリアルコンソールまたはローカルキーボードから、
`systemctl stop vpp reflexion-agent` でデータプレーンを停止し、
`fwkill` でホストを素の netplan に戻し、同じ `vpp_pci_devices`
リストを指定した `teardown.yml` で NIC を vfio-pci からカーネル
ドライバへ戻します。

元のガイドとの違い: ISO インストーラはなく、復旧パーティションも
なく、`admin/flexiwan` イメージアカウントもありません。ホストは
自分でインストールする素の Ubuntu 26.04 です
([Ubuntu のインストール](installing-ubuntu.md))。
