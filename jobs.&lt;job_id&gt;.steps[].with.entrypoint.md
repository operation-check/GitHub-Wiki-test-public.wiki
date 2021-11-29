### jobs.<job_id>.steps[*].with.entrypoint
`Dockerfile`内のDocker `ENTRYPOINT`をオーバーライドするか、まだ指定されていない場合は設定します。
Docker `ENTRYPOINT`命令にはshellとexecの形式がありますが、`entrypoint`キーワードは、実行する実行ファイルを定義する単一の文字列のみを受け入れます。

#### 例：
```
steps:
  - name: Run a custom command
    uses: octo-org/action-name@main
    with:
      entrypoint: /a/different/executable
```
`entrypoint`キーワードは、Dockerコンテナアクションでの使用を想定していますが、入力を定義しないJavaScriptアクションでも使用することができます。

[[ jobs.&lt;job_id&gt;.steps ]]へ戻る。