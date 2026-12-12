# Agent サービスと CLI

Ansible でインストールされたエッジでは、agent は
`reflexion-agent` systemd ユニットとして動作します
（ローカル UI は `reflexion-agent-ui`）。
`systemctl restart reflexion-agent` がサービスレベルの
リセットです。オペレータ CLI は原典の `fwagent` コマンド
セットをミラーリングします。

| コマンド | 目的 |
|---|---|
| `register` | organization トークンで登録する |
| `run` / `daemon` | チャネルループ（バックオフ付き再接続） |
| `start` / `stop` | 状態ディレクトリの stop フラグ経由で実行中デーモンを接続／切断する。既定では VPP/FRR サービスも開始／停止する（`-r` はルータを保持する） |
| `status` | 登録状態 + 適用済み設定バージョン |
| `show` | 永続化された状態に対する `--agent`、`--configuration`、`--networks`、`--database`、`--status`、`--watchdog` のビュー |
| `plan` / `cli` | リクエストセットのオフライン変換（`cli` はスクリプトとリクエストごとの報告を追加する） |
| `dump` | fwdump 相当のサポートアーカイブ |
| `reset` | `-s` は適用済み設定を消去する。無指定は登録も消去する。`-p` は UI の netplan ストア内の PPPoE エントリも消去する |
| `rollback` | 前の設定スナップショットを復元する |
| `simulate` | N 台のフェイクデバイスを登録して保持する（負荷テスト） |
| `ui` | ローカル Web UI を提供する |
| `version` | コンポーネントのバージョンテーブル（agent、プロトコル、ホストからプローブした VPP/FRR） |

`fwkill`（`/usr/local/sbin` にインストール）は緊急停止です。
接続停止を記録し、agent/UI/VPP/FRR サービスを停止し、VPP の
`startup.conf.baseline` を復元し、netplan を適用します。
`--clean_cfg` は適用済み設定もリセットします。`configure`
ツリーは、可能な箇所では実働しています。インタフェースと
span の作成／削除は、ローカルリクエストとして同期エンジン
経由で収束します（backend の同期が優先され、それらを
ロールバックします）。PPPoE、jobs-update、
connection-recovery-stop の枝は、対象が無い理由を報告します。
`show --healing status` はネットワークヒーリングの状態を
報告し、ローカル UI の Home ページは自己アップグレードの
状態を表示します。完全な規範的対応付けは、メイン
リポジトリの内部設計ドキュメント「fwagent CLI parity」に
あります。
