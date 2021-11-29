### jobs.<job_id>.steps[*].with.args
Dockerコンテナの入力を定義する文字列です。
GitHub は、コンテナの起動時にこの args をコンテナの ENTRYPOINT に渡します。
このパラメータでは、文字列の配列はサポートしていません。
### 例：
```
steps:
  - name: Explain why this job ran
    uses: octo-org/action-name@main
    with:
      entrypoint: /bin/echo
      args: The ${{ github.event_name }} event triggered this step.
```

args は、`Dockerfile` の `CMD` 命令の代わりに使用されます。
`Dockerfile`で`CMD`を使用する場合は、優先順位の高い順にガイドラインを使用してください。

①.必要な引数をアクションのREADMEに記述し、`CMD`命令からは省略する。

②.`引数(args)`を指定せずにアクションを使用できるデフォルトを使用する。

③.アクションが `--help` フラグなどを公開している場合は、それをデフォルトとして使用し、アクションを自己文書化します。

[[ jobs.&lt;job_id&gt;.steps ]]へ戻る。