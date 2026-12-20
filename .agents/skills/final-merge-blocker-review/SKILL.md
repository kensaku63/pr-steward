---
name: final-merge-blocker-review
description: 実装後、重大な問題が残っていないか確認する。Use before delivery or when assessing remaining merge blockers.
---

# Final Merge-Blocker Review

最終差分について、目的の達成、回帰、重大な欠陥、必要な検証、残リスクを確認する。任意の改善を探し続けず、重大な問題がなければ delivery へ進む。

実装 Session が最終レビューから delivery・結果報告まで担当する。自分で確認してよい。独立評価が有効なリスクや設計判断には、その Session から reviewer を使い結果を評価する。起動元 Session に最終判定や再統合を戻さない。委譲する場合は対象 commit、diff、目的、承認範囲、検証証拠を渡し、指摘の証拠と影響を求める。

問題があれば原因と修正の比例性を評価する。自分の修正が作った不具合も承認範囲内なら直してよい。修正を重ねて複雑さが増すなら削除・再設計も検討するが、nonce、CAS、fence などの技術名で停止しない。権限や製品判断の境界は `$AA_AGENT_DIR/knowledge/human-approval-policy.md` に従う。

必要な検証は repo の runner と CI 定義から選ぶ。PR checks が検証していない重要な範囲を見落とさない。既存の同一 commit の証拠を利用し、変更・失敗・未解決の疑問がある範囲を追加検証する。

検証が進まない場合の参考:

- 環境不在という報告は、慣用的な port / env ではなく repo の正本 runner で確かめる。
- timeout は待機前の decode、fixture、早期失敗も調べる。根拠なく timeout や assertion を緩めない。
- 流れる表示のmotion確認はreduced-motionを明示的に無効にし、computed animation、実DOMのclass、getAnimations()、本文冒頭・senderのbboxとopacityを表示開始から測る。fake timerや描画件数だけではCSSが動いた証拠にならない。styled-jsxのselectorがscope classを要求しているのに実要素にそのclassがない事例ではanimation:noneになった。実際の不一致を確認してからstyleの適用を修正し、global selectorを使う場合はclass/keyframeの衝突がないことも確認する。表示待ち中と表示開始後の寿命を分け、burstで最低可読時間を失わないことを検証する。
- zoomのUI fixtureではfieldだけでなくviewportとの交差、宛先・終了・送信control、静止本文のscroll先を確認する。bodyのCSS zoomだけではdvhのlayoutが拡大し、field内に収まる本文でもviewport下端の外に配置されることがある。半分のCSS viewportと2倍pixel densityを使う確認はzoom相当のresponsive layout evidenceであり、OS/browser zoomを操作した証拠ではない。fixtureの縮尺・viewport・pixel density、実測時刻を記録し、sampleを厳密な4秒などの境界へ丸めない。
- 通知本文と拒否controlの実提示は、DOM接続・viewport内の矩形・IntersectionObserverのintersectionRatio=1だけで確定しない。sticky/fixed headerが本文を覆う場合があるため、開始要求時点の本文/controlの矩形、ancestor clipping、viewport screenshot、必要な位置のhit-testを合わせて確認する。提示前通信0→scroll後の読める本文と操作可能なcontrol→初回開始を実browserで固定する。短いviewportでheaderを除く領域に本文/controlが同時に収まらなければ、判定を緩めず既存layoutを自然にscrollできる最小調整を検討する。全asideの可視やbuttonのclick成功だけを本文の可読性の証拠にしない。
- Dialogのkeyboard testは初期autofocus先のfocusを確認してからTabで対象へ進み、対象focusをassertしてSpace/Enterを入力する。表示直後のprogrammatic focusは遅れて走るautofocusに奪われることがある。checkboxが未選択ならtrace・失敗画像・実focus先を照合し、test操作の競合を製品の不具合と混同しない。根拠なくUI guardや固定sleepを追加しない。
- touchで読む必要があるoverflow領域は、scrollTopの直接代入だけで操作可能と判定しない。ChromiumではhasTouchとCDPのInput.dispatchTouchEventで実入力を送り、描画frameを挟んだtouchMove後のscrollTop変化、通知の保持、actionのtapを確認できる。移動中の通知はlocatorのtapなどでactionabilityを待ってから座標を取得する。Sonner 2.0.7ではtoastのtouch-action:noneとpointerによるswipe処理がタイトルのscrollに干渉し、pan-yだけでは解消しない例がある。installed実装と入力を照合し、必要ならscroll内容内のpointerdown伝播を止める最小修正を検証する。エミュレーションの成功を実機touchやSafariの証拠にはしない。
- Base UI SelectのoptionへfireEvent.clickしても選択が変わらない場合は、installed implementationのhighlight条件を確認する。highlightされたoptionだけをcommitする実装では、mouseMoveで対象をhighlightしてからclickし、triggerの選択値更新をassertする。optionの存在やclick発火だけで選択成功と扱わず、製品へguardや固定sleepを足さない。
- 読み取り結果に名前や ID を追加するときは、同じ取得処理を使う公開リンクやエクスポートまで呼び出し元をたどる。本文・タイトルにない固有の値を保存し、同じレコードを所属者・共有閲覧者・認証なしの公開リンクから実際に読む。所属者に値が出ることを対照に、各経路で追加項目の有無と、発話者など既存欄の正確な表示を検査する。新しいキーを省略しても既存欄から値が伝わることがある。
- DB regressionのfixtureは現行enum・CHECK制約・HTTP error変換に合わせる。設計文中の呼称からroleやstatus codeを推測しない。immutableなowner/identityは初回INSERTで正しく設定し、fixtureを後から移動するために保護制約を迂回しない。fixtureの準備失敗と製品の退行を分ける。
- Web mockやcomponent testが通っても、別言語のserverが同じfixtureを受理する証拠にはならない。公開物・schema・bundleを扱う場合は、実際に表示するfixtureをtest-onlyでexportし、同じpath/content/listing/reasonsをproduction validatorへ渡す。別コピーやTS製validatorで代用せず、manifest内の値・参照file・画面の掲載文の一致も検査する。一般的なJSON Schema keywordでも製品の限定schemaでは未対応のことがあるため、fixtureを実契約へ直し、demoを通すためにvalidatorを緩めない。明示実行のbridgeは入力不在をFAILにし、通常実行のignoredと実行成功を分けて記録する。検証専用のproduction API/stateは追加しない。
- 共通受付へ現在認可やreplay検査を移す場合は、呼出元のsource guard・Workflow・queue mutationも含めて実lock順序を確認する。facts取得がProjectをlockすると、既存のTeam→Project guardを後へ移すだけで逆順になる。receiptを先読みする場合もSELECTのrow lockを確認し、不変fieldsと既存の受付直列化が成立するなら非lock読取を検討する。先読みだけでreplay成功を確定せず、必要な現在認可はreceiptを返す前に検査する。
- aachat の DB preflight 成功後、全件が初回接続で PoolTimedOut になり cleanup も接続拒否なら、まず同じ host・port に pg_isready で到達できるか確認する。ローカル PostgreSQL が応答しないときは、共有サーバーを操作せず、一時ディレクトリと専用ポートで loopback 限定の PostgreSQL を起動できる。コマンド単位で `AACHAT_SERVER_INTEGRATION_DATABASE_URL="postgresql://postgres@127.0.0.1:$port/postgres"` を設定し、同じ Rust wrapper・DB runner・テスト条件で再検証する。runner の clone・template 削除と専用サーバー停止を確認し、初回の cleanup 成否とは分けて記録する。
- DB suiteのPoolTimedOutや通知待ちtimeoutは、同時wrapperの接続競合、shared DBを横断するdispatcherとfixture別EventRouterの混在も調べる。根拠がある場合はwrapperを独立実行し、fixture間だけtest threadsを絞って再検証する。test内部のspawn・DB lock barrier・assertionは維持し、並列suiteのFAIL、独立実行のPASS、base比較を別の証拠として残す。独立実行の成功だけで製品raceや既存flakeを断定しない。
- aachatのdoctor codeなど利用者向け診断を追加・変更した場合は、workspace repoの `dev/scripts/support-contract-README.md` に従い既存routingとCLI/Webの生成契約を確認する。リンク先procedureと実際のnext_actionを照合し、generator・`--check`・mutation suiteで検証する。code登録漏れは自身の統合契約漏れとして修正し、新しいrepair routeを自動で増やさない。
- 複数の worktree で Rust を検証するときは、それぞれの既定 target か固有の `CARGO_TARGET_DIR` を使う。共通 target では別 worktree でビルドしたテストバイナリが再利用されることがある。混用に気づいたら個別の target で再ビルドし、検証対象の commit と実行されたテスト名・件数を照合する。
- filtered test は実行された名前・件数を確認し、0件成功を検証証拠にしない。

