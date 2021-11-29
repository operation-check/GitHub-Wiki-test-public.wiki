### jobs.<job_id>.steps[*].run
オペレーティングシステムのシェルを使ってコマンドラインプログラムを実行します。
`名前を指定しない場合は、ステップ名はデフォルトで run コマンドで指定されたテキスト`になります。

デフォルトでは、コマンドは非ログインシェルを使って実行されます。
別のシェルを選択して、コマンドの実行に使用するシェルをカスタマイズすることができます。
詳細については jobsを参照してください。 [[<job_id>.steps[*].shell]]を参照してください。

各 run キーワードは、runner 環境で新しいプロセスとシェルを表します。
複数行のコマンドを指定した場合、各行は同じシェルで実行されます。
たとえば、以下のようになります。

- 単一行のコマンドです。
```
- name: Install Dependencies
  run: npm install
```

- 複数行のコマンド
```
- name: Clean install dependencies and build
  run: |
    npm ci
    npm run build
```

- working-directory キーワードを使用すると、コマンドを実行する作業ディレクトリを指定できます。
```
- name: Clean temp directory
  run: rm -rf *
  working-directory: ./temp
```














[[ jobs.&lt;job_id&gt;.steps ]]へ戻る。