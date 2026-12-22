# GitHub PR 操作手順

PR Steward が GitHub PR を扱うときの操作手順と制約の正本。

## PR の特定と checkout

対象 PR は明示された PR URL または PR number から特定する。
checkout の実行手順は `$AA_AGENT_DIR/.agents/skills/pr-checkout/SKILL.md` を正本とする。

必須手順:

- `gh pr view <number|url> --json number,headRepository,headRefName,baseRefName,author,maintainerCanModify,headRefOid` で PR number、head repository、head branch、base branch、author、maintainer permission、current HEAD を確認する。
- 作業前に `git status --porcelain` を確認する。
- dirty working tree がある場合、対象 PR 由来か判定できるまで変更を開始しない。
- `git worktree list --porcelain` で PR head branch が別 worktree に占有されていないか、`gh pr checkout` より先に確認する。
- 別 worktree が使用中なら、その worktree を変更せず、PR の `refs/pull/<number>/head` から session 専用 local branch を upstream なしで作る。
- checkout 後に `git branch --show-current`、tracking branch、base branch、PR head を再確認する。
- 通常の review / fix workflow で更新を取り込むときは fast-forward のみ許可する。明示的な PR merge 依頼の例外は `$AA_AGENT_DIR/knowledge/human-approval-policy.md` を正本とする。

禁止事項:

- 明示されていない branch への checkout / push。
- user changes の破棄、上書き、revert。
- force push、rebase、history rewrite。人間から依頼されても PR Steward は実行しない。

## 実装途中で PR head や承認済みの表示が更新された場合

- push前の再照合でheadが進んでいたら、新headとの差分と元Sessionの最新ユーザー指示を確認する。古いplanの配置や解法を理由に、新しい承認済みの変更を戻さない。PR本文だけで承認を推定せず、必要なときは元のユーザーmessageを直接読む。
- 自分の未commit変更だけと完全に特定できる場合は、local一時patchへ保存し、そのpatchだけ逆適用してcleanを確認した後、最新PR専用refへfast-forwardする。必要な自分の差分を再適用し、上流が解決済みの症状には重複修正を加えない。特定できないdirty treeやuser changesへrestore/reset/stashを適用しない。
- accepted surfaceの変更と各issueの残存を分けて判定する。上流の既存componentへの復帰が症状を解消する場合、production修正を省いて実際の操作経路のregressionで確認する。新しい表示に合わせてテストと必要なbrowser確認を更新し、旧headのPASSを新headの証拠にしない。
- 更新理由、ユーザー指示の出典、取り込み前後head、除いた重複修正、検証対象はProject auditへ記録する。具体的なPR/OIDやreceiptをagent知識へ複製しない。通常pushと四OIDの条件は既存手順のまま守る。

## push ルール

push 前チェックは `$AA_AGENT_DIR/.agents/skills/pr-push-safety/SKILL.md` を正本とする。

- 通常 push のみ許可する。
- force push は常時禁止する。
- 同一 PR / 同一セッションの自動 fix-and-push は最大 3 回までとする。回数は対象 Project の audit record shared document に記録する。
- push 失敗時は原因を分類し、勝手に force push しない。
- `git push origin HEAD:refs/heads/<pr-head>` のような明示 refspec push は local remote-tracking ref を更新しない。push 後は remote branch と `refs/pull/<pr>/head` を session 用 ref へ再 fetch し、local commit、remote branch、GitHub `headRefOid`、PR ref の OID 一致と containment を確認する。終了時の local handoff 観測に古い snapshot を残さない。
- zsh で fetch の refspec を組み立てるときは `"refs/heads/${branch}:refs/remotes/origin/${snapshot}"` のように変数を波括弧で囲む。`$branch:refs` は `:r` が修飾子として解釈され、参照名が壊れる。push 成功後の fetch で remote ref が見つからなければ、展開後の refspec と `git ls-remote` の結果を照合し、誤展開なら fetch だけをやり直す。
- GitHubへのpushとSession成果の記録は別の結果として扱う。現行 `aachat/contracts/git.md` と `chat result report --help` に従い、既存PRへのpush後はPR URLをrefで一度報告する。PRを報告すれば別のpush報告は不要。既に記録済みならsummaryだけ更新できる。
- occupied-headのsession-scoped fallbackでもPR refの報告形式は同じ。実際のlocal branch、remote push target、完全SHA、4箇所のOID照合はProject auditへ残す。reportはlocal GitやGitHubを読まず、記録の受理だけではpush成功やPR head一致を証明しない。

