#### on:
ワークフローのトリガーとなるGitHubイベントの名前です。
単一のイベント文字列(string)、イベントの配列(array)、イベントタイプの配列、またはワークフローをスケジュールしたり、ワークフローの実行を特定のファイル、タグ、またはブランチの変更に限定したりするイベント設定マップを指定できます。
利用可能なイベントの一覧については、"ワークフローをトリガーするイベント https://learnxinyminutes.com/docs/yaml/ "を参照してください。

### on の使用例
```
name:
on: push
```
```
name:
on: [push,pull_request]
```

- [[ on. ]]
- [[ permissions ]]
- [[ env ]]
- [[ defaults ]]
- [[ concurrency ]]
- [[ jobs ]]

[[ home ]]へ戻る。