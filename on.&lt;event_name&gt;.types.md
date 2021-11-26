### on.<event_name>.types
ワークフロー実行のトリガーとなるアクティビティの種類を選択します。
ほとんどのGitHubイベントは、複数の種類のアクティビティによってトリガーされます。
たとえば、リリースリソースのイベントは、リリースが `published`, `unpublished`, `created`, `edited`, `deleted`, または `prereleased` されたときにトリガーされます。
`types` キーワードを使用すると、ワークフローの実行原因となるアクティビティを絞り込むことができます。
1つのアクティビティ type のみが Webhook イベントをトリガーする場合、`types` キーワードは不要です。

イベント `types` の配列を使用できます。
各イベントとそのアクティビティタイプの詳細については、"ワークフローのトリガーとなるイベント https://docs.github.com/en/actions/learn-github-actions/events-that-trigger-workflows#webhook-events  "を参照してください。

#### 例：たとえば、ブランチ保護ルールが`created`または `deleted`されたときにワークフローを実行することができます。
```
on:
  branch_protection_rule:
    types: [created,delated]
```

[[ on. ]]へ戻る。