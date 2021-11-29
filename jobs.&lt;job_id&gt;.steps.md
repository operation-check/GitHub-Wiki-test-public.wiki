### jobs.<job_id>.steps
[[ jobs.<job_id>. ]]へ戻る。

ジョブには、ステップと呼ばれる一連のタスクが含まれています。
ステップは、コマンドを実行したり、セットアップタスクを実行したり、自分のリポジトリ、パブリックリポジトリ、Dockerレジストリで公開されているアクションを実行したりすることができます。
すべてのステップがアクションを実行するわけではありませんが、すべてのアクションはステップとして実行されます。
各ステップは、ランナー環境内の独自のプロセスで実行され、ワークスペースとファイルシステムにアクセスできます。ステップは独自のプロセスで実行されるため、環境変数の変更はステップ間で保存されません。
GitHub には、ジョブを設定して完了させるための組み込みステップが用意されています。

ワークフローの使用制限の範囲内であれば、ステップの数に制限はありません。
詳細については、GitHubがホストするランナーについては「使用制限と課金 https://docs.github.com/en/actions/learn-github-actions/usage-limits-billing-and-administration 」を、セルフホストするランナーの使用制限については「セルフホストするランナーについて https://docs.github.com/en/actions/hosting-your-own-runners/about-self-hosted-runners#usage-limits 」を参照してください。

#### 例：
```
name: Greeting from Mona

on: push

jobs:
  my-job:
    name: My Job
    runs-on: ubuntu-latest
    steps:
      - name: Print a greeting
        env:
          MY_VAR: Hi there! My name is
          FIRST_NAME: Mona
          MIDDLE_NAME: The
          LAST_NAME: Octocat
        run: |
          echo $MY_VAR $FIRST_NAME $MIDDLE_NAME $LAST_NAME.
```

#### jobs.<job_id>.steps[].
- [[ jobs.<job_id>.steps[].id ]]
- [[ jobs.<job_id>.steps[].if ]]
- [[ jobs.<job_id>.steps[].name ]]
- [[ jobs.<job_id>.steps[].uses ]]
- [[ jobs.<job_id>.steps[].run ]]
- [[ jobs.<job_id>.steps[].shell ]]
- [[ jobs.<job_id>.steps[].with ]]
- [[ jobs.<job_id>.steps[].with.args ]]
- [[ jobs.<job_id>.steps[].with.entrypoint ]]
- [[ jobs.<job_id>.steps[].env ]]
- [[ jobs.<job_id>.steps[].continue-on-error ]]
- [[ jobs.<job_id>.steps[].timeout-minutes ]]

[[ jobs.<job_id>. ]]へ戻る。