### on.workflow_call.outputs
呼び出されたワークフローの出力のマップ。
呼び出されたワークフローの出力は、呼び出されたワークフローのすべての下流のジョブで利用可能です。
各出力は、識別子、オプションの `description` 、および `value` を持ちます。
`value`には、呼び出されたワークフロー内のジョブからの出力の値を設定する必要があります。

以下の例では、この再利用可能なワークフローに2つの出力が定義されています。`workflow_output1`と `workflow_output2`です。
これらは`job_output1`と`job_output2`という出力にマッピングされており、どちらも`my_job`というジョブからの出力です。


### 例：
```
on:
  workflow_call:
    # Map the workflow outputs to job outputs
    outputs:
      workflow_output1:
        description: "The first job output"
        value: ${{ jobs.my_job.outputs.job_output1 }}
      workflow_output2:
        description: "The second job output"
        value: ${{ jobs.my_job.outputs.job_output2 }}
```
ジョブの出力を参照する方法については、[[jobs.<job_id>.outputs]]  を参照してください。
詳細は、"ワークフローの再利用 https://docs.github.com/en/actions/learn-github-actions/workflow-syntax-for-github-actions#onworkflow_callinputsinput_idtype "を参照してください。

[[ on.workflow_call. ]]へ戻る。