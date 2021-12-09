### on.workflow_call.secrets
呼び出されたワークフローで使用できるシークレットのマップです。
呼び出されたワークフロー内では、コンテキストを使用してシークレットを参照することができます。`secrets`
呼び出されたワークフローで指定されていないシークレットを呼び出し側ワークフローが渡すと、エラーになります。

### 例：
```
on:
  workflow_call:
    secrets:
      access-token:
        description: 'A token passed from the caller workflow'
        required: false
  
jobs:
  pass-secret-to-action:
    runs-on: ubuntu-latest

    steps:  
      - name: Pass the received secret to an action
        uses: ./.github/actions/my-action@v1
        with:
          token: ${{ secrets.access-token }}
```

[[ on.workflow_call. ]]へ戻る。