### jobs.<job_id>.steps[*].id

ステップの一意の識別子です。
コンテキストでステップを参照する際に、このidを使用できます。
詳細は、"コンテキスト https://docs.github.com/en/actions/learn-github-actions/contexts  "を参照してください。


`steps コンテキスト`

steps コンテキストは、すでに実行中のジョブ内のステップに関する情報を含みます。
|コンテキスト名|種類|説明|
|---|---|---|
|steps |object|このコンテキストは、ジョブのステップごとに異なります。このコンテキストには、ジョブのあらゆるステップからアクセスできます。
|steps.<step id>.outputs |object|ステップに定義された出力のセット。 詳しい情報については、「GitHub Actions のメタデータ構文」を参照してください。
|steps.<step id>.conclusion |string |continue-on-errorが適用された後に完了したステップの結果。 success、failure、cancelled、skippedのいずれかの値をとります。 continue-on-errorのステップが失敗すると、outcomeはfailureになりますが、最終的なconclusionはsuccessになります。
|steps.<step id>.outcome |string |continue-on-errorが適用される前の完了したステップの結果。 success、failure、cancelled、skippedのいずれかの値をとります。 continue-on-errorのステップが失敗すると、outcomeはfailureになりますが、最終的なconclusionはsuccessになります。
|steps.<step id>.outputs.<output name> |string |特定の出力の値。

[[ jobs.&lt;job_id&gt;.steps ]]へ戻る。
