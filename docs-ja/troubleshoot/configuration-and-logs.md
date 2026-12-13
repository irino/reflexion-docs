# 設定とログ

**agent が設定済みだと考えている内容**は、すべてその状態
ディレクトリ（既定 `/var/lib/reflexion-agent`）にあります。

| ファイル | 内容 |
|---|---|
| `machine-id`、`identity.json` (0600) | デバイスのアイデンティティ |
| `applied.json`（+ ステージング） | 最後に適用したリクエストセット、そのプラン、failed フラグ、multilink ラベルレジストリ |
| `current.json` / `previous.json` / `staging.json` | `status` / `rollback` の背後にあるトランザクションスナップショット |
| `plan-current.txt` | 現在収束しているプランテキスト（ファイルターゲット） |
| `ui-interfaces.json` | ローカル UI のインタフェース編集セット |
| `ui-password` | 任意のローカル UI 管理者パスワード |
| `applications.json` | インストール済みアプリケーションのレジストリ |
| `link-monitor-state.json` | リンクモニタのランタイム状態 |
| `healing-state.json` | ネットワークヒーリングの監査記録 |
| `upgrade.json` | 自己アップグレードのフェーズ、ターゲット、試行履歴 |
| `name-book.json` | devIdからインタフェース名へのレコード（手動レコードは自動シードで上書きされません） |
| `nm-connections.json` (0600) | agentがLTE/WiFi用に作成したNetworkManager接続 |
| `stats-previous.json` | 統計デルタの背後にある前回カウンタサンプル |
| `forwarding-prior.json` | カーネルプレーンのplanが転送を要求しなくなった時に復元するsysctl値 |

`reflexion-agent show` はこれらを原典のビューとして描画
します（設定、シグネチャ ― 正規化された適用済みリクエスト
セットに対する SHA-256 ― ネットワーク、データベースの
スライス、デーモン／ルータのステータス、ウォッチドッグの
状態）。

**ログ**は、`reflexion-agent` と `reflexion-agent-ui` の
systemd ジャーナル（`journalctl -u reflexion-agent`）、
ローカル UI の Troubleshoot ページ、または `dump`
アーカイブ（[概要](overview.md) を参照）です。このアーカイブは
原典のプローブセットを再現し、利用できないプローブは理由と
ともに記録されます。ホストで収集可能なデバイスのライブ
読み取りは、VPP パケットトレースと zebra-rs BGP ステータスを
含めて実装済みです。実機再テストは Phase 6 の作業です。
