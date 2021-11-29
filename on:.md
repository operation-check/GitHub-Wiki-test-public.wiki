#### on:
ワークフローのトリガーとなるGitHubイベントの名前です。
単一のイベント文字列(string)、イベントの配列(array)、イベントタイプの配列、またはワークフローをスケジュールしたり、ワークフローの実行を特定のファイル、タグ、またはブランチの変更に限定したりするイベント設定マップを指定できます。
利用可能なイベントの一覧については、"ワークフローをトリガーするイベント https://learnxinyminutes.com/docs/yaml/ "を参照してください。

### on の使用例
#### push
```
name:
# Triggered when code is pushed to any branch in a repository
on: push
```

#### push & pull_request
```
name:
# Triggers the workflow on push or pull request events
on: [push,pull_request]
```

#### アクティビティの種類や構成に応じた複数のイベントの使用
イベントのアクティビティタイプや構成を指定する必要がある場合は、各イベントを個別に構成する必要があります。
設定のないイベントも含め、すべてのイベントにコロン（：）を付ける必要があります。
```
name:
on:
  # Trigger the workflow on push & pull_request,
  # but only for the main branch
  push:
    branchs:
      - main
  pull_request:
    branchs:
      - main
  # Also trigger on page_build, as well as erelease created events
  page_build:
  release:
    types: # This configuration dose not affect the page_build event above
      - created
```

- [[ on. ]]
- [[ on.<event_name>.types ]]
- [[ on.<push/ pull_request> ]]
- [[ on.workflow_call. ]]
- [[ on.workflow_dispatch.inputs ]]
- [[ on.schedule ]]

[[ ymlの記述ルール ]]へ戻る。