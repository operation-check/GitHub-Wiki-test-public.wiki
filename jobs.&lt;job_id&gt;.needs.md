### jobs.<job_id>.needs
このジョブが実行される前に正常に終了しなければならないジョブを特定します。
文字列または文字列の配列を指定します。
ジョブが失敗した場合、そのジョブを必要とするすべてのジョブはジョブを続行させる条件式を使用していない限りスキップされます。



```
name: GitHub wiki 

on:
  push:
    branches:
      - main

jobs:
  job1:
    name: job1
    runs-on: ubuntu-latest
    steps:
      - run: echo job1 run

  job2:
    needs: job1
    name: job2
    runs-on: ubuntu-latest
    steps:
      - run: echo job2 run
```

[[ jobs.&lt;job_id&gt;. ]]へ戻る。