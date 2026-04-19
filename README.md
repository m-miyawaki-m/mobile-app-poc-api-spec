# mobile-app-poc-api-spec

モバイルアプリPoCの **API契約（Single Source of Truth）** を管理するリポジトリ。
OpenAPI 3.0.3 形式の `openapi.yaml` を中心に、スキーマ定義・レスポンス例・再利用レスポンスをJSONに分離管理する。

## 位置づけ

モバイルアプリPoCの5リポジトリのうち、他4リポジトリに対して契約を供給する上流リポジトリ:

- **mobile-app-poc-api-spec** ← 本リポジトリ
- mobile-app-poc-mock — 本リポジトリの `openapi.yaml` を Prism で起動
- mobile-app-poc-frontend — 本リポジトリから TypeScript型を自動生成
- mobile-app-poc-bridge
- mobile-app-poc-backend — 本リポジトリから Spring Boot Controller雛形を自動生成

## 前提

- Node.js `>=18` 必須（LTS 22.x 推奨）
- OS: Windows ネイティブ（PowerShell 前提）
- 社内イントラネット内での運用のみ

## セットアップ

```powershell
npm install
```

## lint 実行

```powershell
npm run lint
```

`openapi.yaml` を Spectral でチェック。違反があると非ゼロ終了。

## ディレクトリ構成

```
mobile-app-poc-api-spec/
├─ openapi.yaml          # 骨格（paths + $ref/externalValue）
├─ schemas/              # データ型定義（$ref 参照元）
├─ responses/            # 再利用レスポンス定義（$ref 参照元）
├─ parameters/           # 共通パラメータ（$ref 参照元）
├─ examples/             # レスポンス例（externalValue 参照元）
│  └─ errors/            # エラー例
├─ .spectral.yaml        # lint設定（extends: spectral:oas）
└─ package.json
```

## 設計原則

**`openapi.yaml` は骨格のみ保持し、日常的な変更は全てJSONで完結させる。**

| 変更タイプ | YAML編集 | JSON編集 |
|---|---|---|
| スキーマフィールド追加・変更 | なし | `schemas/*.json` |
| エラーコード追加 | なし | `schemas/Error.json`（enum） |
| example追加・差替 | なし | `examples/*.json` |
| エラー文言変更 | なし | `examples/errors/*.json` |
| 新規エンドポイント追加 | あり | schemas/responses/examples 追加 |

YAMLの手編集は事故が起きやすいため、初回構築後は最小化する方針。

## エンドポイント一覧

| Method | Path | 認証 |
|---|---|---|
| POST | `/auth/login` | 不要 |
| GET | `/items` | 必要 |
| POST | `/items` | 必要 |
| GET | `/items/{id}` | 必要 |
| PUT | `/items/{id}` | 必要 |
| DELETE | `/items/{id}` | 必要 |

認証: `Authorization: Bearer <JWT>` ヘッダ。

## 破壊的変更時の注意

`openapi.yaml` への破壊的変更（既存エンドポイント削除、必須フィールド追加、型変更等）は、mock/frontend/backend 全てに影響する。変更時は:

1. 変更内容を本リポジトリの lint に通す
2. 影響を受ける下流リポジトリ（mock/frontend/backend）に告知
3. 各リポジトリで型再生成・動作確認