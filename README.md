# 飲食店向け勤怠管理システム

[![Laravel](https://img.shields.io/badge/Laravel-12-ff2d20?logo=laravel&logoColor=white)](https://laravel.com/)
[![PHP](https://img.shields.io/badge/PHP-8.5-777bb4?logo=php&logoColor=white)](https://www.php.net/)
[![License](https://img.shields.io/badge/License-MIT-lightgrey)](LICENSE)

## 概要

小規模飲食店向けの勤怠管理Webアプリです。紙のタイムカードやExcel集計で発生しやすい、打刻ミス・月末集計の負担・修正履歴の不透明さを減らすことを目的にしています。

## なぜ作るのか

- 紙の打刻と手集計では、月末に業務が集中しやすい
- 修正の履歴が残らず、あとから追跡しづらい
- 日をまたぐ勤務や分割休憩の集計を正確に扱いたい
- 店長1名が従業員を無理なく管理できる形にしたい

## 主な機能

- 出勤・退勤の打刻
- 休憩開始・終了の記録
- 日をまたぐ勤務の管理
- 勤怠修正申請と承認フロー
- 月次集計とCSV出力
- 従業員の登録・退職管理
- ロール別のアクセス制御

## 技術スタック

| カテゴリ | 技術 |
|:--|:--|
| バックエンド | PHP 8.5 / Laravel 12 / Laravel Fortify |
| フロントエンド | Node.js / npm / Blade / Tailwind CSS / Vite |
| テスト | PHPUnit |
| 開発環境 | Docker / Laravel Sail |
| データベース | MySQL 8.4 |
| CI | GitHub Actions |

## アーキテクチャ

```mermaid
flowchart TB
  User[従業員 / 管理者] --> Web[Blade UI]
  Web --> Auth[Laravel Fortify]
  Web --> App[勤怠管理アプリケーション]
  App --> DB[(MySQL 8.4)]
  App --> Export[CSV出力]
  App --> Tests[PHPUnit]
```

設計資料は [docs/](docs/) にまとめています。

## はじめ方

### 前提条件

- Docker と Docker Compose
- PHP 8.5 系
- Node.js と npm

### セットアップ

```bash
git clone https://github.com/youtoishi754/attendance-management-app.git
cd attendance-management-app
cp .env.example .env
composer install
npm install
./vendor/bin/sail up -d
./vendor/bin/sail artisan key:generate
./vendor/bin/sail artisan migrate
```

### 起動

```bash
./vendor/bin/sail up -d
```

## テスト

```bash
./vendor/bin/sail artisan test
```

## ドキュメント

- [前提条件・必須ドキュメント](docs/project-prerequisites.md)
- [コンセプト ER 図](docs/er-conceptual.drawio)
- [論理 ER 図](docs/er-logical.drawio)
- [物理 ER 図](docs/er-physical.drawio)
- [画面遷移図](docs/screen-flow.html)

## ライセンス

MIT License
