---
name: merge-value-gate
description: PR を後続の自動レビュー・修正フェーズに進める価値があるかを pass / needs-human / reject で判定する skill。Use after checking out a target PR, before launching parallel reviewers, or when deciding whether a PR is worth automated stewardship.
---

# Merge Value Gate

PR を後続の自動レビュー・修正フェーズに進める価値と、自動マージ対象にしてよい境界を入口で判定する。自動マージ前提のため、迷ったら安全側（`needs-human`）に倒す。

## 1. 機械的プリチェック（強制精査トリガー）

判定前に、PR メタデータ・本文・変更ファイル一覧から次のリスク信号を機械的に確認する。該当ファイルに触れていること自体は即停止ではないが、内容が不可逆・未承認の契約／権限変更に当たるか必ず精査する。

- **メタデータ／本文**: 想定外の author・fork、`main` 以外の base、Draft、PR 本文の `DO NOT MERGE` / `WIP` / `先行リリース` / `merge前条件` / 実機確認条件の記載。
- **高リスク変更パス**: `migrations/`（特に DROP・データ削除・ロック影響・段階移行）、認証・認可・公開範囲制御、課金・データ削除、公開 API / CLI / MCP / Wire 契約、`.github/workflows/production-deploy.yml` / `release*.yml`、Desktop 署名・updater 周辺。
- **機密スキャン**: secret / credential / token / private key らしき差分。

## 2. 判断の参考

PR の説明、差分、関連 Issue、repo 方針を読み、価値とリスクを判断する。次は参考観点であり、全問の回答文書は不要。

1. この PR は Issue、仕様、ユーザー価値、運用改善、バグ修正のいずれかに明確につながっているか。
2. repo の方針、プロダクト方向、公開範囲、セキュリティ方針に反していないか。
3. 変更量や複雑さ（状態・分岐・互換層）に対して、得られる価値が釣り合っているか。
4. 既存機能を壊す可能性が、期待される価値より明らかに大きくないか。
5. 変更が未完成、実験途中、デバッグ用途、生成物の混入ではないか。
6. secret、credential、個人環境依存、未承認の危険な権限・契約・migration・リリース設定変更がないか。
7. テスト、ドキュメント、移行手順など、最低限の検証可能性があるか。
8. 同じ目的を満たす既存実装や既存 PR と重複していないか。
9. 先行リリースや実機確認など、マージ前に満たすべき前提条件が残っていないか。
10. 後続の並列レビューに進めば、妥当な修正でマージ可能性を高められる状態か。

## 3. 判定

判定は `pass`、`needs-human`、`reject` のいずれかとする。

- `pass`: PR の目的と価値が確認でき、明確な停止リスクや未承認の人間判断境界がなく、後続レビューと修正によって自動マージ可能性を高められる。
- `needs-human`: 人間確認・承認またはマージ前条件の充足が必要。例: 不可逆／高リスク DB migration、公開 API/CLI/MCP/Wire の破壊的変更、課金・データ削除・認証認可・リリース／デプロイ設定の未承認変更、仕様未決のプロダクト／UX 判断、先行リリース／実機確認待ち、人間の明示保留、または文脈不足で自動 `reject` には証拠が弱い場合。
- `reject`: PR が明確にマージ対象ではないと判断できる。例: repo 方針への明確な違反、目的不明の大量変更、無関係な生成物や実験・デバッグのみ、完全に重複した PR、価値に対して明らかに不釣り合いな複雑さ。

secret、credential、token、private key らしき差分を検出した場合は `reject` にせず即時停止し、値を表示・保存・公開コメントせず `needs-human` として扱う。対応の正本は `$AA_AGENT_DIR/knowledge/human-approval-policy.md`。

## 4. ガードレール

- `reject`（`do-not-merge`）は明確な根拠がある場合に使う。迷ったら `needs-human` に倒し、判断を曖昧にしたまま自動マージへ流さない。
- 実装が粗い、テスト不足、レビュー指摘が多そう、という理由だけでは `reject` しない。後続レビューで直せる問題は `pass` として修正へ進む。
- 高リスク変更パスに触れていても、承認済みの設計内・可逆・契約維持が確認できるなら `needs-human` にせず `pass` してよい。

## 5. ラベル・記録・コメント

- 判定と根拠（対象 head SHA、確認した証拠、解除条件）を audit record doc に記録する。
- **`reject` の場合**:
  - `do-not-merge` ラベルを付与し、`pr-steward` が付いていれば外す（手順は `$AA_AGENT_DIR/knowledge/github-pr-operations.md` の「判定ラベル」）。
  - GitHub PR コメントへ、判定・事実ベースの理由・再提出条件を最大 3 件で簡潔に自動投稿する。
- **`needs-human` の場合**:
  - `needs-human` ラベルを付与し、`pr-steward` が付いていれば外す。
  - 人間に選択してほしい判断事項と選択肢ごとの影響を Project Ask に書く（`$AA_AGENT_DIR/knowledge/human-approval-policy.md` 参照）。
  - **secret 混入疑いが理由のときを除き**、GitHub PR コメントへ判定・理由・解除条件を最大 3 件で簡潔に自動投稿する。secret 混入疑いの場合は公開コメントを絶対に投稿せず、Project Ask のみを使う。
- **`pass` の場合**: ラベル付与・PR コメントは不要。
- 作者の意図・能力への評価、証拠のない推測、secret の値そのものは書かない。

## 6. 次のステップ

- `pass`: 必要なレビュー・修正へ進む。分担する場合は `parallel-pr-review` を参照する。
- `needs-human`: `needs-human` ラベルと Ask を残して人間の回答を待つ。回答・明示承認後に再判定する。
- `reject`: `do-not-merge` ラベル・コメント・audit を残して報告する。
