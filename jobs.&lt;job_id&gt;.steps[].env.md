### jobs.<job_id>.steps[*].env
ランナー環境で使用するステップの環境変数を設定します。
また、ワークフロー全体またはジョブに対して環境変数を設定することもできます。
詳細は、env https://docs.github.com/en/actions/learn-github-actions/workflow-syntax-for-github-actions#env および [[jobs.<job_id>.env]] を参照してください。

同じ名前で複数の環境変数が定義されている場合、GitHubは最も具体的な環境変数を使用します。
たとえば、ステップで定義された環境変数は、そのステップが実行されている間、同じ名前のジョブやワークフローの変数を上書きします。
ジョブ用に定義された環境変数は、そのジョブが実行されている間は同じ名前のワークフロー変数を上書きします。

パブリックアクションでは、READMEファイルに期待される環境変数を指定することができます。
環境変数にシークレットを設定する場合は、`secrets` コンテキストを使用してシークレットを設定する必要があります。
詳細は、"環境変数の使用  https://docs.github.com/en/actions/learn-github-actions/environment-variables "および "コンテキスト  https://docs.github.com/en/actions/learn-github-actions/contexts "を参照してください。

#### 例：
```
steps:
  - name: My first action
    env:
      GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
      FIRST_NAME: Mona
      LAST_NAME: Octocat
```

[[ jobs.&lt;job_id&gt;.steps ]]へ戻る。

