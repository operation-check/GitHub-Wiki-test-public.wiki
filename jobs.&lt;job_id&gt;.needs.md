### jobs.<job_id>.needs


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