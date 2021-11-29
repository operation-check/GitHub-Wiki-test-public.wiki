### jobs.<job_id>.steps[*].name
GitHubで表示するステップの名前。

#### jobs.<job_id>.steps[*].name の使用例
```
name: jobs.<job_id>.steps[*].name

on: push

jobs:
  job1:
    name: Job no name
    runs-on: ubuntu-latest
    steps:
      - name: step name

      .....
```

[[ jobs.&lt;job_id&gt;.steps ]]へ戻る。