audit に対象 commit、検証結果、未確認範囲、blocker の有無と根拠を残す。未実行は PASS ではないが、対象外の検証まで一律に blocker としない。必要な証拠が不足する場合は未完了を明示する。push は `pr-push-safety` を参照する。

未完了なら `$AA_AGENT_DIR/knowledge/github-pr-operations.md` の「対応中の扱い」に従う。修正・検証が可能な間や CI・実機・先行版の反映待ちは、新しい判定ラベルを付けず、未検証の `pr-steward` を外す。担当と再開条件を記録して追跡する。既存の停止ラベルの解除条件は維持する。

結論が出たら同手順の「判定ラベル」に従う。

- **自動マージ可（`pr-steward`）**: 目的達成・blocker 0 件・必要検証と CI が最終 head で完了・人間判断や未達の先行条件なし。修正した場合は push と 4 OID 一致の確認後に `pr-steward` を付ける。修正不要なら push を作らずに付ける。完了時のマージが明示的に委任された対象では、同じ Session で付与直後に Project の手順に沿ってマージと結果確認まで行う。
- **人間確認待ち（`needs-human`）** は人間にしかできない判断・操作・情報提供が必要なとき、人間の明示保留、機密混入疑いに限る。`$AA_AGENT_DIR/knowledge/human-approval-policy.md` に従い、重複質問を避け、回答後の再開を手配する。停止時は `pr-steward` を外し、理由と解除条件を PR にコメントする。機密混入疑いは公開せず値を伏せた Project Ask のみとする。
- **却下・自動マージ不可（`do-not-merge`）**: 未解決の P0/P1、自動修正上限超過、価値に対して不釣り合いな複雑さ・patch-on-patch、必要な検証が成立しない等、このままマージすべきでない場合。`do-not-merge` を付与し、`pr-steward` があれば外し、GitHub PR コメントへ理由と再提出条件を投稿する。