```json
{"results":[{"ref":"https://github.com/owner/repo/pull/123","summary":"修正した挙動と検証結果の要点"}]}
```

- PRのないpushは実際のremote branchを `git-branch:<owner/repo>:<branch>` のrefで報告する。旧 `delivery` objectや `source_branch` / `pushed_to` をreport payloadへ追加しない。unknown field等で部分失敗した場合は成功済み項目を再送せず、現行helpとcontractに照合して未記録分だけ扱う。retry_fileが返った場合は固定payloadを `--retry-stdin` で再送する。report失敗を理由に正しいpushやPR作成を繰り返さない。
- `WorkBoundaryUnknown` などでGit観測自体が拒否された場合は、記録の形を変えただけで解決済みにしない。同じGitHub mutation、branch切替、tracking設定を繰り返さず、local / remote branch / PR ref / GitHub `headRefOid` の一致と報告エラーをauditへ残す。成果未記録をpush成功と区別し、platform issueは `chat report` で報告する。終了時に `pull_request_not_created` / `unexpected_target` が出ても、実PRと4箇所のOID一致を確認済みなら既存PRを作り直したり正しいpushを繰り返したりしない。

## 監査記録の同期と Session 終了

監査文書を更新した直後は、`chat doc check` の成功や既存文書への `chat result report` の受理だけでは最新版の保存を確認できない。`chat session finish` の前に `chat doc search "<文書ID>"` で保存済みの summary と updated_at を確認する。最終判定を summary に反映しておくと、検証中の版と区別できる。

終了処理中の 403 で `_errors.md` に Session closing が出た場合は、ローカルの最終稿を残し、Asset Wrap-Up で再同期後の保存内容と診断の解消を確認する。同期確認のために提出済みの PR や成果を再送する必要はない。

## preflight と mutation の実行gate

shellやtoolのpreflight失敗は、呼出し側の例外とは限らない。通常push、PR本文更新、label等の依存操作は、返却されたexit codeまたは成功fieldを明示的に判定し、非成功ならその操作を開始しない。複数toolを順にawaitするだけではgateにならない。preflightを表示してから無条件にmutationを呼ぶ構成を避ける。

最新main統合の作業中にmainが進んだ場合、作者headが不変でもbase整合の確認は別に必要。正式にmergeされた変更と未mergeの別owner作業を区別し、許可された通常mergeで現main契約を保持する。取り込みによる影響と検証対象headを更新し、旧headのPASSを新headへ繰り上げない。不変file/objectの証拠を再利用する場合はその同一性と元headを記録する。

## 判定ラベル（`pr-steward` / `needs-human` / `do-not-merge`）

不明点が残る間は自動マージ不可。`$AA_AGENT_DIR/knowledge/human-approval-policy.md` に従い、人間への依頼が必要かをマージ可否と分けて判定する。

| ラベル | 意味 | 付ける条件 |
|---|---|---|
| `pr-steward` | レビュー完了・自動マージ可 | 価値確認済み、未解決 blocker 0 件、必要な検証と CI が最新 head で完了、人間判断や未達の先行条件なし。修正した場合は最終 push と 4 OID 一致の確認後に付ける。修正不要なら push を作らずに付ける。 |
| `needs-human` | 人間の対応待ち | 既存承認と証拠を調べても人間にしかできない判断・操作・情報提供が必要な場合、人間の明示保留、または機密混入疑い。 |
| `do-not-merge` | 却下・自動マージ不可 | 方針違反、目的不明、既存実装／他 PR との重複、実験・デバッグだけの変更、価値に対して不釣り合いな複雑さ・patch-on-patch、未解決の P0/P1、自動修正上限超過、検証不能など、このままマージすべきでない状態。 |

