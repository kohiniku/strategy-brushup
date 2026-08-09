# Adoption Gate: Family Deduplication, Independence Check, and Anomaly Filter

**Priority:** high
**Labels:** approved, high-priority

## Summary

15本の採用済み戦略のうち9本が同一ファミリー（GMM系）に集中し、さらに少なくとも2本が偽アルファの強い疑いがある（val Sharpe 5.48のlookaheadプロファイル、val/holdout完全一致のリーク疑惑）。採用ゲートにファミリー重複排除・相関ベース独立性チェック・病理値フィルタを追加し、ブックの質的な信頼性を回復する。後続の全改善（OOSモニタ等）の前提条件となる最優先タスク。

## Owner Review

現状の採用済み15本は実質1ベット（GMM系クラスター）に集中しており、ポートフォリオとして機能していない。最良評価の戦略（val Sharpe 5.48）はissue #65で既に指摘されたcross-asset lookaheadバイアスの典型プロファイルであり、これが「最良」として残っていること自体が意思決定全体を歪める。val/holdout完全一致エントリも独立した検証区間が機能していないことを意味し、両者ともに採用ゲートでブロックされるべきだった。本提案の戦略的価値は「実アルファ数の増加」ではなく「採用済み戦略が実際のアルファであるという信頼の回復」にある。これなしにはOOSモニタも後続の自律改善ループも意味をなさない。有効ベット数が1〜2本から4〜5本に増えれば、単体Sharpe 0.7〜1.0でも合成Sharpe 1.4〜1.8が理論上達成可能。

## Maintainer Review

対象3ファイルと実装ステップが明確に定義されており、既存のゲートアーキテクチャの延長で実装できる。リターン相関計算（閾値0.7）、ファミリーキーによる上限強制、病理プロファイル自動棄却（val Sharpe >3〜4、return >100%かつMDD <3%、val/holdout完全一致）はいずれも実装上の曖昧さが少ない。最大の複雑要素はknowledge.jsonへのリターン系列永続化（スキーマ変更+既存15本のマイグレーション）で、これがS→Mの主因。ロック機構・モジュール分割等の基盤変更は不要。

**工数: M（2〜3日）**

技術的ブロッカー: なし（knowledge.jsonの無ロック書き込みはデータ喪失リスクがあるが、本提案の実装を妨げない。別途対処推奨）。

## Implementation Notes

1. `autonomous_loop.py` の採用判定ゲートに第4ゲートを追加: 既存adoptedとの相関0.7以上で棄却、ファミリー上限（1〜2本）超過で棄却
2. `manifest_runner.py` の `_check_pathological` を拡張: val Sharpe >4, val return >100%かつMDD <3%, val/holdout全指標完全一致 → 自動棄却or人間確認フラグ
3. `knowledge.json` の採用エントリにリターン系列（または要約統計）フィールドを追加。`load_knowledge()` にマイグレーションロジックを実装して既存15本に補完
4. まず既存15本のリトライ: 新ゲートを遡及適用して残るべき戦略を特定し、偽アルファ候補を `deprecated` or `suspect` ステータスへ移行する
5. ゲート棄却理由を `gate_results` に記録する既存パターンに合わせてログ設計する
