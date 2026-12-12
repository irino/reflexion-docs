# 詳細トラブルシューティング

エッジは Ubuntu + VPP + ルーティングデーモンであり、標準の
ツールが適用できます。ただし、これらのチェックのいくつかは
実働のデータプレーンを実際に動作させるものであり、そのエンド
ツーエンドの検証はまだ Phase 6 である、という留保付きです。

- **VPP**: `vppctl show interface`、`show ip fib`、
  `show hardware` でデータプレーンを調べます。パケット
  キャプチャは VPP 自身のもの（`pcap dispatch trace`）です。
  tcpdump は DPDK にバインドされたトラフィックを見られない
  ためです。経路は、カーネル FIB をミラーリングする
  linux-cp 経由で VPP の FIB に現れるはずです。経路が
  デーモンにあるのにカーネル FIB に無ければ、問題は VPP より
  上にあります。カーネル FIB にあるのに VPP の FIB に
  無ければ、linux-cp のミラーリングです。
- **ルーティングデーモン**: `vtysh -c "show running-config"`
  （FRR）または `vtyctl vtysh`（zebra-rs）。生成された FRR
  テキストは、`vtysh -C` でデーモンなしに構文チェック
  できます。修正としてデーモン設定を手で編集しないで
  ください。agent の同期エンジンがそれを所有しており、
  元に戻すよう収束させます。
- **Netplan**: 所有者は 2 つあります。あなたのインストーラ
  ファイルと、ローカル UI の
  `/etc/netplan/60-reflexion-ui.yaml` です。Edge Ansible は
  netplan を管理しません。
- **トンネル**: トンネル接続性の UDP テストとループバック
  アドレッシングのルールは
  [トンネルのページ](../management/tunnels.md) にあります。
  カーネル系プレーン上の IPsec/IKEv2 は strongSwan
  （`swanctl --list-sas`）、VPP プレーン上では VPP ikev2
  プラグインです。デバッグの前に、選択したプレーンが
  どちらの形態を描画するかを確認してください
  （[IPsec ピアリング](../management/ipsec-peering.md) を参照）。
  VPP パケットトレースと zebra-rs BGP ステータスは、まだ
  デバイスのライブ読み取りにはなっていません。それらには
  上記のホストツールを使ってください。
