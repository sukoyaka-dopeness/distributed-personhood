# 交換プロトコル案
差分は Dataset ではなく交換用 envelope とする。datasetId、baseCommit、patchId、agentId、createdAt、additions（entities/events/relations）を持つ案。既存 ID を上書きしない。仮 ID は agent 名前空間を付け、統合時の対応表を保存する。既存 ID の訂正は訂正 Event と明示的な変更提案に分け、承認前に正本を変更しない。原文・差分・判断理由を保持。統合前に baseCommit、ID 重複、参照、Core と Extension の形、未知情報の保存を検査する。構造検証と事実検証は別。人間が承認するまで提案扱い。差分 schema と変更操作の詳細はレビュー後に決定。棚卸しは未処理批評・重複・未変換資産・蓄積量を見て実施し、閾値は実験で決める。
