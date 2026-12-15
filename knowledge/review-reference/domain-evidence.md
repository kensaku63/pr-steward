# Domain evidence reference

関連する変更をレビューするときの参考。全 PR 共通の必須チェックリストではない。適用範囲と必要な証拠は現在の仕様・利用者・release 契約から判断する。

### Online migration の evidence boundary

- PostgreSQL の列追加中に旧プロセスが稼働する場合、`SELECT *` と書き込みの `RETURNING *` の両方を確認する。隔離 DB の同じ接続で旧版と先行修正版の実 SQL を PREPARE・実行し、各取引を終えてロックを解放する。別接続で列追加を確定し、最初の接続で再準備せず再実行する。旧版で結果型変更エラー（0A000）が再現するか、修正版で既存の行型に必要な列名・型・値が保たれるかを照合する。
- 返却列を先に固定した場合、後続 PR の仮統合で新しい行型と SELECT・RETURNING の列リストを突き合わせる。Git が自動統合できても新列の取得漏れは残り得る。旧 SQL を使う全プロセスの切替と後続版の読取試験は分けて確認する。
- release risk が staged expand、validation、cleanup の transition にある場合、HEAD 適用後に fixture を作る final-schema test だけでは十分としない。migration 直前の schema に既存の正当な row を置き、実際の timestamp migration 列を境界ごとに通す upgrade test を優先する。
- deploy planner、retirement commit の ancestry、migration header は release 順の前提を証明するが、DB 内の transition behavior の証拠ではない。両者を代替関係にせず、planner gate と DB integration test の責務を分ける。
- `NOT VALID` constraint では、追加直後の `convalidated = false` と新規不正 write の拒否を同時に確認する。validation 後の既存 row 保持、legacy protection の存続、cleanup migration でだけ旧 constraint が消えることまで DB catalog と DML で観測する。
- migration SQL の文字列や private helper の呼び出し順を正本にしない。既存 integration test が同じ schema family を所有するなら、その test を upgrade contract へ直し、第二 fixture、SQL parser、test-only state model を増やさない。
- 後からmainを取り込む場合、PR開始時のlegacy形状だけでなく、mainで新たに合法となったqueued/running/failed等もupgrade入力へ含める。新migrationが旧modeをcompleted限定へ戻すと、競合のないSQLでも既存rowのvalidateに失敗し得る。適用順とmode別CHECKを照合し、旧migrationの書換えや一括mode変換より、新migrationの必要条件だけを整える。設計上の照合と実DBでのupgrade成功は別の証拠として記録する。
- SQLx migratorの意図的な失敗を同じpoolで反復するtestが停止したら、pinされた `Migrator::run_direct` のlock解放経路を確認する。SQLx 0.9.0のpin `b54008a` は失敗時に成功末尾のunlockへ到達せず、poolへ返した接続がadvisory lockを保持し得る。拒否fixtureでは専用の `pool.acquire()` 接続へ通常migratorを渡し、失敗確認後にその接続を `close().await` してから次のfixtureへ進む。locking無効化・migration成功履歴の手動INSERT・assertion緩和で通過させない。中断した当該testのDBは所有と接続0を照合してcleanupし、中断と修正後の成功を別の証拠として記録する。

## Rolling compatibility と snapshot freshness

- client / server、CLI / API のように別々に配備される契約変更では、release順を証拠として確認し、new client → old server と old client → new server の両方向をcontract testで固定する。片方向だけの互換性はrolling releaseの安全性を証明しない。
- 共通スキルの廃止では、配布済み CLI が送る `skill_usage` とサーバーの `validate_skill_ref` を照合する。配布ファイルを参照の検証にも使うと、削除後に旧名の利用記録が拒否され、応答を含むターン全体がロールバックし得る。旧名を使うテストを一律に改名せず、新規配布からの除外、旧名での保存と再送、未登録名の拒否を分けて確認する。
- legacy clientの不完全snapshotではdeactivateを省略してよいが、source watermarkや世代判定を迂回してはならない。stale snapshotは既存rowの復活だけでなく、削除済みの未登録rowのinsertもno-opでなければならない。
- payload budgetのため本文を省略する場合、hashやdigestが変わったrowに旧cacheを残さない。metadataだけでbudgetを超える場合も主要処理を停止させず、無効なpartial reportを送らない挙動を境界testで固定する。

## TanStack Query の初回取得と更新通知

