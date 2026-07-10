macOS: Docker の代わりに apple/container を使う
===

[#308](https://github.com/hinoshiba/dockerfiles/issues/308) の調査メモです。

## apple/container とは

* https://github.com/apple/container
* Apple Silicon Mac上でLinuxコンテナを軽量VMとして動かすツール
* OCI互換で、Dockerfileをそのまま `container build` でビルドでき、標準レジストリからpull/runできる
* 要件: Apple Silicon 必須 (Intel Mac非対応)、macOS 26以降

## このMakefileでの対応

`Makefile` はコンテナエンジンのバイナリ名を `D` 変数 (`D=docker`) に切り出しており、
`build` / `start` / `test` / `attach` / `stop` / `clean` / `pull` / `allrm*` の各ターゲットは
`$(D)` 経由でコマンドを呼び出しています。

`apple/container` の CLI は `build` / `run` / `stop` / `exec` など docker と同名のサブコマンドを
提供しているため、`D=container` を指定するだけで、これらの基本ターゲットは動作する見込みです。

```bash
$ make target=python D=container
$ make target=python D=container stop
```

(過去バージョンでは `pull` / `clean` / `check_health` の一部コマンドが `D` を無視して
`docker` を直接呼んでいたため、`D=container` を指定してもそこだけ docker にフォールバックして
いた不整合があったため、あわせて修正しています)

## 未対応・既知の制限

* `target=claude` / `target=codex` (`claude-codex` イメージ) は非対応です。
  これらは `docker outside docker` 方式で `/var/run/docker.sock` を直接マウントして
  ホストのDockerデーモンを操作する作りになっており (`Makefile` の `RUN_AI` 定義)、
  `apple/container` はデーモンレスのアーキテクチャのため、同じ方式が使えません。
  対応するには、`container` 側のソケット/API仕様を調査した上で別途実装が必要です。
* `--mount type=bind,...` など一部オプションのフラグ互換性は未検証です。
  Apple Silicon実機での動作確認ができていないため、上記の基本ターゲット動作についても
  実機での検証が必要です。

## まとめ

Docker を全面的に置き換えるのではなく、`D` 変数によってエンジンを差し替え可能にすることで、
まずは `workbench` / `golang` / `rust` / `python` / `node` / `research` / `cvemaker` の各イメージを
`apple/container` で試せるようにしました。`claude-codex` 系の対応は別issueとして切り出すのが
良さそうです。
