### jobs.<job_id>.runs-on
必要です。ジョブを実行するマシンの種類です。
マシンは、GitHubがホストするランナでも、自分でホストするランナでも構いません。
runs-on は、単一の文字列または文字列の配列として指定できます。

### GitHubがホストするランナ

GitHub がホストするランナーを使うと、各ジョブは runs-on で指定した仮想環境の新しいインスタンスで実行されます。

利用可能なGitHub-hostedランナーの種類は以下のとおりです。

仮想環境|YAML workflow|備考|
---|---|---|
Windows Server 2022|windows-2022|windows-latestラベルは現在、Windows Server 2019のランナーイメージを使用しています。
Windows Server 2019|windows-latest or windows-2019
Windows Server 2016[deprecated]|windows-2016|Windows 2019またはWindows 2022に移行してください。詳細については、ブログ記事を参照してください。
Ubuntu 20.04|ubuntu-latest or ubuntu-20.04
Ubuntu 18.04|ubuntu-18.04
macOS Big Sur 11|macos-11|macos-latestラベルでは、現在macOS 10.15のランナーイメージを使用しています。
macOS Catalina 10.15|macos-latest or macos-10.15

注：ベータ版および非推奨版のイメージは、「現状のまま」、「すべての誤りとともに」、「利用可能な状態で」提供され、サービスレベルアグリーメントおよび保証の対象外となります。
ベータ版イメージは、カスタマーサポートの対象外となる場合があります。
詳細については、"GitHubがホストするランナーのための仮想環境 "を参照してください。

### 例：
```
  runs-on: ubuntu-latest
```
詳細については、"GitHubがホストするランナーのための仮想環境 https://docs.github.com/en/enterprise-cloud@latest/actions/using-github-hosted-runners/about-github-hosted-runners "を参照してください。


### セルフホスト型ランナ

ジョブに自ホスト型ランナを指定するには、ワークフローファイルに自ホスト型ランナのラベルを使って `runs-on` を設定します。

すべての自ホスト型ランナは `self-hosted` というラベルを持っています。
このラベルのみを使用すると、任意の自ホスト型ランナが選択されます。
オペレーティングシステムやアーキテクチャなどの特定の条件を満たすランナーを選択するには、`self-hosted`で始まり（これは最初に記載しなければなりません）、必要に応じて追加のラベルを含むラベルの配列を指定することをお勧めします。
ラベルの配列を指定すると、ジョブは指定したすべてのラベルを持つランナでキューに入れられます。

self-hosted` ラベルは必須ではありませんが、self-hosted ランナーを使用する際には、現在または将来の GitHub-hosted ランナーをジョブが意図せずに指定してしまわないように、ラベルを指定することを強くお勧めします。

### 例：
```
  runs-on: [self-hosted, linux]
```

詳細については、"About self-hosted runners https://docs.github.com/en/enterprise-cloud@latest/actions/hosting-your-own-runners/about-self-hosted-runners " および "Using self-hosted runners in a workflow https://docs.github.com/en/enterprise-cloud@latest/actions/hosting-your-own-runners/using-self-hosted-runners-in-a-workflow " を参照してください。

[[ jobs.&lt;job_id&gt;. ]]へ戻る。