# サポートプラットフォーム

現在サポートされているのは、「インストールツールが対象とし、
チェックを行う」という意味で、次のものです:

- **Edge**: Ubuntu 26.04。Phase 6 のリファレンス環境は
  VirtualBox VM で、NAT の管理インタフェース (カーネル側に残し、
  Tailscale SSH 経由で到達)、ブリッジの WAN インタフェース、
  内部ネットワークの LAN インタフェースを持ち、いずれも
  virtio-net です。ベアメタルも同じ Ubuntu 26.04 + Ansible の
  経路を使い、`edge_target: baremetal`、指定された管理/WAN/LAN
  インタフェース、インストール前の拒否チェックを伴います。設計上
  サポートされていますが、検証は最初の実ホスト待ちです。
- **Management**: backend バイナリと、任意で PostgreSQL を実行する
  Linux ホスト。frontend はブラウザ内か、Linux 上のデスクトップ
  ビルドとして動作します。リリース tarball は、リリースがタグ付け
  された時点で `x86_64-unknown-linux-gnu` を対象とし、glibc 2.39 を
  下限とします。
- **データプレーン**: VPP+DPDK (デフォルト)、VPP+AF_XDP、Linux
  カーネル、cradle-rs (zebra-rs が必要)。コントロールプレーンは
  FRR または zebra-rs です。組み合わせマトリクスと非対称性については
  [互換性](../overview/compatibility.md) を参照してください。

提供されないもの: ビルド済み仮想アプライアンス、ISO インストーラ、
パートナーハードウェアイメージ、クラウドイメージ。クラウド展開
ガイドはこのドキュメントセットの対象外です。モバイル frontend
ターゲットは先送りされています。
