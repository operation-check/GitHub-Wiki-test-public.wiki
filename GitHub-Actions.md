GitHub Actionに関する情報を纏めています。

### GitHub Action
GitHub Actionは GithubのCI/CDツールで、１つまたは複数のJobから構成されるworlflowを指します。
jobの例としては`build`, `test`, `package`, `release`, `deploy`などがあります。
このWorkflowは、cronでスケジュールされるか、事前に決めたイベントが生じたときに動作します。

workflowはrepository内の `.GitHub/workflows`ディレクトリに配置された `.yml`の記述をもとに動作します。
- [[ ymlの記述ルール ]]

[[ Home ]]へ戻る。