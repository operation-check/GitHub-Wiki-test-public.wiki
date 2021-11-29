### jobs.<job_id>.defaults
ジョブ内のすべてのステップに適用されるデフォルト設定のマップです。
ワークフロー全体のデフォルト設定を設定することもできます。詳しくは、" defaults  https://docs.github.com/en/actions/learn-github-actions/workflow-syntax-for-github-actions#defaults "を参照してください。

同じ名前で複数のデフォルト設定が定義されている場合、GitHub は最も具体的なデフォルト設定を使用します。
たとえば、ジョブで定義されたデフォルト設定は、ワークフローで定義された同じ名前のデフォルト設定を上書きします。

- [[ jobs.<job_id>.defaults.run ]]

[[ jobs.<job_id>. ]]へ戻る。