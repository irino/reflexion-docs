# クイックスタート

ソースツリーから登録済みエッジまでの最短経路:

```sh
# management side
cd backend && cargo build --release
DATABASE_URL=sqlite://reflexion.db ./target/release/reflexion-backend

# frontend (separate checkout step; see the frontend README)
cd frontend && dx serve --platform web
# log in against http://localhost:3000, create an organization,
# set it as default, create a registration token

# edge side (Ubuntu 26.04 VM)
cd edge/agent && cargo build --release
cd ../../ansible/edge && ansible-playbook -i inventory setup.yml

# on the edge: register, then approve in the frontend
reflexion-agent register --server http://<management>:3000 --token <org token>
systemctl start reflexion-agent
```

Ansible でインストールされるユニットは、エージェントをその
ランチャー経由で `--target real` 付きで実行するため、適用
されたプランは選択されたデータプレーンと制御プレーンを駆動
します。`reflexion-agent run` を手で実行すると、デフォルトは
ファイルターゲットとなり、ホストをプログラムすることなく収束
したプランを記録します。`--target real` は、選択された
プレーン向けに準備されたホストでのみ渡してください。

各ステップで「動作している」状態がどう見えるか: バックエンド
が `GET /api/version` に応答します。フロントエンドで
register -> verify -> login が完了します。デバイスがフロント
エンドに未承認として現れ、承認されエージェントがチャネルを
保持すると接続済みとして現れます。フロントエンドでの Apply は
デバイスの設定バージョンを引き上げ、エージェントは適用された
設定をその状態ディレクトリに記録します。

正直な留保は配線ではなく検証です。登録は実際のインターフェース
インベントリを使い、物理アプライヤは存在しますが、実トラ
フィック下での転送は Phase 6 の作業です。最初のデプロイは、
特にベアメタルでは、検証作業として扱ってください。