- Query Core 5.90.20 では、データがまだないときに `invalidateQueries` が進行中の初回取得を再利用し、後着の旧応答が fresh になる場合がある。対象の依存版と実際の購読条件で、初回取得中とデータ取得済みの両方を試す。
- 実 hook と QueryClient を使い、初回 HTTP 応答だけを保留する。更新成功と通知を単独・連続で発生させ、新しい値が表示元に届いてから、取消を無視した旧応答を完了させる。両時点で一覧・詳細の値と fetchStatus を確認する。取得済みの対照には初期データを入れ、初回取得を再読回数に含めない。
- 取消後は fetchStatus が idle に戻る。再読対象を fetching で選んでいないか、初回応答前に未知の属性で詳細を除外していないか確認する。未購読、別スコープ、詳細キー配下の履歴などを意図せず取り消さないことも確かめる。

## DB lock順の変更と既存mutation

- lock順を揃える変更では、変更したfinish/admit/expireだけでなく、同じrowを保持する既存mutationも確認する。INSERTの外部キー検査による参照先rowのKEY SHAREなど、SQLに明示されないlockを含める。turn→owner、owner→conversation、conversation→turnのような三者cycleは、各二者だけの試験では見落とす。
- lease付きmutationがturn lockを保持している間はheartbeat renewalも待ち得る。guard取得時点で有効なleaseが、処理中に期限を越えるscheduleを除外しない。最終的に409となる入力も、拒否判定前に取得するlockでcycleに参加できる。
- 疑わしいcycleはisolated DBで実際のlock mode・FK・transaction順を再現し、同じscheduleのbase/headで比較する。最小SQL再現はlock protocolの証拠であり、製品経路全体の回帰成功とは区別する。修正のregressionでは既存mutationを含む実経路の到達を同期信号で確定し、sleepだけの推定や新しいtest-only state modelで代用しない。
- 十分な解決状態を先に定め、既存の認可・latest-input・lease契約を保つ最小lock責務を選ぶ。deadlock retry、fence、新stateを自動で追加しない。対象PR/OID・実行receiptはProject auditに残し、この参照へ複製しない。
- 実reader途中の観測変化は、対象relationのlockで本番queryを停止し、未取得DB lockへの到達をboundedに確認してから状態を変える。対象Sessionの新turnで同じ通知を延期する場合と、会話への新入力で古い通知をsupersedeする場合を別schedule・別assertで検証する。共通observe helperの差分検査だけをreader途中回帰の代用にしない。
- barrierへの到達待ちでは、対象futureが先にvalidation/権限/fixture準備の失敗で終わっていないかも観測する。既存APIの名前・enum・CHECKに有効な入力を使い、早期失敗をlock timeoutや製品raceと取り違えない。到達を成立させるために製品のguardや制約を緩めない。

## 自動停止と入力受付の競合

- 停止前の照会が行ロックを取る場合も、ロック解放から停止確定までに入力を受理できるか調べる。照会前の受付、最終照会と受信箱の空確認後の受付、停止確定後の送信を分ける。
- 実 API と隔離 DB で配送の ACK と実行開始を保留する。待機なしの応答後に入力を送り、通常停止を報告し、受付時の turn ID で配送状態・取消理由・実行件数を照合する。HTTP 200 の入力が未実行で取り消された場合、観測テストの成功と製品の合否を区別する。
- 明示 Finish も同じ順序で試す。停止報告が拒否された場合は、元の主体と配送 ID を保った仕上げが一度完了するか追う。停止処理をテストから直接呼んだときは、実際の Launcher の停止まで検証した範囲を明記する。

## 非同期通知の時刻と後続入力の認可

- 同期で公開していた結果をqueueへ移すと、rowのseq・created_atは通知受付を表し、公開・完了を表さなくなる。「結果報告後の次の入力で操作を許す」既存guardがその値を比較していないか確認する。モデル実行の直列化だけでは、通知前に受け付けた入力と通知後の入力を区別できない。
- queue挿入→人間入力→通知成功/失敗→入力処理の順を、同一会話と別会話で検証する。失敗通知後の回復と一般的な入力受付は別の契約として維持し、既存timestamp・責務で解けるか先に判断する。新しいready flagやstate machineを自動で追加しない。
- 通知終端timestampへ比較を寄せる場合、通常成功・モデル失敗・権限変更・lease失効の各writerが同じDB clockで値を保存するか、terminal状態と非NULL timestampのCHECKがmigration後も残るかを照合する。この不変条件があれば会話別seq分岐やNULL fallbackを増やさずに済む。通知終端は既読・音声完成・委任した仕事の成功と区別する。
- 時刻境界の回帰は固定timestampで通知前・同時刻・通知後を作り、成功/失敗の双方と実expire経路を区別する。入力の処理が通知後へ遅れても受付時刻を昇格させないこと、拒否したtransactionに割当・起動receiptなどの副作用が残らないことを確認する。受付可否と操作許可を一つのgateへ混ぜない。
- 実guard SQLをVALUES CTEのfixtureで実行する方法は、比較境界の成立条件をread-onlyで切り分ける証拠になる。ただし実serviceのtransaction・worker・tool起動を含む回帰試験とは区別する。PR固有のSQL、OID、receiptはProject auditへ残す。

