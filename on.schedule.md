### on.schedule
POSIX cron構文 https://pubs.opengroup.org/onlinepubs/9699919799/utilities/crontab.html#tag_20_25_07 を使って、特定のUTC時間にワークフローを実行するようにスケジュールすることができます。スケジュールされたワークフローは、デフォルトブランチまたはベースブランチの最新のコミットで実行されます。
スケジュールされたワークフローを実行できる最短の間隔は、5分に1回です。

#### 例：この例では、毎日 UTC の 5:30 と 17:30 にワークフローを起動します。
```
on:
  schedule:
    # * is a special character in YAML so you have to quote this string
    - cron:  '30 5,17 * * *'
```
cron構文の詳細については、"ワークフローのトリガーとなるイベント https://docs.github.com/en/actions/learn-github-actions/events-that-trigger-workflows#scheduled-events  "を参照してください。

[[ on. ]]へ戻る。