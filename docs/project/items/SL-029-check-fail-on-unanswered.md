---
id: SL-029
title: check の未回答質問による失敗オプション
status: in_progress
priority: P2
type: enhancement
milestone: M4
depends_on: []
touches:
  - src/sheetlens/cli.py
  - tests/test_check_e2e.py
  - tests/test_cli.py
  - README.md
  - docs/qa/2026-09-19-aih-validation.md
  - .audit/aih-validation-2026-09-19
owner: Codex
---

# SL-029 check の未回答質問による失敗オプション

## 背景と根本原因

check は未回答数を表示するが、未回答が残っても成功する。CI で回答完了を判定する opt-in の終了条件を追加する。

## 根拠

src/sheetlens/cli.py の check は解決済み answered_ids から未回答数を計算して表示する。

## 受け入れ条件

- [x] 通常の check の終了コードと表示を維持する。
- [x] --fail-on-unanswered で未回答があると 1、全回答済みと質問なしでは 0 を返す。
- [x] canonical ID、旧 alias、空回答、対象不一致の解決を維持する。
- [x] check はプロジェクト内のファイルを変更しない。
- [x] 不正データの既存エラー処理を維持し、全テストと lint を確認する。

## 対象外

AIH 本体の開発、JSON 出力、既存の質問解決ロジックの変更。実験中の commit、merge、push はしない。

## 実装計画

[検証計画](../../superpowers/plans/2026-09-19-aih-check-validation.md)。親ワーカーが 2x2 の実行と管理状態を所有する。

## 完了証拠

採用版は全体テスト 511 件、独立した実 CLI テスト 11 件、ruff、diff check を通過した。検証結果は [AIH 実機検証](../../qa/2026-09-19-aih-validation.md) に記録した。検証用 branch の未コミット変更として保持し、finish workflow と main 統合は行わない。status は authoritative な done と区別して in_progress を維持する。