## 負荷試験の処理到達と投入条件

- 関数呼出後のcounterは、有効な処理の完了を証明しない。未知ID、未登録の要求、終了済み状態などで早期returnするfixtureを除き、必要な初期登録を実経路へ通してから測定する。最終stateや実出力も確認し、軽いno-opを負荷として数えない。
- 制御応答の終点は仕様で約束した実処理の入口に置く。writerへの送信到達は、停止受信やpermission応答処理開始の代用にならない。1回だけ受理される操作は実行対象を用意し直し、無効な再送でサンプル数を増やさない。
- baseline/loadは同じbuild最適化・runtime構成で比較する。入力件数だけでなく投入遅延・実処理時刻も残し、backpressureで試験を延長した結果や、負荷終了後の制御サンプルを指定負荷の合格に含めない。timeoutや欠測を除外してp95を良く見せない。
- 診断bytesから省略済みの値を除外する場合は、残る識別skeletonと描画用コピーの実体も別に測る。診断値0だけでは保持量が小さくなった証拠にならない。

## Typed JSON reader と履歴比較

opt-in比較へ破損処理を追加するとき、通常readerのtyped decode・legacy判定・container authorityを守る。Rust/JavaScriptの数値同値と検証範囲の扱いは [Typed JSON reads and comparison boundaries](../typed-json-read-and-comparison-boundaries.md) を必要時に参照する。

## 診断コード生成物とsource symbolの移動

- 診断コードの文字列・routingが同じでも、生成元の関数を移動・改名するとsupport inventoryのsource symbolが変わる。内部helperへの抽出も対象で、Rustの回帰成功だけではCLI/Webの生成契約一致を証明しない。
- 診断を削除した場合もroutingのstale entryとCLI/Web生成inventoryを照合する。削除コードを互換用に戻してcheckerだけを通さず、現行の公開診断・既存dynamic familyを正本generatorで確認する。
- `dev/scripts/support-contract-README.md`に従いgeneratorを実行し、CLI appendixとWeb copyの両方を照合する。symbol移動だけなら参照だけを更新し、codeやrouting・復旧手順を追加変更しない。`--check`と既存mutation suiteで確認する。
- CIのstale生成物はbase/headで同じcommandを比較して原因を分類する。base成功・head失敗なら今回の統合漏れとして修正する。upstream jobの失敗による後続SKIPPEDと、修正後のhosted CI pendingは、それぞれ未実行・実行中として記録する。

## React Query と実ブラウザーの表示証拠