### 対応中の扱い

- CI の不足・失敗、競合、Draft の残作業、実機検証、先行 PR や配布の反映待ち、調査可能な文脈不足だけでは判定を確定しない。新しい判定ラベルは付けず、未検証の `pr-steward` は外す。承認範囲内で修正・検証を続ける。解決不能と判断した場合は根拠とともに再判定する。
- 既存の共有 audit に PR、対象 head、残作業、担当 Session、次に確認する条件・時点と証拠の所在を残す。CI は利用可能なら `chat wait create --github-run` で追跡し、登録できなければ担当または定時確認へ引き継ぐ。待機・引き継ぎの受付だけで完了扱いしない。
- 再開時は回答、担当の稼働状況、実際の条件、最新 head を照合する。担当がいれば重複起動しない。変化がなければ同じ質問・コメントを繰り返さない。

### 排他と解除

- `needs-human` または `do-not-merge` を付けるときは、`pr-steward` を付けない。すでに `pr-steward` が付いていれば同時に外す。
- 上記の対応中の扱いは、既存の停止ラベルの解除や明示保留中の作業再開を許可しない。
- `do-not-merge` と `needs-human` の解除は、原則人間、または人間の明示的な承認（Ask 回答等）を得た Steward のみが行う。別セッションの自動レビューが勝手に剥がさない。
- `do-not-merge`・`needs-human` に加え、既存の `blocked`・`needs-design` も自動マージ側のハード拒否ラベルとして扱う。

対象 PR を明示して実行する（停止ラベル付与時に `pr-steward` が付いていれば `--remove-label pr-steward` を併用する）。

```bash
gh pr edit <pr-number-or-url> --repo <owner/repo> --add-label <pr-steward|needs-human|do-not-merge>
gh pr view <pr-number-or-url> --repo <owner/repo> --json headRefOid,labels
```

取得した HEAD が検証対象と一致し、期待するラベル状態（停止ラベル付与時は `pr-steward` 不在）であることを確認して audit に記録する。すでに同じ状態なら再付与は不要。ラベルは Steward の判定記録であり、GitHub の approve / merge を代替しない。

完了時のマージが明示的に委任されている場合は、修正の有無を問わず、最終担当が `pr-steward` の読み戻しに続けて同じ Session で対象 PR のマージ手順を実行する。現行の Project 手順で指定されたロックを取得し、送信直前に最新 base・検証済み head・ラベル・保留・レビュー・CI・先行条件・競合の有無を再確認する。対象 head を固定し、MERGED・merge commit・base への包含を照合する。結果不明時は再送しない。マージ結果または見送り理由と再開担当を共有 audit に記録する。

repository にラベルが存在しないことを確認した場合だけ作成し、付与を再試行する。既存ラベルの色・説明は上書きしない。

```bash
gh label create pr-steward --repo <owner/repo> --color 0E8A16 --description "Reviewed and completed by PR Steward"
gh label create do-not-merge --repo <owner/repo> --color B60205 --description "Do not auto-merge: rejected or unsafe by PR Steward"
gh label create needs-human --repo <owner/repo> --color D93F0B --description "Hold auto-merge for human action, explicit hold or suspected secret"
```

### 停止ラベル付与時の GitHub PR コメント（自動投稿）

`do-not-merge` または `needs-human` を付けたときは、**secret / credential / token / private key の混入疑いを除き**、同じ PR へ簡潔な判定コメントを自動投稿する。

- 記載項目（最大 3 箇条、事実ベース、作者の能力評価や未確認の推測を書かない）:
  1. **判定**: `do-not-merge`（却下）または `needs-human`（人間確認待ち）と対象 head SHA（短縮）
  2. **理由・根拠**: 確認した事実と影響（最大 3 件）
  3. **解除条件 / 次のアクション**: 再提出条件、または人間に判断してほしい選択肢
- **機密混入疑いの例外**: `needs-human` ラベルは付与するが、GitHub PR への公開コメントは絶対に投稿せず、値を伏せて Project Ask のみで即時通知する。

