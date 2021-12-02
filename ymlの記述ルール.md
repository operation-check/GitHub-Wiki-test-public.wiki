### .ymlの記述ルール
GitHub Actionでの.ymlはワークフローの名前とトリガーとなるGitHubイベントから記述が始まります。
.ymlはMarkDown記法で記述する必要があります。


- [[ name ]]:　      ワークフローの名前
- [[ on ]]:　        ワークフローのトリガーとなるGitHubイベントの名前
- [[ permissions ]]  ワークフローの権限設定を明示的にするための設定
- [[ env ]]　        ワークフロー内で使用する環境変数の設定
- [[ defaults ]]　   ワークフロー内で適用されるデフォルトの設定
- [[ concurrency ]]　ワークフロー内で同時に実行を行うjobの設定
- [[ jobs ]]　       ワークフローの実行部分の設定

※一般的なMarkDownの表記については" Markdown記法 https://www.markdown.jp/syntax/ "を参照してください。
- [[MarkDown記法]]　MarkDown記述ルール

[[ GitHub Actions ]]へ戻る。