- 同じ試行 ID でも、起動中に取得した詳細と終了後の履歴で記録が異なることがある。各 query key、`staleTime`、更新通知と再試行で無効化される範囲を照合する。回帰テストでは詳細を起動中のまま残し、履歴の次ページに終了済みの同じ試行を置いて選択する。終了後の記録が見えることに加え、詳細が閲覧制限付きに変わったときに履歴から情報が再表示されないことを確認する。
- コンテナクエリで操作欄の幅が切り替わる場合、サイドバーを含むレイアウトで対象コンテナの実幅が境界の直前・直後になるように測る。内側だけに横スクロールが生じると、ページ全体の幅は正常でも保存ボタンが欠ける。対象パネルの `scrollWidth` と `clientWidth` を比較し、初期表示で全体が見えるべきボタンは Playwright がクリック時に自動スクロールする前に `toBeInViewport({ ratio: 1 })` で確認する。
- 閲覧などの連続可視時間は、hook単体だけでなく実componentの本文DOM交換・編集・error fallback・source回復を通して確認する。loadeddataの過去の成功だけで現在の内容表示を推定しない。表示終了でobserver/timerが止まり、再表示の現在elementと新しい連続時間で再開すること、同instanceの既送信は重複しないことを観測する。
- tracked propertiesを使うqueryのhook testでは、render callbackが確認対象の`data`も読むようにする。`fetchNextPage()`の返り値とcacheには次pageがあるのに`result.current`が更新されない場合、testが`isSuccess`だけを読んで通知対象を限定していないか確認する。test内でquery resultをspreadして観測する方法も使える。先にcache・返り値・購読を照合し、製品へ`notifyOnChangeProps`の変更や強制rerenderを足さない。
- fetch mockを複数回使う場合はrequestごとに新しい`Response`を返す。同じResponseの再利用によるbody consumed errorを、APIのdecode失敗と混同しない。
- ReactFlowのfitは実containerの幅と高さ、positive寸法のResizeObserver通知、初回fitとzoom下限の全node boundsで確認する。寸法計算unitやmock wrapperだけで表示成功としない。wheel/zoom testは実際のpaneへ操作を届け、callback発火だけでzoom変更を判断しない。background refetchで選択・focus・読み位置・viewport transformが保持されることも変更範囲に応じて確認する。
- accessible nameは実際にfocusされるrole button wrapperで確認する。明示`aria-label`を持つwrapperの内側へsr-only文を足しても、そのnameの状態表現は更新されない。実browserのrole/nameとEnter/Space選択を確認し、HTTP mockでのUI証拠、実DB/API証拠、SR音声の確認を区別する。commit前のbrowser結果を最終headへ使う場合は、対象component・関連入力・fixtureの同一性を照合し、挙動を変えた範囲だけ再実行する。
- 開閉に伴って操作対象が行と見出しの間で切り替わる UI は、Enter と Space のそれぞれで、同じキーを続けて押して開閉できるか確認する。展開後にテスト側で `focus()` すると、操作できなくなった外枠にフォーカスが残る退行を見逃す。各操作直後の `document.activeElement` と展開状態を確認し、実ブラウザでは次のキーをそのまま送る。
- 幅変更後の長文スクロールを検証するときは、対象の表示領域が目的の寸法に達してからキーを送る。End と Home の往復は、各操作の完了を確認してから次へ進む。Chromium で実際に移動する場合は入力前に対象要素の `scrollend` を購読できる。末尾の可読性は識別文字列の DOM Range の各矩形が表示領域に縦横とも収まるかで判定する。幅の変化中や連続入力時の結果は別に記録する。

## 診断を出さない経路の回帰証拠

- Sentry等の捕捉0件は、client自体が無効でも成立する。fixtureのclient有効性とtransportを確認し、正常省略は0件、実不正入力の対照は固定reasonを1件捕捉する両方をassertする。実イベントを捕捉できる対照なしに「監視を汚さない」と判断しない。
- 診断fixtureはin-memory transportと送信前の破棄で外部通信を防ぎ、async処理には同じhubを結び付ける。fixture設定の不備と製品の未捕捉を分け、捕捉を成立させるために製品へ診断やguardを追加しない。

## 未確定要求とフォームの寿命

- URL から依頼を起動する画面で旧パラメーターを廃止すると、旧リンクだけを使う履歴テストでは自動送信の抑止を検証できなくなる。現役の起動パラメーターと旧パラメーターを含む会話から下書きを復元・編集し、ブラウザーの「戻る」で元の会話と有効な引数が残り、旧引数が消えることを確かめる。会話を閉じた後も編集内容と添付が残り、起動リクエストが手動開始前は0件、開始後は意図した宛先へ1件であることを確認する。
- 通信失敗後の要求を親stateが保持するUIでは、成功cleanupの判断がcomponent-local callbackやrefだけに依存していないか確認する。navigationの排他があっても、履歴移動やremountでcallbackだけ失われる経路は残り得る。通信失敗→別画面→元画面→同一要求の再送成功を実際に通し、送信元と無関係な下書きを保持することを確認する。
- 送信に伴う下書きは既存pending entryと同じ寿命で保持し、wire payloadと分ける。通常入力・初回自動送信だけがcleanup対象の下書きを持ち、カード等の別入力は持たない構成なら、本文比較や空callbackから送信元を推測せずに済む。空文字と情報なしは区別し、フォーム自身のcleanup callbackを親へ永続保存しない。新stateや専用送信protocolを追加する前に、既存ownerへ必要な情報を戻せるか判断する。
- 回帰では通常/初回入力の成功cleanupと、別入力からの再送で空/既存composerを保持する双方を確認する。再送payloadはrequest identityと本文の完全一致で比較し、文脈付加前の下書き復元、4xx後の再入力、owner変更による隔離も変更範囲で確認する。同一mountの成功だけをremount回帰の代用にしない。
- 同じ一覧で複数項目を並行保存できる場合、先に開始した A の失敗と後から開始した B の成功を、応答順を入れ替えて検証する。楽観更新が状態の版を変えずに回答の版を進めると、B が保持した一覧に失敗した A が残り得る。一括送信の表示件数、実際に渡した ID と版、部分送信前後に A の下書きを再保存するときの期待版を、確定済みの値と照合する。
- 送信や取消で項目が減るときは、操作前後の選択 ID、表示中の項目、フォーカス先、次のキー入力が作用した項目を比較する。楽観的に隠した行が戻る場合は、着地後の位置補正が動作している間に失敗応答を返し、復帰行が再び画面外へ押し出されないか確認する。