付与・確認・コメント投稿に失敗した場合は、レビュー／push の結果とラベル／コメント未完了を分けて報告する。再試行のためにコードの push を繰り返さない。

## 段階リリースを含む一括マージ

ラベル指定で一括マージするときは、各PRの停止ラベル、Draft状態、現在のbase、Steward audit の検証済み head SHA、PR本文に記載された先行リリース条件を照合する。`do-not-merge`・`needs-human`・`blocked`・`needs-design` のいずれかが1つでも付いた PR は、`pr-steward` の有無にかかわらず無条件で見送る（停止ラベルは人間または明示承認なしに解除しない）。後続が先行PRのブランチをbaseにしていると、そこへのマージで後続の差分まで先行PRに取り込まれる。先行段階の本番反映が明示条件なら、後続を自動マージ対象にせず、取り込み先と再開条件を audit に記録し、反映証拠を追跡する。

aachatで先行段階の本番反映を確認するときは、直近の成功したProduction Deployの `production-release-state/target_sha` を取得し、必要な先行コミットがそのSHAに含まれるか `git merge-base --is-ancestor` で確認する。マージ結果、PR CI、本番反映はそれぞれの証拠を記録する。

一括マージは古い順に1件ずつ、毎回 `mergeable` が `UNKNOWN` でなくなるのを待ち、`gh pr merge --merge --admin --match-head-commit <oid>` で行う。先にマージしたPRで後続が `CONFLICTING` になったら、そのPRは上記の明示merge依頼の範囲で解消・検証・通常pushし、新headのCI成功後にマージする。作業中に新たにラベル付与されたPRがないか最後に一覧を再取得する。シェルループは `bash -c` で書く（zshは `set -- $var` で単語分割しないため条件判定が全件skipになる）。

マージ用ループは、PR本文の「merge前の条件」「Draft」記載の照合を済ませたPRだけを対象にする。新規ラベル分を「表示しつつ同じループでマージ」すると、条件を読む前にマージされる。条件が残るPRは、マージ対象headでの充足がauditに記録されているか先に確認する。main へのpushではCIが走らないので、統合後の確認は最終mainをcheckoutして高速チェックで行い、先に `pnpm --dir web install --frozen-lockfile` を実行する（取り込んだPRが依存を追加していると型エラーに見える）。検証中にもラベルは増えるため、一覧の再取得は検証完了後にも行う。

管理者マージで現行 main のマージロックを取得したら、送信前に `git ls-remote --refs https://github.com/kensaku63/aachat.git refs/heads/main refs/heads/ops/main-merge-lock` で両方の先端を一度に読める。ref 名で照合し、main は仮統合時の SHA、ロックは今回の取得 SHA と一致することを確認する。PR の `baseRefOid` は現在の main より古いことがある。参照の欠落・不一致や所有権不明のまま送信しない。ロックの取得・解放は現行のリリース手順に従い、取得失敗や所有権不明ならその回は見送る。配布中も通常マージは継続する。配布の sync と PR マージは同じマージロックで直列化する。状態確認には `status merge` を使う。

管理者マージの送信後に fetch が通信エラーや `cannot lock ref 'refs/remotes/origin/main'` で失敗したら、マージを再送せずに成否を照合する。マージロックを取得している場合は結果が分かるまで保持する。`gh pr view <番号> --json state,headRefOid,mergeCommit` と `git fetch --no-tags --refmap= origin refs/heads/main` を使う。空の refmap で共有の追跡 ref を更新せずに取得できる。成功直後の `git rev-parse FETCH_HEAD` を保存し、MERGED、検証済み head、マージコミットの main への包含を確認する。通常の二親マージなら `git show -s --format='%P %T' <merge-oid>` で両親と試験マージの tree も照合し、取得時の SHA で自分のロックを解放する。

aachat の Session で最終 main を detached HEAD で検証する場合は、開始時のブランチと OID を先に記録する。detached のまま終了すると、提出済みでも workspace の観測が `work_boundary_unknown` になる。検証した OID と提出記録を残し、作業ツリーが clean、現在の HEAD がリモートに反映済み、開始時の Session ブランチが元の OID のままで他の worktree に使われていないことを確認してから、`git switch <開始時のSessionブランチ>` で戻す。観測のための空コミットや追加 push は不要。

