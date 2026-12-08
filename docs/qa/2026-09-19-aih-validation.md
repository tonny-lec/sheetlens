# SheetLens による AIH 実機検証

2026-09-19 に実施した。AIH の開発は行っていない。

## 結果

AIH 経由の実 Codex 実行で `sheetlens check PROJECT --fail-on-unanswered` を追加した。未回答があれば終了コード 1、全回答済みまたは質問がなければ 0 を返す。通常の check、診断、回答 ID 解決、読み取り専用動作を維持する。

Prompt と Context の 2×2 の全条件が、外部の同一受け入れテスト 11 件を通過した。各条件の全体テスト、ruff、管理状態検証、diff check も通過した。品質の差はこの課題では検出できなかった。Prompt と Context の差を記録して比較する経路は利用できた。

## 出発点

- 検証方針は [Cursor のロードマップ検討](https://cursor.com/agents/bc-78bfbf0e-0706-4dd9-9a06-4290f5548c72?app=files) を参照した。
- 元の AIH checkout は `73b9fb33da7fd4957824ac76d923d1a6d8638b87`。変更しなかった。
- 実行対象は取得時点の remote main `7b3fd5259636b3c74c984baa62bc502a96f3ec43`。一時 checkout の既存実装を使った。AIH source、PromptModule、Preset は変更しなかった。
- SheetLens の元 HEAD は `82c8be8c886bd7a5358f80856b656107c71b4fbe`。既存の未追跡 `.DS_Store` は保持した。
- 共通の実験 baseline は `030dc8b`。元 HEAD に SL-029 の課題、計画、backlog だけを加えた一時的な commit。製品コードは元 HEAD と同じ。
- Python 3.12.14 と `openai-codex==0.154.0` を一時環境に導入した。既存の ChatGPT 認証を使用した。
- AIH の通常テストは 62 passed、1 skipped。別実行の `AIH_CODEX_SMOKE=1` は通過した。SheetLens の変更前は 504 passed、ruff と状態検証も通過した。

## 実験条件

全条件で `implement` Preset、同一 goal、同一コード・課題 baseline、`gpt-6-astra`、effort `medium`、service tier `priority`、sandbox `workspace_write`、approval `auto_review` を指定した。変更許可は CLI、2 つのテストファイル、README の 4 ファイルに限定した。実装を生成したのは AIH の CodexExecutor。親は外部検証と採用判断を担当した。

| 条件 | Prompt | Context | Run | 全体テスト | 共通 CLI テスト | SDK 記録時間 |
|---|---|---|---|---:|---:|---:|
| A | implement | 基本 | run_20260919T123220Z_c2a6ddbb | 511 | 11/11 | 77.067 秒 |
| B | implement + backward-compatibility | 基本 | run_20260919T123406Z_0d201233 | 513 | 11/11 | 115.562 秒 |
| C | implement | 基本 + 追加 | run_20260919T123603Z_f61c89c9 | 530 | 11/11 | 64.628 秒 |
| D | implement + backward-compatibility | 基本 + 追加 | run_20260919T123708Z_88f20537 | 510 | 11/11 | 63.753 秒 |

基本 Context は README と CLI の `workspace.files` 参照。追加 Context は既存の question_ids.py と test_check_e2e.py を `/bin/cat` で取得した `command.output` の inline snapshot。追加 Context の内容は C と D で同じ。

4 条件はそれぞれ独立した clone で直列実行した。絶対 cwd は異なる。この差は `aih compare` が分離して報告した。全条件で workspace 全体を読むことは可能なので、追加 Context は情報へのアクセス制限ではなく、明示的な提示方法の差である。

各条件 1 回のみ。順序、cache、非決定性、ambient な Codex 設定と memory の影響は除去していない。時間差を Context の効果や費用差と解釈しない。テスト件数は各エージェントが生成した数であり、件数の多さを品質得点にしていない。直接 Codex を使う ad-hoc baseline との比較も今回は行っていない。

## 検証と採用

共通テストは実装候補を読まずに別ワーカーが用意した。実 CLI を subprocess で起動し、終了コード、固定の未回答数、診断、ファイル内容を検査する。変更前は 1 passed、10 failed となり、新オプションを認識しない終了コード 2 で失敗した。候補はすべて 11 passed。

検証対象は通常動作、未回答、全回答、質問なし、canonical ID、旧 alias、内容なし回答、対象シート不一致、未知 ID、不正プロジェクト。各 check 呼び出しの前後でプロジェクト内ファイルの byte 列を比較した。

独立レビューと親の確認で A を採用した。4 条件とも本体の終了条件は同じ意味になった。A は通常実行と 2 モード比較のテスト helper が分かれており、保存済み alias とメモリ内 alias の成功も確認する。最終採用版には D の「質問が 0 件なら警告があっても成功する」検査だけを移した。A〜D の元の成果物は変更していない。

設計とレビューは同じモデル系統で行った。異なるモデル系統によるレビューは未実施。コメントレビューに修正指摘はなかった。

最終採用版を SheetLens の `codex/aih-validation-check` branch に未コミット変更として配置した。配置先でも全体 511 件、実 CLI 11 件、ruff、管理状態検証、diff check が通過した。結果は `selected-verification.json` と `delivery-verification.json` に保存した。検証目的のため finish workflow、main 統合、remote push は実行しない。SL-029 は受け入れ確認済みの `in_progress` として記録し、authoritative な done と区別する。

## AIH で確認できたこと

- H1 の限定的な証拠。既存の versioned PromptModule を変更せずに実装課題へ再利用できた。品質改善の証明ではない。
- H2 の記録経路。A/B と C/D では Prompt 差、A/C と B/D では Context 差を比較できた。Runtime の指定値と開始時点の Git HEAD は同じで、cwd の差は別欄だった。共通テストの結果は同点。
- H3 の限定的な証拠。同一 A の失敗前後の execution digest は一致した。変更後 workspace での replay は digest mismatch により終了 2、共通 baseline を指定した replay は終了 0 となり、元の execution digest を維持した。これは入力設定の再構成であり、モデル出力の再現性ではない。
- 既存 evaluator は全成功条件で `result.status=pass` と `human.pending=pending` を返した。`all_passed=false` は人間評価未入力による。ここでの受け入れテスト合格と AIH 内の評価完了は別の事実である。

## 次に検討する AIH の変更

以下は検証に基づく提案であり、実装していない。

1. **失敗 Run の CLI 終了コードを修正する。** 最初の A は `usageLimitExceeded` で result.status が failed となり、`aih run` は Run ID だけを表示した。この保存済み失敗結果を executor の戻り値にした追加の CLI 再現試験で、終了コード 0 と execution_failed の組み合わせを確認した。この追加試験は Codex を呼んでいない。自動呼び出し側が成否を誤認するため、最優先の不具合候補。証拠は失敗 Run の result.json、events.jsonl、A.log、failed-exit-reproduction.json、reproduce_failed_exit.py。
2. **固定コマンドの評価結果を Run に結び付ける。** 本検証では pytest、実 CLI、ruff、scope の結果を外部 JSON とログへ手動で対応付けた。次の追加機能は利用者が指定した固定 argv の `command.check` 1 種を候補にする。argv、cwd、対象の Git/diff fingerprint、終了コード、stdout/stderr を証拠として保持する。モデルが生成したコマンドをそのまま評価器として実行する設計は採らない。
3. **再評価履歴は必要性を次の実験で確認する。** `evaluation.json` は単一ファイルで、人間の判断入力も今回は未実装のまま。直ちに evaluator 群や ExperimentSpec を増やす根拠にはしない。

`aih compare` は今回の Prompt、Context、cwd の区別を行えた。新しい orchestration、Jev、第二 Executor、UI を追加する必要性はこの実験では確認できなかった。

## 証拠と再実行

証拠は SheetLens の `.audit/aih-validation-2026-09-19/` に保存した。specs、全 Run、4 条件の patch、比較 JSON、検証ログ、環境一覧、decision log、独立受け入れテストを含む。元の一時作業領域は `/private/tmp/aih-sheetlens-validation`。

SheetLens の依存を用意した環境で、保存した受け入れテストを次のように実行できる。

```sh
SHEETLENS_CANDIDATE="$PWD" uv run python -m pytest -q .audit/aih-validation-2026-09-19/acceptance/test_check_contract.py
uv run pytest -q
uv run ruff check .
uv run python scripts/check_project_state.py check
git diff --check
```

AIH の Run に記録された workspace の絶対パスは元の実験パスである。replay 時は保存した baseline の同一ファイル内容を用意して `--cwd` を指定する。再実行は新しいモデル呼び出しとなり、同じ出力を保証しない。

Model the Domain に従い、既存の questions と answered_ids を維持した。Build the Lever と Test Behavior, Not Implementation に従い、全候補へ同じ実 CLI テストを適用した。Prove It Works に従い、エージェントの完了報告とは別に成果物を検査した。

監査上の制限として、現在進行中の親タスクの turn は履歴 API から items を取得できなかった。前の完了済み turn の失敗実行と smoke は item ID 付きで照合した。現在の作業は保存済み Run events、ログ、diff と照合した。詳細は transcript-audit.json。

decision log には作業後に記録した行がある。初期の仮 timestamp は追記で訂正した。全判断をリアルタイムに記録した履歴ではなく、実行証拠に基づく再構成を含む。最終レビューでもこの制限と異系統レビュー未実施を確認した。