## Atomic file公開と独立processの競合回帰

- renameで公開するファイルはinodeが変わるため、書込排他には置換しないsidecarを使う。既存の排他dependencyと責務を再利用し、初回作成と不正内容の修復を同じlock取得後read→完成tempのatomic公開へまとめる。正常な既存値のfast pathまでlock必須へ広げるかは契約で判断し、別ownerのlockや新しいregistryへ責務を移さない。
- process間排他の回帰は独立processとisolated rootで検証する。並行開始はready signalを揃える。待機callerのrecheckは、parentが排他を保持し、callerのcritical boundary到達を非blocking lockのWouldBlockなどの同期信号で確定してから、parentが既知の完成値をatomic公開して解放する。全callerの返却値、disk、後続readの一致と、排他中に返却しないことを確認する。sleepだけの到達推定やprocess内Mutexで代用しない。
- ignored subprocess fixtureはparentからの実起動、終了code、有限timeout、失敗時のkill/waitとcleanupを確認し、top-levelのignored件数をPASSへ加算しない。旧bodyにtest-only到達信号だけを足したnegative controlで検証が退行を検出するか確認する場合は、旧挙動を変えず、保存した修正bodyを復元・照合して最終codeでfocused suiteを再実行する。negative controlの意図したFAILと環境failure、修正後PASSを別々に記録する。

## 対話 CLI の認証・承認・出力証拠

- login statusの結果には、実際に使ったHOMEとproviderの設定・認証directoryの条件を付ける。新しい空のdirectoryで未ログインでも、通常の利用環境が未ログインとは限らない。人間が現在のマシンでの検証を指定した場合は、通常環境のlogin statusを確認し、認証情報を読んだり複製したりせず、許可された既存ログインをCLI経由で使う。fixture・診断対象・cwdの隔離と、認証環境の隔離は別の条件として扱う。
- macOSでは空のHOMEへ切り替えると、通常環境で参照できる既定Keychainが見つからなくなり、認証保存の警告を起こすことがある。通常HOMEと試験HOMEでread-onlyの `security default-keychain -d user` を比較して環境差を切り分け、MacのKeychain reset・検索順変更・credentialの読取やコピーで試験を成立させない。通常HOMEを保ち、対応runtimeの専用config・履歴先・cwdを隔離する最小構成を検討する。認証launcherだけでなくstatus・adapter・tool shellも同じ条件で確認する。警告時は自分の認証processを止め、古い起動fileからの再実行もpauseする。
- runtime初期化が管理skillを同期する場合、初期化前後の変化と、最初のprompt前から会話終了後までの不変確認を分ける。履歴非保存のbaselineはsession作成前にも必要。差分の帰属を固定runtimeのcodeと観測で確かめ、外部更新や初期同期の失敗を記録し、都合の悪いpath・mtime・hashを比較から外さない。親の準備、本人のbrowser完了、CLI保存成功、別status成功、実会話の全assert成功を別々の証拠にする。
- 対話動作が仕様に含まれる場合、実TUIでargv・cwd・stdin/stdout/stderrの接続、実効sandboxとapproval policy、個別承認・拒否・終了を確認する。helper unitや非対話実行だけで代替しない。修復試験はsynthetic fixtureへ限定し、機密値や悪意ある診断文もsyntheticにする。設定の上書き試験には一時的な専用profileを使い、既存設定を変更せず、試験後に自分が作ったprofileだけを削除する。
- 対話CLIのstdinを起動script用heredocと共用しない。stdinからscriptを読むPythonからexecしても、CLIのstdinがPTYになるとは限らず、EOFやscript断片を認証codeとして読む誤試行を起こし得る。入力が必要な経路はfileからlauncherを起動して接続を確認し、codeは本人が正式な入力先へ渡す。失敗したAskの取消やpreflightの後に依存mutationを無条件実行せず、exit codeと返却stateをgateにする。
- macOSのPTY captureでは、最後のslaveを閉じてからmasterを読むと未読stdoutが失われた事例がある。子processの終了codeを先に保存し、slaveを保持したままmasterを有限timeoutでdrainしてからdescriptorを閉じる。出力が空なら同じ接続構成でecho等の最小再現を行い、capture不良と製品不良を分ける。対話中の修復証拠と、receipt JSON・終了codeの証拠はそれぞれ記録し、再試験が出力確認だけなら修復成功まで再確認したとは扱わない。

