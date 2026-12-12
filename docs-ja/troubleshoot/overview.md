# トラブルシューティング概要

症状を所有する面から始めてください。

- **デバイスの状態**: frontend のデバイス詳細（ステータス、
  ヘルス、統計、ジョブ）と、エッジ上の
  `reflexion-agent status`。
- **ホストの適合性**: ローカル UI の System Checker。
  失敗している要件（hugepages、NIC 数、サービス、backend
  到達性）を名指しします。
- **ログ**: ローカル UI の Troubleshoot ページ（agent と UI の
  ジャーナル）、または完全なサポートアーカイブ。
  `reflexion-agent dump`（または UI の Download all logs）は、
  ジャーナル、チェッカ結果、インタフェースインベントリ、
  バージョンを含む `fwdump-<host>-<time>.tar.gz` を生成します。
  アイデンティティやトークンの素材が含まれることは決してありません。
  `--full` は適用済み設定ドキュメントを追加します。
- **設定**: `reflexion-agent show --configuration all` は、
  agent が適用済みだと考えている内容を表示し、
  `reflexion-agent plan <file>` は、システムに触れることなく、
  リクエストセットが*変換されるとどうなるか*を表示します。

よくある形として、登録はするが決して接続しないデバイスは
通常未承認です。まったく登録できないデバイスは通常、
backend の `devId` バリデーションかバージョンゲートで
失敗しています。VPP 起動後に管理経路が死ぬエッジは通常、
小さな VM 上の CPU 飢餓です
（[システム要件](../installation/system-requirements.md) を参照）。
