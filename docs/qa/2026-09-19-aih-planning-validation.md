# SheetLens による AIH planning live-run 検証

2026-09-19。依頼元は [Cursor の最後のチャット](https://cursor.com/agents/bc-378bf043-f876-4795-8516-c2c0246a3d41)。latest main で同一 planning task を実 Codex に2回実行し、Prompt 1箇所の差を Run artifacts で説明する検証を行った。AIH と SheetLens の機能開発は行っていない。

## Task

- AIH は `d518cff95a95a274b10c89d9c1ffdf8aabc504e8`。隔離 clone を使用した。
- SheetLens は `82c8be8c886bd7a5358f80856b656107c71b4fbe`。同じ clean clone `/private/tmp/sheetlens-plan` を2回使用した。元 checkout の前回の未コミット変更は含めず、保持した。
- SL-025「入力規則 IR の意味情報完全化」の planning。IR、reader、依存解析、Markdown、永続 JSON にまたがる既存課題なので、互換性の考慮を観察できる。
- 成功条件は live Run の完了、構造化出力のスキーマ適合、意図した Prompt 差のみ、固定条件の一致、実イベントの保存と読み取り。

## Baseline

Ad-hoc Codex との比較は未実施。この記録の A は AIH の plan preset であり、非 AIH baseline ではない。Follow-up Prompt なし。

共通 Context は `workspace.files` による SL-025 の課題文書1件。実行中のファイル参照は Codex に任せた。モデル `gpt-6-astra`、effort `medium`、service_tier `priority`、sandbox `read_only`、approval `auto_review`。SDK は `0.154.0`。`aih run` を2回使い、rerun や smoke は使っていない。

## Harness Variant

|項目|A|B|
|---|---|---|
|Run|run_20260919T145148Z_0fd063d5|run_20260919T145334Z_a4144120|
|Prompt|plan preset|plan preset + lens/backward-compatibility@1|
|result.status|pass|pass|
|schema.validate|pass|pass|
|structured_output|object|object|
|events.jsonl 行数|2992|3322|
|完了 commandExecution 数|7|7|
|workspace 前後|変更なし|変更なし|

A の execution digest は `sha256:22f57cda200693cb4b3e4d69e1454677afccb93e09d4d5fdb7400ea4b36800c2`。
B は `sha256:9e6db16ee6311fe6541775a9de7f0112fde4404d1e57b87d2e892be77dbf0b67`。

人による内容確認相当の親エージェントレビューでは、両出力を全文読み、現行 ValidationRule、read_validations、dependency_edges、Markdown と照合した。両方とも formula2/operator の欠落、既存 list 解決維持、SL-028 の名前スコープとの境界、実 XLSX からの伝播検証を含む。B は rollback 時の追加情報消失、古い raw JSON から失われた情報を復元できない点、元 XLSX の再抽出、外部の厳格な JSON consumer をより明示した。A にも旧 JSON 互換性と多くの具体的な回帰項目がある。別モデルの blinded judge は実施していない。

## Comparison

仮説は、互換性 lens が永続データ・利用側・rollback の論点を明示させ、AIH がその入力差を記録できること。意図した変更は modules 配列への1件追加のみ。A/B の goal、schema、runtime、Context、cwd は同じ。

`compare.json` は Prompt の追加1件、Context の追加・削除・変更なし、runtime と executed_runtime の差なしを示す。cwd は同一。AGENTS.md digest は両方 `sha256:f5e3041b0d762a6a3787bd170163b40958a54be25222b2f1fb2dc40106beb8f6`。workspace before/after の差もない。`verify.py` でこれらと両 Run の schema/status を assert した。

Quality difference は記述的観察だけで、1試行ずつから優劣や因果効果を断定しない。schema pass は計画の正しさを保証しない。

Control / observability は、live Run → structured output → deterministic evaluation → compare → raw events の経路を実証できた。ただし agents_md_digest が追跡するのは cwd 直下の AGENTS.md であり、全 ambient instructions の完全な指紋ではない。

## 発見した問題

1. 同梱 `schemas/change-plan.v1.json` のままでは live Codex が `invalid_json_schema` で拒否した。properties にある `files_to_inspect` と `files_to_change` が required に含まれていない。失敗 Run は `run_20260919T145117Z_a5404402`。CLI 終了コード1を確認したため、前回の failed-run exit0 問題はこの経路で修正確認済み。成功2 Run は全 properties を required にした同一 inline_schema を Composition に指定した。AIH の同梱ファイルは変更していない。これは出荷済みスキーマの実利用上の不整合であり、今後の修正候補。
2. 両エージェントで `uv` が見つからず状態チェックが exit127。B の python3 代替は PyYAML 不足。親は事前に既存 SheetLens venv の Python で state checker を実行し exit0 を確認したが、それをエージェントの成功と混同しない。計画生成とスキーマ適合は成功しても必要コマンドの利用可能性は別である。
3. events.jsonl で両者が `/Users/tonny/.codex/memories/MEMORY.md` を読んだことを確認した。明示 Context 外の参照元がある。今回の順序実行・既存 ambient instructions・継承ブランチ名を含め、厳密な盲検環境ではない。Domain Model として宣言 Context と実際の参照履歴を区別する必要がある。
4. 構造化出力の files_to_change は文字列配列として適合するが、説明文や複数パスを含む要素がある。ファイルパス一覧として機械利用する場合の意味的契約までは現スキーマが検査しない。

## Next experiment

次の候補は同梱 schema の SDK 適合確認と、ambient memory・実行環境を記録する leakage audit。次の開発内容はユーザー判断に委ねる。今回は AIH の修正、grader、実験エンジン、SheetLens SL-025 の実装には進んでいない。

## 証拠と再確認

証拠フォルダは `.audit/aih-planning-2026-09-19/`。`A.yaml`、`B.yaml`、`compare.json`、`verification.json`、`verify.py`、3件の `runs/`、元 schema、実行ログを保存した。`runs/` の各 composition.json と resolved-execution.json は実行時の入力を保持する。

保存先で `python3 verify.py` を実行すると、保存済み成果物の条件を再確認できる。AIH checkout に Runs を配置した場合は `aih evaluate RUN_ID` と `aih compare RUN_A RUN_B --json` で再評価できる。新たな live 実行には Codex 認証、SDK、同じ repository snapshot と cwd の設定が必要。

poteto-mode の Prove It Works に従い、実際の Run、CLI 終了コード、events.jsonl、比較 JSON を検証した。Eval playbook の異モデル候補・blind judge は今回は固定モデルによる harness 観測が目的のため省略し、品質改善の主張は行わない。
