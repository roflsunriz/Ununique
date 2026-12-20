# 検証手順

## 2026-12-20: TypeScript 7.1・Bun 1.5への移行

- Bun 1.5.0でTypeScript 7.1.2、native lint／format、固定インストール、20件のtest、build、web-ext lint、依存監査を実行し、すべて成功した。`web-ext` 10.10.0と監査修正版のoverrideで脆弱性0件を確認した。監査回帰は`web-ext`内のESLintが実際に使うminimatch 3.1.5を解決して非増幅を確認し、node-forge 1.4.4固定も照合した。
- AMOへの提出、Firefox実機E2E、リリース公開は実施していない。

## 2026-11-10: README本文と配布情報の整備

- Git履歴の移動前後と現在のREADMEを比較し、移動案内・競合マーカー・新たなコードフェンス不整合が残っていないことを確認した。復元で追加された相対リンクの参照先とアンカーを確認した。
- 今回は文書と配布メタデータの変更で、アプリ本体のビルド・端末への適用・新規リリースは実施していない。

## 2026-10-31: 依存監査と回帰

- `node-forge` 1.4.2の公式実装はDigestInfoの正規DERを照合する。旧パッチを外し、正常構造の受理と余分な要素の拒否を既存回帰で確認する。
- `deepmerge` 4.3.1は修正版が未公開のため、[上流PR #274](https://github.com/TehShrike/deepmerge/pull/274)を基に3入口へパッチを適用する。nullプロトタイプ、nullの入れ子、攻撃データを含む元対象、配列要素でプロトタイプが汚染されないことと通常の結合を確認する。
- [作者のminimatch勧告](https://github.com/isaacs/minimatch/security/advisories/GHSA-g3hv-75wg-m249)は10.2.6の最適化処理を対象とするが、監査DBは3系を含む `<11.0.1` を表示する。3.1.5の `make()` に該当の反復処理がないことをソース全体のSHA-256で固定し、`**/../a/b/` の再現入力では10.2.5で1〜5回の反復が2・4・8・16・32候補に増える一方、3.1.5では128回でも1候補・513部分であることを確認した。10系は11.0.1へ更新し、未確認の版や別の勧告は失敗させる。
- `bun run audit` は素の監査結果を表示し、上記2件だけをパッチ・実ファイル・攻撃回帰の成功を条件に判定する。未知の勧告、パッチ改変、依存版変更、テスト失敗を拒否する。
- Bun 1.4.2でlint、型検査、20件のテスト、ロケールとAMO情報の検証、build、web-ext lint、XPI生成を確認した。Firefoxの一時profileに拡張を導入し、ページ側でUTCとCanvas保護、代表的な画面サイズを確認した。Marionetteのportはprofile設定で指定し、Firefoxの `Addon:Install` と `WebDriver:Navigate` を使う。

## 2026-10-19: CI高速化

- 変更したGitHub Actionsをactionlint 1.7.12で検査し、エラー0件を確認した。
- GitHub上の未解決Dependabot更新PRと依存脆弱性アラートがともに0件であることを確認した。

## Dependabot 自動処理（2026-09-23）

`.github/workflows/dependabot-automation.yml` を actionlint で検査し、PR 用 workflow 名（CI）と一致することを確認する。Dependabot の patch／minor かつ全 PR チェック成功の場合だけ取り込み、major・古い SHA・限定修復後も失敗した PR は残す。

実際の Dependabot PR がまだない場合、動作経路は未検証として扱う。実 PR 発生後に自動化ジョブ、CI の再試行、マージ結果を確認する。

## TypeScript 7 併用構成の確認（2026-09-23）

TypeScript 7.0 は API を含まず typescript-eslint 8.70 が未対応のため、公式の併用手順に従い `typescript` を `npm:@typescript/typescript6@^6.0.2` へエイリアスし、`@typescript/native` に `npm:typescript@^7.0.2` を追加した。Dependabot PR #4（typescript 5.9.3→7.0.2）は lint 失敗を確認後に手動で修正し、CI 全成功後にマージした。ローカルでは lint・type-check・14件のテスト・format-check・build・audit（脆弱性 0 件）・validate-locales・validate-amo が成功し、`tsc` が 7.0.2、`tsc6` が 6.0.3 を提供することを確認した。手動修正後は Dependabot 自動化の classify が「PR is not from Dependabot」で失敗するため、自動マージ対象外として手動マージする。

## 依存脆弱性の確認（2026-09-23）

監査では adm-zip、brace-expansion、fast-uri、image-size を含む推移依存の旧版が検出された。Bun 1.4.0 で lockfile の固定インストールと再監査を行い、既知脆弱性 0 件を確認した。書式・lint・型・14件のテスト・ビルド成功。

大量の Dependabot PR により CI 完了より分類が遅れる場合でも、分類後の `workflow_dispatch` が現在の PR 番号と head SHA を照合して再評価する。別の作成者、古い SHA、未完了の CI はマージしない。

## 2026-10-05: GitHub受付・READMEの整備（公開前）

- 比較元: `9e43b3a147f161cf22a9fea1f051768c6afd812e`（`main`）。
- 受付フォーム 2 件のYAML構造、重複キー・ID、入力型、選択肢、予約ファイル名を一括検査し、エラー0件。
- 既存の固有質問・入力例・必須条件を原文と照合。READMEのリンク・画像・コマンド・条件を確認し、裏付けがある誤記だけを訂正した。
- 既存のCI、Dependabot、labeler、ライセンスのファイル内容は比較元から変更していない。
- 製品のビルド・インストール・実機操作、GitHub上のフォーム表示、公開後CIは今回の静的検証に含めない。公開後に実際の受付表示と必要ラベルの適用を確認する。

## 2026-10-05: マージ後の依存監査失敗の修復

- 旧受付整備PRは既にマージ済みで、現在の既定ブランチCIに依存監査の失敗があることをGitHub APIと失敗ログで再確認した。過去の公開前記録を現在の成功根拠には使わない。
- `brace-expansion`、`fast-uri`、`js-yaml`、`undici` は親依存が要求するmajor系列ごとに修正版を指定する。全系列を新majorへ一律置換しない。
- Bun 1.3.8 は新たなversion-scoped overrideを形式1のロックへ保存しても brace-expansion 5.0.9 が残った。Bun 1.4.2で固定インストールすると形式3へ移行し、5.0.12へ解決された。packageManagerとCI・Releaseの固定版を1.4.2へ揃える。
- 書式、lint、型、14テスト（4514アサーション）、ロケール/AMO検査、ビルド、web-ext lint、XPI生成を確認。
- 全重大度の `bun audit` は node-forge のhigh 1件で失敗する。`web-ext 10.7.0 -> @devicefarmer/adbkit 3.3.9 -> node-forge 1.4.0` の経路で、公式npm最新版は1.4.0、GHSA-86w9-cpqp-85rvのfirst_patched_versionはnull。監査抑制、Android実行機能の無根拠な削除、未修正版の別名化はしない。修正版または機能を保持する上流移行が確認されるまでマージ対象にしない。

## 2026-10-11: Dependabot PR の依存監査修復

- npm の公開版で `node-forge` は1.4.0が最新で、GHSA-86w9-cpqp-85rvに修正版がないことを再確認した。上流の digitalbazaar/forge#1152 は入れ子の DigestAlgorithm の要素数を検証する修正と回帰テストを提案している。
- `patches/node-forge@1.4.0.patch` に同じ検証を適用した。`test/node-forge-patch.test.mjs` で正常な構造を受け入れ、余分な入れ子要素を拒否することを確認する。
- `shell-quote` 1.12.0 と `source-map-js` 1.2.2 へ更新した。`bun audit` はパッチ済みの `node-forge` 1件を引き続き報告する。CI の `bun run audit` は全件を取得し、このアドバイザリ1件だけパッチ設定と回帰テストを確認して通す。他の検出、パッチ欠落、テスト失敗は失敗にする。
- 2026-10-05 のマージ保留判断は、上流修正を検証可能なパッチとして適用できたため更新した。上流の正式修正版が公開されたらパッチと検証例外を外して素の監査を再確認する。
- Bun 1.4.2 の固定インストール、format-check、lint、type-check、16件のテスト、validate-locales、validate-amo、build、web-ext lint、XPI生成、`bun run audit` を確認した。素の `bun audit` はパッチ済みの1件を報告する。

## 2026-10-11: Dependabot PR の統合

- PR #11 の監査修復後、Dependabot PR #13（ESLint 10.12.0）、#14（globals 17.13.0）、#12（typescript-eslint 8.71.1）が CI 全成功で main に統合された。PR #12 は Dependabot が公開中の新しい patch 版へ更新した。
- `bun outdated` で残った Prettier 3.9.10 を更新した。固定インストール、書式、lint、型、16テスト、ロケール・AMO検査、ビルド、web-ext lint、監査判定が成功し、更新後の `bun outdated` は更新候補なしだった。

## 2026-10-16: findings.mdへの知見分離

- AGENTS・READMEなどから移した本文を移行前のGit内容と照合し、条件・確認日・コマンド・未検証事項を保持する。移動先の参照とMarkdownの見出し・コードブロックを確認する。
- 変更範囲は文書の配置と参照。アプリのビルド・実機動作を今回再検証したとは扱わない。

- 実行結果: 移行前本文と移動後の文書を行単位で照合し、本文の欠落0件。変更文書の相対リンク・見出し参照の新規エラー0件、git diff --check成功。共通指針の記録先変更は意味の整合を別途確認した。
- GitHub上の既存Dependabot open alertsは0件。更新PRは0件で、今回の文書移行とは別の状態として確認した。新規の外部監査送信は自動承認レビューの制限により実行せず、GitHub上の既存警告確認で補完した。これはローカル依存監査・最新版照会の成功を意味しない。

## 2026-10-20: Dependabot 月末一括処理

- `.github/dependabot.yml` は毎月28日00:00、`.github/workflows/dependabot-automation.yml` は同日18:00（いずれも `Asia/Tokyo`）に設定した。呼び出し先は検証済み共通 workflow の固定 SHA とし、現在の head SHA、Dependabot の資格状態、全 PR チェック成功を merge 前に再確認する。
- YAML 構文、変更差分、空白エラーをローカルで検査した。実際の月末 schedule と Dependabot PR の merge 経路は、次回の毎月28日実行で確認する。
