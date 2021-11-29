### jobs.<job_id>.name
GitHub Action内でJobとして表示されます。
GitHub Actionでは１つ或いは複数のJobでworkflowが実行されます。

#### 記述例：jobs.<job_id>.nameの記述例を以下に示します。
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
    name: job2
    runs-on: ubuntu-latest
    steps:
      - run: echo job2 run
```
job1とjob2 が GitHub Action内でどのように表示されるかを以下に示します。

<img width="250" alt="004" src="https://user-images.githubusercontent.com/85093305/143795491-f0ea8266-08d5-426b-9cb2-fa55ebda568e.PNG">

[[ jobs.&lt;job_id&gt;. ]]へ戻る。