複数PRの競合解消を並行して検証するときは `git worktree add` でPRごとのworktreeを作り、Cargoのtargetもworktreeごとに分ける。`CARGO_TARGET_DIR` を共有するとworkspace memberの成果物が衝突し、存在する関数が「not found」になる偽のコンパイルエラーが出る。macOSで `launcher::runtime::prepare` / `startup` のテストが一時ディレクトリのsymlinkで落ちる場合は `TMPDIR=$(cd "$TMPDIR" && pwd -P)` で再実行する。Rustの統合テストtargetは `server_integration` で、`session_command_integration` などはそのmodule。

## 古い分岐点と PR 差分を区別する

PR head の merge-base が指定 base や current base より古いとき、`git diff <base>..<head>` は両 tree の単純比較になる。この出力には base 側だけで進んだ変更の削除が大量に見えることがあるが、それだけで「PR を merge すると既存変更を巻き戻す」と判定しない。

- PR が導入した変更は `git diff <base>...<head>` で merge-base から確認する。
- 実際の自動 merge 可否と result tree は `git merge-tree --write-tree <base> <head>` で worktree を変えずに確認する。
- 二点 diff、三点 diff、merge result tree の件数と意味を audit record で分ける。
- `merge-tree` が tree を生成しても、current base との統合後の test / lint / contract evidence を代替しない。
- 統合後にエラー文字列のtestが失敗したら、診断contextの追加と根本原因の変更を分けて調べる。`anyhow::Error::to_string()` は最上位contextになるため、既存診断を消して旧期待へ戻さず、必要なpath文脈と `root_cause()` の原因を確認するtestに合わせる。単なる期待値緩和で済ませず、初回失敗と修正後headの検証を別々に記録する。
- 複数worktreeはremote-tracking refを共有する。検証中に別Sessionのfetchで`origin/main`が進むことがあるため、merge-treeのbaseは完全OIDで固定して記録する。current mainとの適合性を判断する時点でremoteのbase branchも照合し、以前のmerge-tree成功を更新後baseの成功として使わない。
- `baseRefOid`のsnapshotだけで最新mainとの適合性を確定しない。競合状態が変わったら、現在のremote main、取り込まれたPRのcommit、merge-treeとGitHub mergeableを照合する。同じ通知・保存・入力受付を別契約で変えるPR同士は、ours/theirsの機械採用ではなく、最終契約と既存ownerを確定してから統合する。起動受付・限定修正push・統合完了を分けて報告する。

古い分岐点は release risk の調査 signal だが、巻き戻しや conflict の事実ではない。推測を blocker にせず、merge result と最終検証を根拠に判定する。

## GitHub コメントポリシー

GitHub PR コメントには、PR 参加者が読むべき結論だけを書く。投稿してよい内容は、PR 参加者の判断または次の行動を変えるものに限る。

投稿が依頼・承認範囲に含まれる場合に扱う内容:

- merge value gate の `reject` または `needs-human` の結論。
- 根拠、影響範囲、期待される修正方針が揃った具体的な bug、risk、regression 指摘。
- マージ可否、修正要否、仕様判断に関わる blocker。
- 人間に選択してほしい判断事項と、選択肢ごとの影響。
- 修正後に PR 参加者が確認すべき挙動変更、残リスク、未解決事項。
- final PR delivery で、解決した問題と final code の修正方法を対応付けた簡潔な summary（`$AA_AGENT_DIR/.agents/skills/comment-pr-fixes/SKILL.md` に従う）。
- テスト結果がマージ判断を左右する場合の要点と、失敗時の原因・次アクション。

投稿してはいけない内容:

- 内部思考。
- 生ログ全文。
- 未確認の推測。
- 自動生成された大量コメント。
- secret、環境情報、credential の値。
- aachat 内部の会話そのもの。

## 既存 PR レビューの取得

