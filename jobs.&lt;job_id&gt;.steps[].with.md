### jobs.<job_id>.steps[*].with
アクションで定義された入力パラメータの`map`です。各入力パラメーターは、キーと値のペアです。
入力パラメータは、環境変数として設定されます。
変数の先頭には`INPUT_`が付けられ、大文字に変換されます。

#### 例：
`hello_world`アクションで定義された3つの入力パラメータ（`first_name`、`middle_name`、`last_name`）を定義します。
これらの入力変数は、環境変数`INPUT_FIRST_NAME`、`INPUT_MIDDLE_NAME`、`INPUT_LAST_NAME`としてhello-worldアクションからアクセス可能になります。
```
jobs:
  my_first_job:
    steps:
      - name: My first step
        uses: actions/hello_world@main
        with:
          first_name: Mona
          middle_name: The
          last_name: Octocat      
```

[[ jobs.&lt;job_id&gt;.steps ]]へ戻る。