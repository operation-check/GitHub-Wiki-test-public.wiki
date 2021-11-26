### on.<push/ pull_request>.<branches/ tags>
`push`および`pull_request`イベントを使用すると、特定のブランチやタグに対してワークフローを実行するように設定することができます。
`pull_request` イベントでは、ベース上のブランチとタグのみが評価されます。
`tags`のみ、または`branches`のみを定義すると、未定義のGit refに影響を与えるイベントではワークフローは実行されません。

`branches`、`branches-ignore`、`tags`、`tags-ignore` キーワードは、`*`、`**`、`+`、`?`、`!`などの文字を使ったグロブ・パターンを受け入れ、複数のブランチやタグの名前にマッチします。
名前にこれらの文字が含まれていて、リテラルにマッチさせたい場合は、これらの特殊文字をそれぞれ`\`でエスケープする必要があります。
グロブパターンの詳細については、"Filter pattern cheat sheet.  https://docs.github.com/en/actions/learn-github-actions/workflow-syntax-for-github-actions#jobsjob_idpermissions "を参照してください。

#### 例：ブランチやタグを含む
`branches` や `tags` で定義したパターンは、Git ref の名前に対して評価されます。
たとえば、`branches` で `mona/octocat` というパターンを定義すると、`refs/heads/mona/octocat` という Git ref にマッチします。
また、`releases/**`というパターンは、`refs/heads/releases/10`というGit ref.にマッチします。
```
on:
  push:
    # Sequence of patterns matched against refs/heads
    branches:    
      # Push events on main branch
      - main
      # Push events to branches matching refs/heads/mona/octocat
      - 'mona/octocat'
      # Push events to branches matching refs/heads/releases/10
      - 'releases/**'
    # Sequence of patterns matched against refs/tags
    tags:        
      - v1             # Push events to v1 tag
      - v1.*           # Push events to v1.0, v1.1, and v1.9 tags
```

#### 例：ブランチやタグを無視する
`branches-ignore` パターンや `tags-ignore` パターンにマッチした場合、ワークフローは実行されません。
`branches-ignore` および `tags-ignore` で定義されたパターンは、Git ref の名前に対して評価されます。
たとえば、`branches` で `mona/octocat` というパターンを定義すると、`refs/heads/mona/octocat` という Git ref にマッチします。
ブランチで`releases/**-alpha`というパターンを定義すると、`refs/releases/beta/3-alpha`というGit refにマッチします。
```
on:
  push:
    # Sequence of patterns matched against refs/heads
    branches-ignore:
      # Do not push events to branches matching refs/heads/mona/octocat
      - 'mona/octocat'
      # Do not push events to branches matching refs/heads/releases/beta/3-alpha
      - 'releases/**-alpha'
    # Sequence of patterns matched against refs/tags
    tags-ignore:
      - v1.*           # Do not push events to tags v1.0, v1.1, and v1.9
```
ブランチやタグの除外
タグやブランチへのプッシュやプルリクエストでワークフローが実行されないようにするには、2種類のフィルターを使用します。

- `branches` or `branches-ignore` : ワークフロー内の同じイベントに`branches`と`branches-ignore`の両方のフィルターを使用することはできません。
ブランチをフィルタリングしてマッチするものを探したり、ブランチを除外する必要がある場合は、`branches`フィルタを使用してください。
ブランチ名のみを除外する必要がある場合は、`branches-ignore`フィルターを使用してください。

- `tags` or `tags-ignore` : ワークフロー内の同じイベントに tags と tags-ignore の両方のフィルターを使用することはできません。
正しく一致するタグをフィルタリングし、タグを除外する必要がある場合は、`tags` フィルタを使用します。
タグ名のみを除外する必要がある場合は、`tags-ignore`フィルターを使用します。


#### 例：ポジティブパターンとネガティブパターンの使い分け
`tags`や`branches`を除外するには、「`！`」文字を使います。
パターンを定義する順序は重要です。
- ネガティブなパターン（接頭辞が「`！`」）がポジティブなパターンの後にマッチすると、そのGit Refは除外されます。
- 否定的なパターンの後に肯定的なパターンを指定すると、そのGit Refを再び含めます。

以下のワークフローは、`release/10` や `releases/beta/kona`へのプッシュの際に実行されます。しかし、`release/10-alpha` や `releases/beta/3-alpha` では実行されません。`!release/**-alpha` は、正のパターンに従います。
```
on:
  push:
    branches:    
      - 'releases/**'
      - '!releases/**-alpha'
```

- [[ on.<push/ pull_request>. ]]

[[ on. ]]へ戻る。