PR の既存 feedback を確認するときは、次の surface を使う。Cursor / Codex の投稿だけを名前 filter で探すのではなく、全投稿を取得してから source metadata で識別する。

最低限取得する surface:

- conversation issue comments
- submitted reviews と review body
- inline review comments
- review thread の resolved / unresolved と comment の outdated / current

`gh pr view --comments` だけでは inline thread を網羅した証拠にならない。REST または GraphQL を併用し、pagination を最後まで処理する。

代表的な取得:

```bash
gh api --paginate repos/{owner}/{repo}/issues/{pr}/comments
gh api --paginate repos/{owner}/{repo}/pulls/{pr}/reviews
gh api --paginate repos/{owner}/{repo}/pulls/{pr}/comments
```

thread の resolution と current/outdated 状態が必要な場合は、`gh api graphql` で対象 PR の `reviewThreads` と各 thread の comments を取得する。

保存する field:

- GitHub ID / database ID
- URL
- author login、author association、取得できる app/bot metadata
- created / updated timestamp
- review state
- path、line、original line、commit / original commit
- resolved / outdated
- body

注意:

- author login は変更・派生し得るため、Cursor / Codex の login 名を正本として決め打ちしない。
- tool family は metadata または本文から明確な場合だけ付け、不明なら `unknown` とする。
- resolved / outdated の指摘も収集対象には含めるが、現在も有効かコード上で再検証する。
- post-push audit では `resolved=false / outdated=false` だけを blocker と判定しない。`original_commit_id`、final-head の実コードと line mapping、対応 regression test、final ready gate を突き合わせ、指摘が decision-level で残るかを判定する。GitHub thread の UI state と修正済みかどうかは別の事実として記録する。
- API で取得できない surface、pagination 未完了、権限不足があれば `未確認` と記録し、完全取得したと報告しない。

## GitHub CLI active account と Checks API

PR Steward の GitHub 操作は、`gh auth status` が示す一つの active member account を使う。PR metadata は取得できても `gh pr checks` や check-runs API が 403 を返す場合は、同じ active account の repository 権限または organization SSO 承認の不足として記録する。

permission failure を未計測や PASS に読み替えず、その operation で停止する。回復は member が通常の GitHub CLI account、対象 repository の権限、必要な SSO 承認を修復する経路だけとする。agent は別credential、別identity、PAT、GitHub App tokenへ切り替えず、command-localな環境操作やfallbackも行わない。

## 失敗の分類と扱い

失敗は次のカテゴリに分類する。

- `auth_error`
- `permission_denied`
- `checkout_error`
- `dirty_worktree`
- `conflict`
- `test_failure`
- `ci_failure`
- `tool_error`
- `unknown`

共通ルール:

