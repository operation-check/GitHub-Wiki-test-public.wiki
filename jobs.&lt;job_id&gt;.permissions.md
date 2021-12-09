### jobs.<job_id>.permissions
`GITHUB_TOKEN`に付与されたデフォルトの権限を変更し、必要に応じてアクセスを追加または削除して、必要最小限のアクセスのみを許可することができます。
詳細については、"ワークフローでの認証 https://docs.github.com/en/enterprise-cloud@latest/actions/security-guides/automatic-token-authentication#permissions-for-the-github_token "を参照してください。

ジョブ定義内でパーミッションを指定することで、必要に応じてジョブごとに`GITHUB_TOKEN`に対する異なるパーミッションのセットを構成できます。
また、ワークフロー内のすべてのジョブのパーミッションを指定することもできます。
ワークフローレベルでのパーミッションの定義については、permission https://docs.github.com/en/enterprise-cloud@latest/actions/learn-github-actions/workflow-syntax-for-github-actions#permissions を参照してください。

利用可能なスコープとアクセス値
```
permissions:
  actions: read|write|none
  checks: read|write|none
  contents: read|write|none
  deployments: read|write|none
  id-token: read|write|none
  issues: read|write|none
  discussions: read|write|none
  packages: read|write|none
  pull-requests: read|write|none
  repository-projects: read|write|none
  security-events: read|write|none
  statuses: read|write|none
```
これらのスコープのいずれかにアクセスを指定すると、指定されていないすべてのスコープが `none` に設定されます。

以下の構文を使用して、利用可能なすべてのスコープに対する読み取りまたは書き込みのアクセスを定義できます。
```
  permissions: read-all|write-all
```
`permissions` キーを使ってフォークしたリポジトリの読み込み権限を追加したり削除したりすることはできますが、通常は書き込み権限を付与することはできません。
この動作の例外は、admin ユーザーが GitHub Actions 設定で Send write tokens to workflows from pull requests オプションを選択している場合です。
詳細は、"Managing GitHub Actions settings for a repository https://docs.github.com/en/enterprise-cloud@latest/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/managing-github-actions-settings-for-a-repository#enabling-workflows-for-private-repository-forks " を参照ください。

### 例：

この例では、`stale`という名前のジョブにのみ適用される`GITHUB_TOKEN`にパーミッションを設定しています。
`issues`と`pull-requests`のスコープには書き込み権限が与えられます。
その他のスコープにはアクセス権がありません。
```
jobs:
  stale:
    runs-on: ubuntu-latest

    permissions:
      issues: write
      pull-requests: write

    steps:
      - uses: actions/stale@v3
```

[[ jobs.&lt;job_id&gt;. ]]へ戻る。
