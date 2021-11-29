### permissions
必要に応じてアクセス権を追加または削除することで、必要最小限のアクセスのみを許可するように、ワークフローに付与されているデフォルトのパーミッションを変更することができます。
詳細は、「ワークフローでの認証」 https://docs.github.com/en/actions/security-guides/automatic-token-authentication#permissions-for-the-github_token を参照してください。

キーは、ワークフロー内のすべてのジョブに適用されるトップレベルのキーとしても、特定のジョブ内でも使用できます。
特定のジョブ内にキーを追加すると、そのジョブ内でキーを使用するすべてのアクションおよび実行コマンドに、指定したアクセス権が付与されます。
詳細については、以下 を参照してください。

#### permission の種別
```
permissions:
  actions: 
  checks: 
  contents: 
  deployments: 
  id-token: 
  descussions: 
  packages: 
  pull-requests: 
  repository-projects: 
  security-events: 
  statuses: 

※全て read/ write/ none で設定。
```

#### permission 使用例:
この例では、ワークフロー内のすべてのジョブに適用されるパーミッションを設定しています。
すべてのパーミッションに読み取り権限が与えられています。
```
name: "parmission setting"
on: [ push ]
  permissions: read-all
jobs:
```

[[ ymlの記述ルール ]]へ戻る。