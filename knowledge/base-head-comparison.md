# 修正前後のコードで同じテスト・ベンチを比べる

追加テストが修正前に失敗することや、ベンチの修正前後の差を示すときは、修正前のファイルに一時的に戻して同じコマンドを実行する。

- 戻す・復元するときは対象ファイルの mtime を必ず新しくする。`tar x` や `cp -p` は元の mtime を復元するため、cargo は「変更なし」と判断し、直前に build した側のバイナリをそのまま使う。復元後に `git diff --name-only | xargs touch` してから再 build する。vitest は毎回ソースを読むので影響しない。
- 比較の結果が想定と食い違ったら、実際に実行されたコード（SQL ログ、応答内容）を見て、どちらの build が走ったかを先に確かめる。
- zsh では `$F` の空白区切りが展開されない。複数ファイルの退避・復元は `bash -c '...'` で行い、退避に失敗したら止める。
- 復元後は `git diff --stat` で差分が元に戻ったことを確かめる。

実例: PR #3206 T-59 で、修正前に戻して計測した後、tar で戻した修正版のファイルの mtime が古いままだった。そのため、修正版のつもりのベンチが修正前のバイナリで走った。[[aachat/teams/aachat/projects/pr-steward02/docs/pr-steward-audit/3206-41a908a6.md]]

## Git テストで fetch 後の終了確認が散発的に失敗する場合

- `git fetch exited while descendant processes remained or group status was unknown` が出たら、失敗したテスト名とエラーの発生箇所を分けて記録する。共通の fixture が fetch で止まると、checkout や復旧の検証まで到達しない。別スレッドの `Disconnected` だけでは先行エラーを特定できない。
- 分岐点と head を別の作業ディレクトリ・Cargo target でビルドし、同じ Git、通常設定、同じテスト並列度で比較する。モジュール分割なら実行ログの完全修飾名を突き合わせ、移動・追加・欠落を確認する。初回失敗と再実行の結果を両方残す。
- Git が `maintenance.autoDetach` をサポートする環境では、追加の切り分けとして、既存の `GIT_CONFIG_COUNT` 設定がない場合に限りテストコマンドの先頭に `GIT_CONFIG_COUNT=1 GIT_CONFIG_KEY_0=maintenance.autoDetach GIT_CONFIG_VALUE_0=false` を付けて比較できる。この条件での成功だけで原因を断定しない。通常設定での成功を別に確認し、製品の終了確認やテストの期待値を緩めない。
