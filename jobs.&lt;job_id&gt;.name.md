### jobs.<job_id>.name
GitHub Action内でJobとして表示されます。
GitHub Actionでは１つ或いは複数のJobでworkflowが実行されます。

記述例：jobs.<job_id>.nameの使用例を以下に示します。
```
on:
  push:
    branches:
      - master
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    .....


  deploy:
    runs-on: ubuntu-latest
    needs: build
    .....

```
buileとdeployのJobがGitHub Action内でどのように表示されるかを以下に示します。

<img width="600" alt="003" src="https://user-images.githubusercontent.com/85093305/143792676-d4968917-dc19-4b0f-bed9-b1adc99a3fb4.PNG">

[[ jobs.&lt;job_id&gt;. ]]へ戻る。