### on.workflow_call.
- [[ on.workflow_call.inputs ]]
-  on.workflow_call.inputs.<input_id>.type 

`on.workflow_call` キーワードに input が定義されている場合は必須です。
このパラメータの値は、入力のデータタイプを指定する文字列です。
これは、`boolean`、`number`、または`string`のいずれかでなければなりません。
- [[ on.workflow_call.outputs ]]
- [[ on.workflow_call.secrets ]]
-  on.workflow_call.secrets.<secret_id>

シークレットに関連付ける文字列識別子。
-  on.workflow_call.secrets.<secret_id>.required 

シークレットが必要かどうかを指定する`boolean`です。

[[ on ]]へ戻る。