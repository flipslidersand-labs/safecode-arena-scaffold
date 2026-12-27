# 分析: safecode-arena-scaffold

- 更新日: 2026-12-27
- 対象: `cf3c6de`
- 結論: 良い点は、試作と明記し CI が通ること。弱点は、評価が未実装なのに README は実装中と読め、本体への案内も無いこと。

このファイルは、改修の前に読む指針と問題点の一覧です。数字の推移は [metrics.csv](metrics.csv)、リポの概要は [README](../README.md) にあります。コードは動かしていません。書いてあるのは、リポの中身と GitHub の記録から言えることだけです。

## 指針

- 評価の機能を足す前に、公開リポ `flipslidersand-labs/safecode-arena`(以下「本体」)を見る。本体の README には、サンドボックスでの評価と 5 軸の採点を行う使い方が載っている(実際に動くかは未確認)。このリポに同じものを作り直さない。
- README と `docs/` の使い方や型を、実装済みとして扱わない。コードは `src/main.rs` だけで、引数を読んだあと `not yet implemented` を出して終わる。
- テストが入るまで、`.github/workflows/ci.yml` の `run-coverage: false` は変えない。テストを足す PR で `true` に戻す(同じファイルのコメント)。

## 観点別の評価

| 観点 | 評価 | 根拠 |
|---|---|---|
| 進み方 | 注意 | コミットは 9 件、マージした PR は 5 本で、最後は 2026-11-23。`src/main.rs` は 38 行で評価の処理が無い。open の Issue は #1(全体スケジュール)の 1 件 |
| 文書の正確さ | 悪い | `README.md` の「現状」は、評価エンジンを実装中とする。実際は `src/` に `main.rs` しか無い。入力の書き方は `README.md` と `docs/data-model.md` で違う(R3) |
| CI | 注意 | 対象の commit の CI と gitleaks は成功。CI は fmt・clippy・build・test を実行した(run 45126121399)。ただし追跡ファイルにテストは無く、coverage は切ってある |

残すか、まとめるか、archive するかの判断材料(ここでは決めない)。

- 残す材料: 段階的に作る計画(`docs/implementation-guide.md`)と ADR 4 本が残っている。README は試作と明記している。
- まとめる材料: 本体は公開で、説明文はこのリポとほぼ同じ。2026-12-27 にも push がある。このリポの文書のうち、本体に無いものがあるかは未確認。
- archive の材料: 評価の処理は 1 つも無い。2026-11-23 の後にコミットが無い。
- 決めるのに要る事実: このリポを別に持つ理由(学習用の作り直しなど)があるか。リポの中からは分からない。

## 改善点

### R1 README に本体への案内と実際の状態を書く

- 優先: 高
- 観点: 文書の正確さ
- 状態: 未着手
- 根拠: `README.md` の「Status / ステータス」は `CLI skeleton complete, evaluation engine in progress`。`src/main.rs` の 35〜37 行は、引数を捨てて `not yet implemented` を出すだけ。`README.md` に本体へのリンクは無い。「使い方」は、そのまま実行できるように読める
- 直し方: `README.md` の先頭に、評価は未実装であることと本体へのリンクを英日で書く。「使い方」に予定の形だと添え、「ステータス」を実際の状態に直す
- 完了条件: `README.md` に本体の URL と未実装の明記がある。`in progress` と「評価エンジン実装中」の記述が無い
- Issue: なし

### R2 残すか archive するかを決めて Issue #1 を片づける

- 優先: 中
- 観点: 進み方
- 状態: 未着手
- 根拠: #1 は Phase 1〜6 の未チェックの一覧のまま open。対応するファイル(`src/compiler.rs` など)は 1 つも無い。同じ目的の本体が別にある
- 直し方: 持ち主に、このリポを続けるかを確かめる。続けないなら README にその旨を書き、#1 を閉じて archive する。続けるなら #1 に次の 1 段階を書く
- 完了条件: リポが archive 済みで #1 が closed。または #1 に、続ける理由と次の段階が書かれている
- Issue: #1

### R3 続ける場合は、入力仕様の文書を 1 つの形にそろえる

- 優先: 低
- 観点: 文書の正確さ
- 状態: 未着手
- 根拠: `README.md` の例は `cases`・`input`・`expected_output`・`timeout_ms`・`max_memory_bytes`。`docs/data-model.md` の `EvalSpec` は `test_cases`・`timeout_sec`・`weights`・`language` などを持つ。`docs/spec.md` の `--lang` を使う標準入力の例は、`src/main.rs` の引数に無い。ADR-001 が挙げる `runner.rs` は、`docs/implementation-guide.md` の構成に無い。archive するなら、この項目は要らない
- 直し方: 正とする形を 1 つ決め、`README.md`・`docs/data-model.md`・`docs/spec.md`・ADR-001 を合わせる
- 完了条件: `README.md` の例のキーがすべて `EvalSpec` とその下の型にある。`--lang` の例と `runner.rs` の記述が、実装の予定と合っている
- Issue: なし
