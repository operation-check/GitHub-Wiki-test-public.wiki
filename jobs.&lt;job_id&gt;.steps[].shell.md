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


#### Windowsのcmdを使ったスクリプトの実行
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

[[ jobs.&lt;job_id&gt;.steps ]] へ戻る。
