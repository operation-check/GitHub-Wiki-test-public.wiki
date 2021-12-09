### on.workflow_call.inputs
`workflow_call` キーワードを使用する際には、オプションとして、呼び出し元のワー クフローから呼び出し先のワークフローに渡される入力を指定することができます。
`workflow_call` キーワードの詳細については、"ワークフローをトリガするイベント https://docs.github.com/en/actions/learn-github-actions/events-that-trigger-workflows#workflow-reuse-events  "を参照してください。

`on.workflow_call.inputs` では、利用可能な標準的な入力パラメータに加えて、`type` パラメータが必要です。
詳細は、「`on.workflow_call.inputs.<input_id>.type` https://docs.github.com/en/actions/learn-github-actions/workflow-syntax-for-github-actions#onworkflow_callinputsinput_idtype 」を参照してください。

`デフォルト・パラメータ`が設定されていない場合、入力のデフォルト値は、真偽値の場合は「"false"」、数値の場合は「"0"」、文字列の場合は「`""`」となります。

呼び出されたワークフロー内では、`inputs` コンテキストを使用して入力を参照することができます。

呼び出されたワークフローで、指定されていない入力を渡すと、エラーになります。

### 例：
```
on:
  workflow_call:
    inputs:
      username:
        description: 'A username passed from the caller workflow'
        default: 'john-doe'
        required: false
        type: string
  
jobs:
  print-username:
    runs-on: ubuntu-latest

    steps:
      - name: Print the input name to STDOUT
        run: echo The username is ${{ inputs.username }}
```
詳しくは、"ワークフローの再利用 https://docs.github.com/en/actions/learn-github-actions/reusing-workflows "をご覧ください。

[[ on.workflow_call. ]]へ戻る。