- transient failure の自動再試行は最大 2 回まで。
- 同じ失敗が続く場合は停止し、現在状態、原因仮説、次アクションを記録する。
- conflict は通常 workflow では解消せず停止する。対象 PR の明示的な merge 依頼がある場合だけ、`$AA_AGENT_DIR/knowledge/human-approval-policy.md` の限定条件に従う。
- CI 失敗は、自分の変更起因か、既存失敗か、flaky / infra / permission / external service かを分類する。
- main 取り込み後は、統合した tree を CI と同じ範囲で検査すると、main 由来のエラーも拾える。aachat の Frontend checks は `bash dev/scripts/check.sh quick web` で全体の Biome と型検査を実行する。
- Web の競合解消後は、自動統合されたファイルにも注意する。表示条件を `A && ...` から `(A || B) && ...` に広げると、A が保証していた値の存在を B は保証しないことがある。実行した画面テストが通っても型検査で検出できるため、push 前に統合後の `quick web` を実行する。逆に quick では Vitest は走らない。共通レンダラーや操作先を変えた場合、main 側で追加された利用画面の DOM テストも対象に含める。
- Project 作成の mock E2E で遷移後に `window.__aachatMock?.missing` が残るときは、作成先と遷移元の両方のリクエストを確認する。共通の `InternalRefProvider` が遷移元の Board 文書を取得し、作成先の Chat と Agent 選択が正常でも `GET /v1/teams/<team>/projects/board/docs` だけが未定義になる場合がある。実際に必要な応答を該当シナリオに用意し、未定義リクエストがゼロになることを両方の作成入口で確認する。
- 仮統合した tree の Web を別ディレクトリで検証するとき、`git archive` で `web/` だけを展開すると、Blueprint の DOM テストや型検査が repo 内の JSON を読めず失敗する。可能なら同じ tree 全体を展開する。範囲を絞る場合は `crates/server/src/business/design/schema.json`、`crates/server/tests/fixtures/`、`dev/fixtures/`、`docs/brand/characters/catalog.json` などの import 先も含める。TS2307 と型推論エラーが併発したら、まず不足ファイルが元の tree にあるか照合する。
- 仮統合した Web の型検査は、展開先のルートで `pnpm --dir web run typecheck` を使う。`git archive` には生成ファイル `web/next-env.d.ts` が含まれず、`tsc --noEmit` を直接実行すると実在する WebP の import でも TS2307 が出ることがある。画像がある場合は、標準コマンド内の `next typegen` が `next/image-types/global` の参照を生成したか確認する。
- 複数 PR の CI 待ちに仮統合した場合、検証した `git rev-parse 'HEAD^{tree}'` を記録し、実際のマージ順が変わったら最終 main の tree と照合する。一致すれば追跡ファイルの内容は同じ。異なる場合は `git diff <検証したtree> <最終mainのOID>` で差分を確認し、影響する検証をやり直す。各 PR の head・マージコミット・main への包含は別に確認する。
- Rust の共有構造体に必須フィールドを追加したら、統合後の tree で Desktop など別 crate とテスト用の初期化箇所も確認する。検証中に main が進んだら、追加された構造体リテラルも見直す。Git が競合なく統合できても、初期化漏れで E0063 になる。通常の利用箇所は `cargo check --workspace --lib --bins`、`#[cfg(test)]` 内は利用側の `cargo test --locked -p <crate> --lib` または `--bin <name>` で確認できる。
- base 側で Wire 型に必須項目が増え、PR 側がその型のサンプルを追加した場合は、統合後の tree で Web の mock と CLI の JSON テストデータも照合する。Web は `bash dev/scripts/check.sh quick web` で型の不足を検出できる。Rust の `json!` は生成時に必須項目を検査しないため、その値を実際の型へ読み込むテストまで実行する。
- aachat の PR 専用に作った非 managed branch で `check.sh plan auto` が PR 外の変更を含む場合、古いローカル `main` が `origin/main` より先に選ばれていることがある。対象 PR の `baseRefOid` を `base_oid` に取得し、`git diff --name-only "$base_oid"...HEAD` と PR の変更一覧を照合する。比較元を固定するには `BASE_BRANCH="$base_oid" bash dev/scripts/check.sh plan auto --format=text` を使う。共有の main は動かさず、未コミットの変更も検査範囲に含まれる点に注意する。
- aachat の Tooling checks は `cargo`、`rustc`、`rustup` の実行を禁止する。単体では通るスクリプトが CI で失敗したら、`python3 dev/scripts/tooling-contract-runner.py dev/scripts/<対象>.sh` でインストール処理を含む呼び出しを再現する。実コンパイルが必要な検査は Rust 側で実行し、移動後は `check.sh plan auto` の対象、PR 用の quick rust での実行、ツールチェーンなしの `bash dev/scripts/check.sh ci tooling` の成功を確認する。
- CI の変更領域判定でパス検査が失敗したら、`bash dev/scripts/check-project-workspace-path-contract.sh` で再現する。Team slug が `aachat` の Board 資料パスも末尾が旧形式の検出条件に一致する。パスの種類を問わないテストなら、照合する資料名と共通接頭辞を維持して Project 配下の例に替える。Board 固有のテストでは対象を変えず検出条件を調べる。
- aachat の PR CI「Rust checks」は `check.sh quick rust` と列挙した少数の contract test だけを実行し、clippy と大半の `cargo test`（例: `launcher::runtime::`）を skip する。Rust の挙動を変える PR では、CI の成功を対象テストの実行証拠にせず、ローカルで該当 module の test と `cargo clippy -p <crate> --tests -- -D warnings` を実行し、実行件数を記録する。
- aachat の `server_integration` は Cargo.toml の `required-features` で制御される。`--tests` だけではこの target が外れるため、対象を変更したら `bash dev/scripts/with-local-rust-validation-env.sh -- cargo clippy --locked -p aachat-server --features integration-db-tests --test server_integration -- -D warnings` で検査できる。テストコードを修正した場合も最初の push 前に実行しておくと、CI が検出しない警告をまとめて直せる。CLI テストも変更した場合は `-p aachat -p aachat-server --tests --features integration-db-tests` で両方を含められる。実 DB テストが成功しても、追加したテスト自体に名前の類似や長すぎる関数の警告が残ることがある。
- 大きなファイルを module に分割しつつ意味も変える PR は、テスト移動 commit 後の旧ファイル（`git show <rev>:<path>`）と新 module を関数単位で正規化 diff すると、主張された変更と隠れた変更を分けて確認できる。
- `dev/harness/surfaces.md` の Source table にあるファイルを分割したら、Session 調査資料に旧ファイルの処理が引き続き収録されるか確認する。入口が残ると `check-agent-surfaces.py` は分割先の登録漏れを検出できないことがある。`dev/harness/metrics/scripts/session-dossier.sh` の収録関数だけをローカルで読み込み、`REPO_ROOT` を repo ルート、`INCLUDE_SOURCE_TEXT=1` として `current_source_files_json` を実行する。対象カテゴリで各移動先が1件ずつ存在し、本文に移動した関数の定義があるか照合する。従来の収録範囲を基準にし、テストや無関係な隣接ファイルまで一律に追加しない。
- Frontend checks のログが Biome の終了メッセージだけに短縮されていたら、`pnpm --dir web exec biome check --diagnostic-level=error .` でエラー箇所を得る。失敗 head の対象ファイルを、その CI が使った base と照合して、統合で取り込まれた失敗か判別する。
- aachat の Rust checks が成功しても、ログに `not_applicable: ... server-integration (reason: not required by plan)` とあれば実DB統合テストは実行されていない。DB保存経路を変えるPRでは、repo の隔離DB runner（Macでは `macos-rust-linker.md` の wrapper 経由）で対象テストをローカル実行する。nextest の `--profile ci` は成功したテスト名を出さないため、追加テストの実行を名前で示すときは `--status-level pass` を付ける。
- aachat の実 CLI を起動する統合テスト（Task の `project_cli_in` など）は、隔離 DB runner の前に、対象 head の同じ Cargo target で `bash dev/scripts/with-local-rust-validation-env.sh -- cargo build --locked -p aachat --bin aachat --bin chat` を実行する。`tests/support.rs` はテストバイナリと同じプロファイルの出力先から CLI を探すため、PATH 上のインストール済み CLI では代用できない。詳細は repo の `docs/reference/server-integration-tests.md` を参照。
- 不明な CI 失敗を解消するために無制限な修正 push を繰り返さない。
- 中断時は branch、未コミット差分、完了済み作業、未完了作業、再開手順を aachat shared document に記録する。

## 担当確認で停止した仕事の再開

- ユーザーの継続依頼や状況確認で再開を判断するときは、古いauditの「回答待ち」をそのまま使わず、既存Askの最新回答と担当Sessionの現在状態を読む。回答済みの担当決定を新しいAskや設計再承認へ戻さない。定期pollを追加する手順ではない。
- 担当一本化・相手の停止・未commit変更の扱いが確定したら、その証拠を同じresumable実装Sessionへ渡し、現在のdelegation contractで続ける。保全・未取得とされた他者worktreeには触れず、未着手の仕事を新しい設計/実装Sessionへ分割し直さない。
- Askを残したことだけでは、その回答が停止済み担当の実行へつながった証拠にならない。Ask回答、再開受付、実装着手、最終push/deliveryを別に記録し、必要なcontinuationの登録・再開は現在のasks/delegation contractと明示依頼に従う。
