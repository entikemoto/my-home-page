# BP点検 My Home Page 2026-08-17

- **種別判定**: B（開発中）
- **check-harness**: FAIL=0 WARN=1
  ```
  PASS H1 入口ドキュメントが500行未満
  PASS H2a eval（合否基準つき評価）が存在する
  PASS H2b テストが存在する
  PASS H3 決定的な検証手段（終了コードを返す検査）がある
  PASS H4 秘密情報の混入なし
  WARN H5 状態管理・監査証跡が見当たらない（定期実行・長期運用なら state / failed.log を検討）
  PASS H6 フィードバック記録がある
  ```

## 点検項目

| # | 項目 | 判定 | 根拠 | 提案 |
|---|------|------|------|------|
| BP-1 | CLAUDE.md の質 | ✅ | CLAUDE.md は適切に整理されており、削除対象や移設対象の行がない。必須ルール・ゲート・操作フロー・制約が体系的に配置されている。ただし長さ（258行）は許容範囲内。 | — |
| BP-2 | 毎回の固定費 | ⚠️ | settings.json が存在せず、settings.local.json のみ。allowlist が記載されていないため、毎セッション CLI・MCP の許可プロンプトが常態化している可能性がある。deny リストは存在（GitHub MCP 13件）。 | allowlist を settings.local.json に追加することを検討。毎回のプロンプトの有無を確認してから判断 |
| BP-3 | 合格条件が先に言葉になっているか | ⚠️ | evals/project.eval.md は台帳方式（2026-08-08新設）で、EV-001「`npm run build` exit 0」と EV-002「/dev-log 着地確認」のみ。両者とも「保留」「次回実行時」という状態で、最新の実測結果がない。典型/エッジ/既知失敗の3シナリオ構成ではない。 | → `/harness-doctor` で診断（eval の段階的な育成方法を確認） |
| BP-4 | 検証の層が適切か | ⚠️ | learnings.md に実在する事故の記録がなく、dev-loop の段5（複利の実装）が未起動。hook（PreToolUse/PostToolUse/Stop）が設置されているかの記録がない。事故実績のない層に hook を盛っていないか逆方向の検証ができない。 | 実際に起きた手戻り・差し戻し・事故があれば learnings に追記し、必要に応じて hook 配置を検討 |
| BP-6 | 複利の実装 | ❌ | learnings.md が 2026-08-08 の分業型移行（第9号）1件のみの記録。実在する事故・差し戻しの記録がなく、known-failure eval への昇格実績がない。3回同じ訂正をしているかの確認もできない。 | 開発再開時に、これまでの手戻り・修正を learnings に追記してから進める |
| BP-7 | 権限の三点セットと data-class | ✅ | CLAUDE.md に `data-class: public` と明記されている。settings.local.json に deny リスト（GitHub MCP 13件）が記載されている。外部送信経路（WebFetch/API）に対する data-class ルールの矛盾なし。 | — |
| BP-9 | 状態文書と現物の一致 | ❌ | **3つの状態記述が矛盾**：(1) コード側 docs/project-status.md = 2026-03-18「Phase 1 — データ契約と取り込み」、(2) Vault 側 development-progress.md = 2026-04-11「Phase 4: デプロイ・本番化（全部品 [✓] 完了）」、(3) 実際の git log = 2026-08-08「eval の実測結果記録」。5ヶ月の断層と不整合がある。development-progress.md がコード側に存在せず、CLAUDE.md では「開発セッション開始時に `docs/development-progress.md` を読み」と指示しているのに参照先がない。 | オーナーへの報告のみ。修正は点検の範囲外（§3・BP-9） |

## 直す価値のある指摘（優先順・最大5件）

1. **BP-9: 状態文書の断層と参照先不在**（実害: 新しい開発セッションで「現在地」を見誤る）
   - 判定: ❌
   - 実害: 開発を再開するとき、CLAUDE.md が指す development-progress.md がコード側に存在せず、どちらの状態文書（project-status.md = Phase 1 / Vault development-progress.md = Phase 4）を参照すべきか判断できない。5ヶ月の空白で要件・フェーズが変わった可能性がある。
   - fixable: false
   - fix_instructions: オーナーへの報告のみ。修正は点検の範囲外。コード側 docs/project-status.md か Vault 側 development-progress.md のいずれを正本とするか、および現状フェーズを確定してから、片方を削除・統一する判断は人間ゲート。

2. **BP-3: eval が「保留」「次回実行時」のまま実測がない**（実害: 合格判定ができず、開発再開時に何から始めるか不明）
   - 判定: ⚠️
   - 実害: EV-001「ローカルビルド」と EV-002「/dev-log 着地」の両方が「保留」「次回実行時」で、最新の実測結果がない。開発再開時に現在の状態が明確でなく、どのタスクから着手すべきかを判断できない。
   - fixable: false（eval 自体の問題ではなく、開発の停滞による実測欠落）
   - fix_instructions: オーナーへの報告のみ。開発を再開するタイミングで、eval を実行して現状を測定してから次のアクションを決める。

3. **BP-6: learnings.md が育っていない**（実害: 手戻り・事故の記録がなく、同じ失敗を繰り返す）
   - 判定: ❌
   - 実害: learnings に実在する事故や修正の記録がなく、dev-loop の複利メカニズムが起動していない。開発再開時に過去の失敗を参考にできず、同じミスを繰り返す可能性。
   - fixable: true
   - fix_instructions: 開発再開時に、これまでの手戻り・修正・試行錯誤を learnings.md に時系列で追記する。特に EV-001「ローカルビルド停滞」の根因（環境変数不足）と解決方法を記録し、必要に応じて known-failure eval に昇格させる。

4. **BP-2: allowlist がなく毎回許可プロンプトが出ている可能性**（実害: 開発効率が低下し、セッション時間が消費される）
   - 判定: ⚠️
   - 実害: settings.local.json に deny リストのみで allowlist がないため、毎セッション CLI（npm・git 等）や MCP ツールの許可プロンプトが発生している可能性がある。開発効率が損なわれる。
   - fixable: true
   - fix_instructions: 次のセッションで実際に許可プロンプトが出ているか確認し、出ている場合は settings.local.json に allowlist を追加する。例: `npm run build`・`npm run dev`・`git add`・`git commit` など頻出コマンドを許可リストに登録。

5. **BP-4: 検証層の hook が実在する事故と結びついていない**（実害: 誤った安全装置の過不足がある）
   - 判定: ⚠️
   - 実害: learnings に事故実績がないため、hook（PreToolUse/PostToolUse/Stop）が「実在する手戻り防止」と結びついているか検証できない。設置済みの hook が不要である可能性、また必要な hook が不足している可能性がある。
   - fixable: false（事故実績がない状態では hook の必要性を判定できない）
   - fix_instructions: 開発再開後、実際の開発過程で手戻りが起きたときに「これを防ぐにはどの層に hook が必要か」を逆算して、hook の配置と削除を判断する。現状では検証できない。

