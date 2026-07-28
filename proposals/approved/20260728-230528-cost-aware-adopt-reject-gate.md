# 取引コスト考慮後Sharpeをadopt/rejectゲート判定基準に昇格

**Priority:** high
**Labels:** approved, high-priority

## Summary
現行のadopt/rejectゲートはコストゼロのバックテストSharpeを判定基準にしており、高ターンオーバー戦略（SMAクロスオーバー・RSI平均回帰等）がコスト考慮後に実運用でSharpe大幅毀損するという構造的欠陥がある。`evaluators/`のリターン計算にターンオーバー連動コストモデルを組み込み、`autonomous_loop.py`のゲート判定基準をコスト考慮後Sharpeに切り替え、`strategy_review.py`の既存`COST_BOUND_DELTA`をハードゲートに昇格させる。偽陽性（false adopt）率を推定40〜60%削減し、バックテスト-ライブSharpe乖離を±0.8から±0.2以内に圧縮する。

## Owner Review
採用後にライブで死ぬ戦略を量産するという、フレームワーク全体で最もコストの高い失敗モードへの直接対処。現行の`MIN_SHARPE_BASE=0.5`という低閾値のもとでコストゼロSharpe=0.6の戦略が採用されライブで-0.2になるケースは構造的に防げておらず、この欠陥を放置したまま探索空間を拡大しても偽陽性の量産にしかならない。優先順位は全改善項目中で最上位クラス。期待効果（偽陽性40〜60%削減、年率+3〜8%の機会コスト回収）は保守的に見ても採用確定レベル。`COST_BOUND_DELTA`がすでに診断フラグとして存在しているため、実装はゼロからではなく既存ロジックの昇格で済むのも評価ポイント。

## Maintainer Review
4ステップの実装計画が明確で、変更対象ファイルも特定済み。ターンオーバー連動コストモデル（往復5〜15bps＋スリッページのパラメータ化）の定義が最初のマイルストーンで、これが完了すれば後続のゲート条件変更は機械的に進む。最大のリスクは既存テストの期待値更新で、コストゼロSharpeを前提としたテストケースを全数洗い出しておく必要がある。CV+bootstrap LCBパイプラインの入力をコスト考慮後リターンに差し替える形なら最小変更で収まる。

**工数: M（1〜2日）**

技術的ブロッカーなし。ターンオーバー計算ロジックが`evaluators/`に存在しない場合は追加実装が必要だが、計算自体は単純。

## Implementation Notes
1. `evaluators/`にコストモデルモジュールを追加（または既存モジュールに統合）：ターンオーバー率を入力とし、往復コスト（デフォルト10bps）＋スリッページ（デフォルト5bps）を返す関数を定義。コストパラメータは設定ファイルで上書き可能にする
2. `evaluators/`のSharpe/IR計算関数の入力リターン系列をコスト考慮後に置き換える（`raw_returns - cost_per_period`形式が最小変更）
3. `autonomous_loop.py`のadopt/reject判定条件を`sharpe_gross >= MIN_SHARPE_BASE`から`sharpe_net >= MIN_SHARPE_BASE`に切り替える
4. `strategy_review.py`の`COST_BOUND_DELTA=0.3`を診断フラグからハードreject条件に昇格：`sharpe_gross - sharpe_net > COST_BOUND_DELTA`の場合は即時reject
5. 既存テストを洗い出し、Sharpe期待値をコスト考慮後の値に更新する
6. SMAクロスオーバー・RSI平均回帰等の高ターンオーバー戦略でリグレッションテストを実施し、修正前後のadopt/reject判定の変化を記録する
