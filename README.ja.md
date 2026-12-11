[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextDevOps

## 概要

HCC の全プロジェクトに向けた、NextLife の独立したビルド・リリース準備・運用継続ワークスペースです。再現可能なビルド、配信、環境、可観測性、バックアップと復元、ローカルでの継続を計画します。自律的な本番アクセスを伴いません。

非公開の初期文書用ワークスペースです。稼働サービス、配備済みエージェント、権限、検証済みの成果、自動適用を意味しません。

## 役割と作業基準

[NextDeveloper](https://github.com/human-centered-computing/nextdeveloper) の **DevOps** の役割は、承認された人、AI、または両者の組み合わせとして作業します。人の説明責任、独立審査、人による承認は引き続き必須です。

- 版管理されたビルド・運用手順、環境前提、依存関係の固定、成果物の来歴。
- リリース準備、配備・ロールバック計画、最小権限の境界、承認手続き。
- バックアップ・復元、ローカル／オフライン継続、災害復旧の計画と、実際のテスト根拠および既知の限界。
- NextMonitor、NextLog、NextSecurity の独立チェック、NextAudit の根拠審査と連携し、人によるリリース承認を記録します。

NextRoadmap は計画、NextDevOps は運用作業の記録を担当します。実際の CI/CD や環境設定は承認されたリポジトリ／環境に置きます。既定では配備、認証情報、本番アクセスを認めません。

## プロジェクト作業領域と手順

- まず [NextRoadmap](https://github.com/human-centered-computing/nextroadmap) の承認済みプロジェクト分析と関連する HCC ポリシーを読み、[作業記録テンプレート](templates/WORKSPACE.md) を使用します。
- 範囲、役割、人の責任者、正確なソース改訂、根拠、意思決定、限界、計測可能な受入基準と人への便益、独立審査、必要な人の承認を記録します。範囲を限定した変更を審査可能な PR で提出します。
- 秘密、個人データ、機密性のある根拠は通常の Git 履歴に残さず、許可される場合はアクセス管理された根拠をリンクします。自己承認、無断での範囲拡大、根拠のないテスト結果の主張は行いません。

## プロジェクト

個別プロジェクトの作業はまだ始まっていません。

## 共通ポリシー

[エンジニアリング基準](https://github.com/human-centered-computing/.github/blob/main/ENGINEERING-STANDARDS.md) · [AI ガバナンス](https://github.com/human-centered-computing/.github/blob/main/AI-GOVERNANCE.md) · [セキュリティ](https://github.com/human-centered-computing/.github/blob/main/SECURITY.md)

英語版を正本とします。今後の公開・ライセンス付与には審査が必要です。公開やライセンス付与を意味するものではありません。
