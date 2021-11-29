### jobs.<job_id>.steps[].uses
ジョブのステップの一部として実行するアクションを選択します。
アクションは、再利用可能なコードの単位です。
ワークフローと同じリポジトリ、パブリックリポジトリ、または公開されたDocker Container image. https://hub.docker.com/ で定義されたアクションを使用できます。

使用するアクションのバージョンを、Git ref、SHA、またはDockerタグ番号を指定して含めることを強くお勧めします。
バージョンを指定しないと、ワークフローが壊れたり、アクションのオーナーがアップデートを公開したときに予期せぬ動作をしたりする可能性があります。

- リリースされたアクションのバージョンのコミットSHAを使用することは、安定性とセキュリティのために最も安全です。
- 特定のメジャーアクションバージョンを使用することで、互換性を維持しながら重要な修正やセキュリティパッチを受け取ることができます。
また、ワークフローが確実に機能するようになります。
- アクションのデフォルトブランチを使うのは便利かもしれませんが、誰かが新しいメジャーバージョンをリリースして変更を加えた場合、ワークフローが壊れる可能性があります。

アクションの中には、`with` [[jobs.<job_id>.steps[*].with]] キーワードで設定しなければならない入力を必要とするものがあります。
アクションのREADMEファイルを見て、必要な入力を確認してください。

アクションは、JavaScriptファイルまたはDockerコンテナです。
使用するアクションがDockerコンテナの場合、Linux環境でジョブを実行する必要があります。
詳細については、`run-on` [[jobs.<job_id>.runs-on]] を参照してください。

#### 例：バージョン管理されたアクションの使用
```
steps:
  # Reference a specific commit
  - uses: actions/checkout@a81bbbf8298c0fa03ea29cdc473d45769f953675
  # Reference the major version of a release
  - uses: actions/checkout@v2
  # Reference a specific version
  - uses: actions/checkout@v2.2.0
  # Reference a branch
  - uses: actions/checkout@main
```

#### 例：パブリックアクションの使用
`{owner}/{repo}@{ref}`
パブリックなGitHubリポジトリのbranch、ref、SHAを指定することができます。
```
jobs:
  my_first_job:
    steps:
      - name: My first step
        # Uses the default branch of a public repository
        uses: actions/heroku@main
      - name: My second step
        # Uses a specific version tag of a public repository
        uses: actions/aws@v2.0.1
```

#### 例：サブディレクトリでのパブリックアクションの使用
`{owner}/{repo}/{path}@{ref}`
パブリックな GitHub リポジトリ内のサブディレクトリで、特定のブランチ、参照、または SHA を指定します。
```
jobs:
  my_first_job:
    steps:
      - name: My first step
        uses: actions/aws/ec2@main
```

#### 例：ワークフローと同じリポジトリでのアクションの使用
`./path/to/dir`
ワークフローのリポジトリにあるアクションを含むディレクトリへのパス。
アクションを使用する前に、リポジトリをチェックアウトする必要があります。
```
jobs:
  my_first_job:
    steps:
      - name: Check out repository
        uses: actions/checkout@v2
      - name: Use local my-action
        uses: ./.github/actions/my-action
```

#### 例：Docker Hubアクションの使用
`docker://{image}:{tag}`
Docker Hub https://hub.docker.com/ で公開されている Docker イメージです。
```
jobs:
  my_first_job:
    steps:
      - name: My first step
        uses: docker://alpine:3.8
```

#### 例：GitHub Packages コンテナレジストリの使用
`docker://{host}/{image}:{tag}`
GitHub Packages ContainerレジストリにあるDockerイメージ。
```
jobs:
  my_first_job:
    steps:
      - name: My first step
        uses: docker://ghcr.io/OWNER/IMAGE_NAME
```

#### 例：Dockerパブリックレジストリアクションの使用
`docker://{host}/{image}:{tag}`
パブリックレジストリにあるDockerイメージ。
この例では、gcr.ioのGoogle Container Registryを使用しています。
```
jobs:
  my_first_job:
    steps:
      - name: My first step
        uses: docker://gcr.io/cloud-builders/gradle
```

#### 例：ワークフローとは異なるプライベートリポジトリ内のアクションの使用
ワークフローは、プライベートリポジトリをチェックアウトし、アクションをローカルに参照する必要があります。
個人用アクセストークンを生成し、そのトークンを暗号化されたシークレットとして追加します。
詳細は、"Parsonal access tokenの作成  https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token "および "暗号化された秘密  https://docs.github.com/en/actions/security-guides/encrypted-secrets "を参照してください。
例の `PERSONAL_ACCESS_TOKEN` は、秘密の名前に置き換えてください。
```
jobs:
  my_first_job:
    steps:
      - name: Check out repository
        uses: actions/checkout@v2
        with:
          repository: octocat/my-private-repo
          ref: v1.0
          token: ${{ secrets.PERSONAL_ACCESS_TOKEN }}
          path: ./.github/actions/my-private-repo
      - name: Run my action
        uses: ./.github/actions/my-private-repo/my-action
```

[[ jobs.&lt;job_id&gt;.steps ]]へ戻る。