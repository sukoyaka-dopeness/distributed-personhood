# 配置規則案
現行文書は移動しない。今回の試作は experiments/discourse-0.1.0/ に隔離する。採用後の候補は schemas/（版別仕様）、datasets/canonical/（正本）、datasets/patches/YYYY/MM/（原差分）、research/（研究文書・文献）、reviews/（原批評）、governance/（規則・判断）、archive/（凍結資産）。README/AGENTS を入口候補とする。分類は役割優先、テーマはタグ・関係、主体と日時はメタデータ。正本は統合済みの意味で検証済みではない。Core Dataset は参照が同一 Dataset 内で解決する必要があるため、分割ファイルは内部保管形式とし、交換時に完全な Dataset を生成する。manifest と分割は必要性が判明してから導入。移動前に参照監査を行う。
