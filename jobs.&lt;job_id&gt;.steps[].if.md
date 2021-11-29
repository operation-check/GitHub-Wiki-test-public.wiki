### jobs.<job_id>.steps[*].if
if条件を使って、ある条件が満たされない限り、ステップが実行されないようにすることができます。
条件式の作成には、サポートされている任意のコンテキストと式を使うことができます。

 `if` 条件に式を使う場合は、式の構文 (`${{ }}`) を省略することができます。なぜなら、GitHub は `if` 条件を式として自動的に評価するからです。
詳しくは、"Expressions. https://docs.github.com/en/actions/learn-github-actions/expressions " を参照ください。

#### 例：コンテクストの利用
このステップは、イベントタイプがpull_requestで、イベントアクションがunassignedの場合にのみ実行されます。
```
steps:
 - name: My first step
   if: ${{ github.event_name == 'pull_request' && github.event.action == 'unassigned' }}
   run: echo This event is a pull request that had an assignee removed.
```

#### 例：ステータスチェック機能の使用
`my backup`ステップは、ジョブの前のステップが失敗したときにのみ実行されます。
詳細は、"Expressions. https://docs.github.com/en/actions/learn-github-actions/expressions "を参照してください。
```
steps:
  - name: My first step
    uses: octo-org/action-name@main
  - name: My backup step
    if: ${{ failure() }}
    uses: actions/heroku@1.0.0
```

[[ jobs.&lt;job_id&gt;.steps ]]へ戻る。