## 専用環境で Runtime の適用モデルを確認する

- `verification-env.py app --runtime` の起動直後に `No agents found` が出たら、専用 API の Dev Owner で `/v1/me/runtime-agents` を確認する。名簿が空なら、対象 head の `db/seed.sql` にある公開テスト用 Agent repo を明示し、専用 Team の Agent 作成 API で Agent を登録する。専用 Project に割り当てると、起動中の launcher が接続できる。環境・認証の準備には対象 head の `docs/reference/verification-env.md` を使う。
- モデル候補は実 Session で初めて観測される場合がある。対象の各 Agent で短い手動 Session を起動し、完了応答とモデル候補を確認してから Agents 画面で一括変更する。変更前後の Session ID を控え、各 Session の起動時要求、現在の config_options、画面表示を照合する。実行中のモデル変更は、開いたままのヘッダーへの反映と詳細に残る起動時要求を確認できる。

## 実 Session の添付を切り分ける

- macOS の Claude で再ログインを依頼する前に、Launcher が選んだ CLI と設定先で `auth status` を確認する。診断用の `env -i` で `USER` を落とすと、同じ HOME・CLI・CLAUDE_CONFIG_DIR でも未ログインと表示された例がある。通常起動時の USER を保持し、認証情報をコピーしない。
- 添付原本はターン終了時に消えることがある。実行中に配置先のモード・バイトを確認し、別途、社員の回答を workspace 外に保持した期待値と照合する。配置成功後の `session/prompt` が -32602 なら、送信型を実際にシリアライズして受信側の参照先と比べる。Serde の `rename_all = "camelCase"` で `_meta` が `meta` になると、Claude は `/_meta/aachatTurnInputDirectory` を読めない。他の runtime が成功してもこの経路は個別に検証する。

## Project HTML の同期と音声配信

- 新規ファイルを置いた直後は、旧ビルドを配信したまま `delivery.serving_current` が true を返すことがある。通常のファイル監視を通した検証では、期限を決めて HTML 一覧に目的のパスとサイズが現れ、配信が追いつくまで待つ。途中で 404 が出たら、当時の一覧と配信ビルド ID を記録し、更新後の同じ URL で結果を比較する。
- メンバープレビューと Share HTML の両方で、全量 GET の原本一致、`bytes=0-1` の 206 と先頭 2 バイト、HEAD の全長と空本文を確認する。既存音源の互換性を調べる場合は、旧版で同期したビルドを保持したまま配信側を切り替えた結果と、同じ版を再起動した結果を区別する。
- ブラウザでは目的の秒が `seekable` に入ること、`seeked` 時の位置、その後の `currentTime` の進行を順に記録する。直リンクは別タブの読み込みを待って再生の進行とダウンロードの有無を確認する。

## Harness Lab での待機登録と自動継続

- コマンド要約の部分一致は、ヘルプ表示でも成立し、長いコマンドでは末尾の引数を見落とす。待機登録を評価するときは、親 Session の待機グループに保存された種別と ID を、直接の子 Session や親自身が指定相手へ送った Ask と照合する。片方だけの登録、別担当、別の作成元、キャンセル済みの Ask を対照にする。
- 両方の登録と、一つのグループへの集約は別の条件。回答後の再開まで評価する場合は、対象の回答リビジョンと継続 turn の保存結果も確認する。
- macOS で隔離 PostgreSQL の初期化が失敗したら、後片付けの前に `initdb.log` を確認する。`shmget` が `No space left on device` を返した場合は `ipcs -m` の使用数と `sysctl kern.sysv.shmmni` の上限を照合する。上限到達時は他の環境を停止せず、空きが戻ってから再検証する。
