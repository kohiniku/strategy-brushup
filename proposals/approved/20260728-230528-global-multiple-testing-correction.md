# 多重検定補正をファミリー内N→累計試行回数Nに移行

**Priority:** high
**Labels:** approved, high-priority

## Summary
`compute_effective_min_sharpe()`の補正パラメータを、ファミリー内試行回数（N=25）から全ファミリー累計試行回数（N≒500）に切り替える。`knowledge.json`に`cumulative_trials`カウンタを追加し、adopt/reject問わず評価完了時にインクリメントする。Bailey & Lopez de Prado のdeflated Sharpe ratioが想定する「検定回数N」を正しく反映させることで、誤採用率を現状の15〜20%から5%以下に引き下げる。実装はS工数（半日〜1日）で完結し、アーキテクチャ変更は不要。

## Owner Review
最も期待値毀損が大きい「存在しないアルファを採択する」問題への直接対処。20ファミリー×25回の並行検定を25回とみなしてdeflated Sharpe閾値を計算しているのは統計的に誤りであり、N=25→N=500への修正で閾値が大幅に上昇し、統計的に有意でない戦略がゲートを通過する確率が構造的に低下する。誤採用1件あたり計算資源・レビュー工数・ライブ損失の三重コストが発生するため、この修正のROIは全改善項目中で最大。戦略的優先度は最高クラス。提案が自ら指摘する通り、ファクター汚染問題よりも先にこちらを修正すべき。

## Maintainer Review
変更点が極めて限定的で明確：(1) `knowledge.json`スキーマへのカウンタ追加、(2) `compute_effective_min_sharpe()`呼び出し側の引数差し替え1箇所、(3) 評価完了パス共通部へのカウンタ増分1行追加。関数シグネチャ変更なし、アーキテクチャ変更なし。回帰リスクは`knowledge.json`の旧フォーマット読み込み時のみで、フォールバックを`cumulative_trials=0`とすれば既存ファイルとの後方互換が保たれる。

**工数: S（半日〜1日）**

技術的ブロッカーなし。初回起動時の`cumulative_trials`初期値として、過去のreview件数を`knowledge.json`の既存データから推定可能であれば設定しておくと統計的連続性が向上する（任意）。

## Implementation Notes
1. `knowledge.json`のスキーマに`"cumulative_trials": 0`を追加し、`load_knowledge()`の初期化処理でキー欠損時に`0`で補完するフォールバックを追加する
2. `save_knowledge()`呼び出しの直前（adopt/reject分岐の共通手前）に`knowledge["cumulative_trials"] += 1`を1行追加する
3. `compute_effective_min_sharpe()`の呼び出し箇所（adopt/reject判定部）で第1引数を`N_family`から`knowledge["cumulative_trials"]`に差し替える（関数シグネチャ自体は変更不要）
4. `cumulative_trials`を`0`で初期化した場合、最初の評価でN=1になり閾値が低すぎる問題が発生する可能性があるため、最小値をclampするかN=`max(cumulative_trials, N_family)`とするガードを検討する
5. 変更前後の`compute_effective_min_sharpe()`の返り値をテストケースで比較し、N=500時の閾値上昇が期待通りであることを確認する
6. 既存`knowledge.json`ファイルをマイグレーションするスクリプトまたは起動時自動補完ロジックを追加する
