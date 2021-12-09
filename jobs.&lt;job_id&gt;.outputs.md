### jobs.<job_id>.outputs
あるジョブの出力の `map` です。
ジョブの出力は、このジョブに依存するすべてのダウンストリーム・ジョブで利用できます。
ジョブの依存関係の定義についての詳細は、[[jobs.<job_id>.needs]]  を参照してください。

ジョブの出力は文字列で、式を含むジョブの出力は各ジョブの最後にランナーで評価されます。
secretsを含む出力はランナー上で再編集され、GitHub Actionsには送信されません。

依存するジョブでジョブの出力を使用するには、`needs`コンテキストを使用できます。
詳細は、"Contexts https://docs.github.com/en/actions/learn-github-actions/contexts#needs-context "を参照してください。

### 例：
```
jobs:
  job1:
    runs-on: ubuntu-latest
    # Map a step output to a job output
    outputs:
      output1: ${{ steps.step1.outputs.test }}
      output2: ${{ steps.step2.outputs.test }}
    steps:
      - id: step1
        run: echo "::set-output name=test::hello"
      - id: step2
        run: echo "::set-output name=test::world"
  job2:
    runs-on: ubuntu-latest
    needs: job1
    steps:
      - run: echo ${{needs.job1.outputs.output1}} ${{needs.job1.outputs.output2}}
```


[[ on.workflow_call.outputs ]]へ戻る。
