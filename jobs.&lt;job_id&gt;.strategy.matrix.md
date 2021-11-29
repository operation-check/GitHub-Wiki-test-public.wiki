### jobs.<job_id>.strategy.matrix
異なるジョブ構成のマトリックスを定義することができます。
マトリックスを使用すると、1つのジョブ定義で変数の置換を行い、複数のジョブを作成することができます。
例えば、マトリックスを使って、サポートされている複数のバージョンのプログラミング言語、オペレーティング・システム、ツール用のジョブを作成することができます。
マトリックスは、ジョブの構成を再利用し、構成したマトリックスごとにジョブを作成します。

ジョブマトリックスは、ワークフローの実行ごとに最大256個のジョブを生成できます。
この制限は、セルフホスト型のランナにも適用されます。

`matrix`で定義した各オプションには、キーと値があります。
定義したキーはマトリックス・コンテキストのプロパティとなり、ワークフロー・ファイルの他の領域でプロパティを参照することができます。
例えば、オペレーティングシステムの配列を含むキー`os`を定義した場合、`matrix.os`プロパティを`run-on`キーワードの値として使用して、各オペレーティングシステム用のジョブを作成することができます。
詳細は、"コンテキスト "を参照してください。

マトリックスを定義する順序は重要です。
最初に定義したオプションが、ワークフローで最初に実行されるジョブになります。

### 例：複数のバージョンのNode.jsを動かす
設定オプションに配列を指定することで、マトリックスを指定することができます。
例えば、ランナがNode.jsのバージョン10、12、14をサポートしている場合、マトリックスにそれらのバージョンの配列を指定することができます。

この例では、nodeキーに3つのNode.jsバージョンの配列を設定することで、3つのジョブのマトリックスを作成しています。
マトリックスを使用するために、この例では matrix.node コンテキスト・プロパティを setup-node アクションの入力パラメータ node-version の値として設定しています。
その結果、3つのジョブがそれぞれ異なるNode.jsのバージョンを使用して実行されます。
```
strategy:
  matrix:
    node: [10, 12, 14]
steps:
  # Configures the node version used on GitHub-hosted runners
  - uses: actions/setup-node@v2
    with:
      # The Node.js version to configure
      node-version: ${{ matrix.node }}
```
`setup-node`アクションは、GitHubがホストするランナーを使用する際に、Node.jsのバージョンを設定する推奨される方法です。
詳細については、setup-nodeアクション https://github.com/actions/setup-node を参照してください。

例 複数のオペレーティング・システムでの実行
マトリックスを作成して、複数のランナーのオペレーティングシステムでワークフローを実行することができます。また、複数のマトリックス構成を指定することもできます。
この例では、6つのジョブのマトリックスを作成します。

2.`os`配列で指定された2つのオペレーティングシステム
3.`node`配列で指定された3つのNode.jsバージョン
オペレーティングシステムのマトリックスを定義する際には、定義した `matrix.os` コンテキストプロパティに `runs-on` の値を設定する必要があります。
```
runs-on: ${{ matrix.os }}
strategy:
  matrix:
    os: [ubuntu-18.04, ubuntu-20.04]
    node: [10, 12, 14]
steps:
  - uses: actions/setup-node@v2
    with:
      node-version: ${{ matrix.node }}
```
GitHubがホストするランナーでサポートされている設定オプションについては、"Virtual environments for GitHub-hosted runners  https://docs.github.com/en/actions/using-github-hosted-runners/about-github-hosted-runners "を参照してください。

#### 例：コンビネーションに付加価値をつける
すでに存在しているビルドマトリックスのジョブに、追加の設定オプションを追加することができます。
例えば、`windows-latest`と`node`のバージョン8を使用するジョブの実行時に、特定のバージョンの`npm`を使用したい場合、`include`を使用してその追加オプションを指定することができます。
```
runs-on: ${{ matrix.os }}
strategy:
  matrix:
    os: [macos-latest, windows-latest, ubuntu-18.04]
    node: [8, 10, 12, 14]
    include:
      # includes a new variable of npm with a value of 6
      # for the matrix leg matching the os and version
      - os: windows-latest
        node: 8
        npm: 6
```

#### 例：新しい組み合わせを含む
ビルドマトリックスに新しいジョブを追加するために`include`を使用することができます。
一致しない`include`の設定はすべてマトリックスに追加されます。
例えば、複数のOSで構築するために`node`バージョン14を使用したいが、Ubuntu上でnodeバージョン15を使用する実験的なジョブを1つ追加したい場合、`include`を使用して追加ジョブを指定することができます。
```
runs-on: ${{ matrix.os }}
strategy:
  matrix:
    node: [14]
    os: [macos-latest, windows-latest, ubuntu-18.04]
    include:
      - node: 15
        os: ubuntu-18.04
        experimental: true
```

### 例：マトリックスから構成を除外する
ビルドマトリックスで定義された特定の構成を、`exclude`オプションを使って削除することができます。
`exclude` を使用すると、ビルドマトリックスで定義されたジョブが削除されます。
ジョブの数は、提供したアレイに含まれるオペレーティングシステム（`OS`）の数のクロスプロダクトから、減算（`exclude`）を引いたものになります。
```
runs-on: ${{ matrix.os }}
strategy:
  matrix:
    os: [macos-latest, windows-latest, ubuntu-18.04]
    node: [8, 10, 12, 14]
    exclude:
      # excludes node 8 on macOS
      - os: macos-latest
        node: 8
```

##### マトリックスでの環境変数の使用
`include` keyを使って、テストの組み合わせごとにカスタム環境変数を追加することができます。
このカスタム環境変数は、後のステップで参照することができます。

この例では、`node-versin` のマトリックスエントリは、`site` および`datacenter`の環境変数にそれぞれ異なる値を使用するように設定されています。
`Echo site details`ステップでは、`env: ${{ matrix.env }}`を使用してカスタム変数を参照しています。
```
name: Node.js CI
on: [push]
jobs:
  build:
    runs-on: ubuntu-latest
    strategy:
      matrix:
       include:
         - node-version: 10.x
           site: "prod"
           datacenter: "site-a"
         - node-version: 12.x
           site: "dev"
           datacenter: "site-b"
    steps:
      - name: Echo site details
        env:
          SITE: ${{ matrix.site }}
          DATACENTER: ${{ matrix.datacenter }}
        run: echo $SITE $DATACENTER
```

[[ jobs.&lt;job_id&gt;.strategy ]]へ戻る。