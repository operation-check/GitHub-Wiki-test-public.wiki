### on.workflow_dispatch.inputs
#### 例：`workflow_dispatch`イベントを使用する場合、オプションでワークフローに渡される入力を指定することができます。
```
on: 
  workflow_dispatch:
    inputs:
      logLevel:
        description: 'Log level'     
        required: true
        default: 'warning' 
      tags:
        description: 'Test scenario tags'
        required: false 
```
トリガーされたワークフローは、`github.event.inputs` コンテキストで入力を受け取ります。
詳細については、"Contexts. https://docs.github.com/en/actions/learn-github-actions/contexts#github-context " を参照してください。

[[ on. ]]へ戻る。