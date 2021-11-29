### jobs.<job_id>.steps[*].shell

|サポートされているプラットフォーム|shell Parameters|説明|内部で実行されるコマンド|
|---|---|---|---|
|すべて|bash|非Windowsプラットフォームのデフォルトシェルで、shへのフォールバックがあります。 Windowsでbashシェルを指定すると、Windows用Gitに含まれるbashシェルが使用されます。|bash --noprofile --norc -eo pipefail {0}
|すべて|pwsh|PowerShell Coreです。 GitHubはスクリプト名に拡張子.ps1を追加します。|pwsh -command ". '{0}'"
|すべて|python|	Pythonのコマンドを実行します。|	python {0}
|Linux / macOS|sh|非Windowsプラットフォームにおいてシェルが提供されておらず、パス上でbashが見つからなかった場合のフォールバック動作です。|%sh -e {0}
|Windows|cmd|GitHubはスクリプト名に拡張子.cmdを追加し、{0}を置き換えます。|%ComSpec% /D /E:ON /V:OFF /S /C "CALL "{0}"".
|Windows|pwsh|れはWindowsで使われるデフォルトのシェルです。 PowerShell Coreです。 GitHubはスクリプト名に拡張子.ps1を追加します。 セルフホストのWindowsランナーにPowerShell Coreがインストールされていない場合、その代わりにPowerShell Desktopが使われます。|pwsh -command ". '{0}'".
|Windows|powershell|PowerShell Desktop. GitHubはスクリプト名に拡張子.ps1を追加します。|	powershell -command ". '{0}'".

#### 例：bashによるスクリプトの実行
```
steps:
  - name: Display the path
    run: echo $PATH
    shell: bash
```


#### 例：Windowsのcmdを使ったスクリプトの実行
```
steps:
  - name: Display the path
    run: echo %PATH%
    shell: cmd
```

#### 例：PowerShell Coreを使ったスクリプトの実行
```
steps:
  - name: Display the path
    run: echo ${env:PATH}
    shell: pwsh
```

### 例：PowerShell Desktopを使用してスクリプトを実行
```
steps:
  - name: Display the path
    run: echo ${env:PATH}
    shell: powershell
```

#### 例：pythonスクリプトの実行
```
steps:
  - name: Display the path
    run: |
      import os
      print(os.environ['PATH'])
    shell: python
```

##### カスタムシェル
`shell`の値をテンプレート文字列に設定するには、`command [...options] {0} [...more_options]` とします。
GitHub は、文字列の最初のホワイトスペースで区切られた単語をコマンドと解釈し、`{0}` に一時的なスクリプトのファイル名を挿入します。

#### 例：
```
steps:
  - name: Display the environment variables and their values
    run: |
      print %ENV
    shell: perl {0}
```
使用するコマンド（この例ではperl）は、ランナーにインストールされている必要があります。
GitHubがホストするランナに含まれるソフトウェアについては、"Specification for GitHub-hosted runners  https://docs.github.com/en/actions/using-github-hosted-runners/about-github-hosted-runners#supported-software "をご覧ください。

#### 終了コードとエラーアクションの設定
組み込みのシェルキーワードについては、GitHub がホストするランナーで実行される以下のデフォルトを提供しています。
シェルスクリプトを実行する際には、これらのガイドラインを使用する必要があります。

- `bash` / `sh`
  - `set -eo pipefail`を使ったフェイルファーストの動作です。bashおよびビルトインシェルのデフォルトです。
また、Windows 以外のプラットフォームでは、オプションを指定しない場合のデフォルトでもあります。
  - シェルのオプションにテンプレート文字列を指定することで、フェイルファストを無効にして完全に制御することができます。
たとえば、`bash {0}`のように。
  - sh 系のシェルは、スクリプト内で最後に実行されたコマンドの終了コードで終了しますが、これはアクションのデフォルトの動作でもあります。
ランナーはこの終了コードに基づいて、ステップの状態を失敗／成功として報告します。

- `powershell` / `pwsh`
  - 可能な限りフェイルファーストな動作をする。
pwshやpowershellの組み込みシェルでは、スクリプトの内容に`$ErrorActionPreference = 'stop'`を前置します。
  - `if ((Test-Path -LiteralPath variable:\LASTEXITCODE)) { exit $LASTEXITCODE }`をpowershellスクリプトに追加して、アクションステータスにスクリプトの最後の終了コードを反映させます。
  - `pwsh -File {0}`や`powershell -Command "& '{0}'"` のように、必要に応じてカスタムシェルオプションを提供することで、ユーザーはいつでもビルトインシェルを使用しないことができます。

- `cmd`
  - 各エラーコードをチェックしてそれに応じて応答するようにスクリプトを書く以外に、フェイルファーストの動作を完全に選択する方法はないようです。
実際には、この動作をデフォルトで提供することはできませんので、この動作をスクリプトに記述する必要があります。
  - `cmd.exe`は、最後に実行したプログラムのエラーレベルで終了し、エラーコードをランナーに返します。
この動作は、以前の`sh`および`pwsh`のデフォルトの動作と内部的に一致しており、`cmd.exe`のデフォルトであるため、この動作はそのまま残ります。

[[ jobs.&lt;job_id&gt;.steps ]] へ戻る。
