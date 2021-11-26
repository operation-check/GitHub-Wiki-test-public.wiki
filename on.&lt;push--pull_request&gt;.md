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

[[ on. ]]へ戻る。