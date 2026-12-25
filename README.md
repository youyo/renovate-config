# renovate-config

youyo のリポジトリで共通に使う [Renovate](https://docs.renovatebot.com/) の設定。

| ファイル | 中身 |
|---|---|
| `default.json` | CI が通れば自動でマージする。公開から 3 日待つ（脆弱性の修正も）。major は一覧に出すだけ。Dockerfile・docker-compose・Terraform と、公開・デプロイ用の workflow の Actions は、人がマージする |
| `major.json` | major も自動でマージする（GitHub Actions・Dockerfile・docker-compose・Terraform を除く）。PR の CI で単体テストと、E2E か結合テストの両方が走るリポジトリ用 |
| `manual.json` | PR は作るが、マージは人がする。マージで本番に出るリポジトリなど |
| `hold.json` | 一覧だけ作り、人が選ぶまで PR も作らない |

## 使い方

各リポジトリの `renovate.json` に書く。後に書いた方が勝つので、`local>youyo/renovate-config` を必ず先に書く。

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["local>youyo/renovate-config", "local>youyo/renovate-config:major"]
}
```

特定の依存だけの例外は、そのリポジトリの `packageRules` に書く。

Dockerfile などを手動にしているのは、PR の CI で試していないことが多いため。CI で組み立てて試しているリポジトリでは、次のように自動に戻せる。

```json
"packageRules": [{ "matchManagers": ["dockerfile"], "matchUpdateTypes": ["minor", "patch", "digest"], "automerge": true }]
```

## 変えるとき

- `main` に入れると、使っている全部のリポジトリに次の実行から効く。先に `mise run lint` を通す
- このリポジトリは公開なので、秘密と、非公開のリポジトリの名前を書かない
- `default.json` の最後の規則により、youyo 以外のリポジトリでは何も更新しない。ほかで使うときは、写して書き換える
