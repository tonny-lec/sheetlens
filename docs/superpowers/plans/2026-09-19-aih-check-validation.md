# AIH による check オプション検証

1. 既存の questions、answered_ids、unanswered を使う。
2. CLI に opt-in Boolean を追加し、表示後に終了コードを選ぶ。
3. CliRunner と実 CLI で既定互換性、全回答、旧 alias、不正回答、無書き込みを確認する。
4. AIH の Prompt と Context を各 2 水準で独立に変え、同じ基準で結果を評価する。
5. 検証結果を残す。AIH 本体は変更しない。

設計案は CLI 内の終了条件と CheckSummary による分離を比較した。独立した 2 件の設計確認は既存データを使う CLI 内の条件を選択した。後者には追加の利用者がいない。
