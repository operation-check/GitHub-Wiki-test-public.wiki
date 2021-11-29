### jobs.<job_id>.strategy.max-parallel
`matrix` job戦略を使用する場合に、同時に実行できるジョブの最大数です。
デフォルトでは、GitHub がホストする仮想マシン上の利用可能なランナーに応じて、並行して実行するジョブの数を最大化します。
```
strategy:
  max-parallel: 2
```

[[ jobs.&lt;job_id&gt;.strategy ]]へ戻る。
