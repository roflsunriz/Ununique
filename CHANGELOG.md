# Changelog

## [Unreleased]

### Fixed

- `web-ext`配下の実際のminimatch 3を使って、依存監査の非増幅回帰を検証するよう修正した。
- READMEでfindings.mdへの案内に置き換わっていた本文を復元し、構成・開発・検証の説明をREADMEから直接読めるようにした。移動後のREADME更新は保持した。

### Changed

- TypeScriptを7.1系、Bunを1.5.0へ更新し、ESLint／PrettierをBun標準のnative lint／formatへ移行した。`web-ext`を更新し、不要なlint・format依存を削除したうえで監査済みの推移依存へ解決した。
- GitHub Actions の月間利用時間を抑えるため、Dependabot version update と自動マージを毎週・即時処理から毎月28日（Asia/Tokyo）の月末一括処理へ変更した。

- 9系統の品質検査matrixをfail-fast化し、workflow別の重複CI取消しとBun依存キャッシュで結果を早く返すようにした。

### Fixed

- Firefoxの一時プロファイルを使う拡張検証で、Marionetteの接続・アドオン登録とページ側の観測方法を修正し、現在の画面サイズ仕様を確認できるようにした。
- CI と Dependabot の分類の実行順が前後しても更新を取りこぼさないよう、同じ PR 番号と head SHA を再照合する経路を追加した。

### Security

- node-forge の実効版を 1.4.4 に揃え、監査スクリプトもその固定版を検証するよう更新した。
- 依存の既知の脆弱性に対応するため、fast-uri、undici、node-forgeとminimatch 10系を修正版へ更新した。deepmergeは修正版公開まで限定パッチと攻撃回帰を適用する。
- node-forgeの上流修正版へ移行し、旧パッチとその監査例外を撤去した。minimatch 3系の判定差は実装と回帰を照合し、未確認の監査結果は引き続き失敗させる。
- 依存監査の失敗を解消するため、brace-expansion、fast-uri、js-yaml、undici、shell-quote、source-map-js を親依存の系列に合う修正版へ更新した。

- 既知の脆弱性を解消するため、上流依存が旧版へ固定する adm-zip、brace-expansion、fast-uri、image-size を安全な patch 版へ更新し、Bun のロックファイルを再生成した。

### Changed

- 共通指針と固有の知見を区別して参照できるよう、AGENTS・READMEなどの実現手段、例外と調査知見を `findings.md` へ分離し、着手前の全文確認と更新先を統一した。
- 開発時の解析と整形を最新の互換版で維持するため、ESLint、globals、typescript-eslint、Prettier を更新した。

- version-scoped override を確実に解決できるよう、Bun と CI・Release を 1.4.2 に揃え、形式3のロックを再生成した。

- 不具合・機能提案などの受付とPRの記入形式を揃え、プロジェクト固有の確認項目を残した。 READMEは既存の意味と手順を保ち、実装と異なる説明や読みにくい表現を修正した。

- 依存更新を安全に省力化するため、Dependabot の patch／minor PR を既存 CI の全チェック成功後に自動取り込みし、失敗ジョブを一度再実行し、必要なら `bun.lock` を限定して再生成する設定を追加した。
- typescript-eslint が TypeScript 7 の API 未提供に対応していないため、`typescript` を `npm:@typescript/typescript6@^6.0.2` へエイリアスして lint 用の API を維持し、型検査とビルドに使う `tsc` 7.0.2 を `@typescript/native` で併用する構成にした。

## 1.4.0 - 2026-08-02

### Added

- Canvas、WebGL、音声、フォント、メディアデバイス、Workerを対象にした保護プロファイルとバランス／厳格モードを追加した。
- 単体・統合・拡張機能契約・AMOメタデータ検証、Firefox E2E実行スクリプト、15ロケールのUIと10ロケールの掲載情報を追加した。

### Changed

- HTTPヘッダーとJavaScript値を別々の固定値ではなく、ブラウザー系列・バージョンと画面・CPU・言語が整合する共通プロファイルから生成するようにした。
- Canvasノイズをドキュメント単位の決定的な短命ノイズへ変更し、CanvasのPNGバイト列を直接破壊しない方式にした。
- 無効化・再設定時にメインワールドのプロパティを復元し、既存のReferer・キャッシュ・Upgradeヘッダーを保持するようにした。
- ポップアップ、オプション画面、AMO掲載ページのi18nを拡張し、RTLロケールの方向も設定するようにした。

### Security

- push前監査で検出された既知の依存脆弱性を解消するため、安全版へ依存関係とロックファイルを更新した。

### Changed

- 作業開始時の共通指針見落としを防ぐため、調査やコマンド実行より前に `COMMON-AGENTS.md` を先頭から末尾まで読み、EOFを確認する必須ゲートを追加した。

### Fixed

- CI のフォーマット検査に適合するよう、既存のオプション画面とブラウザー拡張型定義を整形した。
- 厳格モードのフォント判定が `16px Arial` のような実際のCSSフォント指定を誤って拒否しないようにした。

## 1.3.1

### Changed

- Refreshed the extension icon set with a more polished, modern design for release.

## 1.3.0

### Added

- Added a manifest version synchronization script and updated the options page footer.
- Added CI/CD and release automation workflows.
- Added multilingual labels and locale resources for multiple languages.

### Changed

- Updated the options page copy to clearer English and improved the loading messages.
- Improved the `judgementSummary` message and error message formatting across locales.
- Refined the main-world injection flow so settings are injected immediately and continue to sync afterward.

### Fixed

- Fixed TypeScript 7 compatibility issues in the build and source code.

## 1.2.0

### Added

- Migrated the extension codebase to TypeScript.
- Added multilingual labels and locale resources for multiple languages.
- Added CI/CD and release automation workflows.

### Changed

- Updated the options page copy to clearer English and improved the loading messages.
- Improved the `judgementSummary` message and error message formatting across locales.
- Refined the main-world injection flow so settings are injected immediately and continue to sync afterward.

### Fixed

- Fixed TypeScript 7 compatibility issues in the build and source code.

## 1.1.0

### Changed

- Fixed the WebGL vendor and renderer values being swapped.
- Replaced `innerHTML` with `textContent` in the options UI.
- Added a test page and made script behavior configurable from settings.

## 1.0.0

### Added

- Initial release of Ununique.
- Added HTTP header spoofing and JavaScript property spoofing.
- Added the options page and popup for managing spoofing settings.
