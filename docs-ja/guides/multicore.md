# マルチコアの有効化

reflexion では VPP のワーカー設定はホストレベルの設定です。Edge
Ansible が VPP 起動設定をレンダリングし、
`ansible/edge/group_vars/all.yml` の `vpp_main_core` / `vpp_workers`
がコア配置を制御します (hugepages は `vpp_nr_hugepages` 経由)。
元の前提条件はそのまま引き継がれます: vRouter コアを複数にすると
トンネルスループットに効き、RSS 対応 NIC が望ましく、3 コア以上が
望ましい。小さな VM では、VPP のポーリングモードスレッドがビジー
ポーリングを行うため、VPP に与えたコアは空き容量ではないことに
注意してください (2 vCPU の VM は自らの管理経路を飢餓させかね
ません。[システム要件](../installation/system-requirements.md) を
参照)。

存在しないもの: 元の、管理 UI におけるデバイスごとの *Hardware
Configuration* フロー。ハードウェア設定は reflexion ではデバイス
ドキュメントとして保存されますが、実行中エッジのコアを再構成する
管理アクションはありません。ワーカーの変更は playbook の再実行と
再同期です。
