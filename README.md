# Totonel

## 概要

Totonel は CSV / Excel ファイルの変換をテンプレート化できるデスクトップアプリケーションです。

異なるシステム間で発生するフォーマット差異を吸収し、変換作業を再利用可能なテンプレートとして保存できます。

### 主な機能

- CSV / Excel 読み込み
- テンプレート管理
- 項目マッピング
- ドラッグ＆ドロップ操作
- 変換プレビュー
- CSV / Excel 出力
- 変換ルールの複数適用

### 対応している変換

- 固定値
- 分割
- 結合
- 日付変換
- 文字埋め（ゼロ埋めなど）
- 半角⇔全角変換
- 接頭辞追加
- 置換
- 切り出し

---

# 技術スタック

## Backend

- Go
- Wails

## Frontend

- React
- TypeScript

## Database

- SQLite

## Excel処理

- excelize

---

# システム構成

```text
From(CSV/Excel)
        ↓
    ヘッダー解析
        ↓
    マッピング設定
        ↓
   TransformRule適用
        ↓
    CSV/Excel出力
```

---

# ディレクトリ構成

```text
Totonel/
├── main.go              # エントリーポイント（Wails起動・ログ設定）
├── app.go               # React側に公開するAPI（バインド対象の App 構造体）
├── wails.json           # Wails設定（アプリ名・バージョンなど）
├── build/               # ビルド関連（アイコンなど）
│   └── bin/             # wails build の出力先（Totonel.exe）
├── docs/                # 要件定義・ER図・画面遷移図・開発メモ
├── frontend/            # React + TypeScript（Vite）
│   ├── src/
│   │   ├── App.tsx      # 画面遷移の管理
│   │   └── features/
│   │       ├── HomeScreen.tsx     # テンプレート一覧画面
│   │       ├── SetupScreen.tsx    # ファイル読み込み設定画面
│   │       ├── MappingScreen.tsx  # マッピング編集画面
│   │       ├── components/        # 変換ルールエディタなど
│   │       ├── constants/         # 変換タイプの定義・ラベル
│   │       └── utils/             # プレビュー用の変換処理
│   └── wailsjs/         # Wailsが自動生成するバインディング（手動編集しない）
└── internal/
    ├── dialog/          # ファイル選択ダイアログ
    ├── export/          # 読み込み・変換（TransformRule適用）・書き出し
    ├── models/          # GORMモデル（DBスキーマ）
    ├── parser/          # CSV / Excel のヘッダー解析
    └── template/        # テンプレートの保存・更新・型定義
```

---

# 開発環境構築

## 前提

- Go
- Node.js
- Wails

### バージョン

```text
Go      1.25 以上（動作確認: go1.27.0）
Node.js 20 以上推奨（動作確認: v24.14.0 / npm 11.9.0）
Wails   v2.12.0
```

## セットアップ

```bash
git clone https://github.com/katou-kaede/Totonel.git

cd Totonel

# Wails CLI（未導入の場合のみ・グローバルに入るので一度でOK）
go install github.com/wailsapp/wails/v2/cmd/wails@latest

# Goの依存ライブラリ
go mod tidy

# フロントエンドの依存ライブラリ
cd frontend
npm install
```

---

# 開発時の起動

```bash
# ルートディレクトリで実行（ホットリロード対応）
wails dev
```

---

# ビルド

```bash
# ルートディレクトリで実行
wails build

# 成果物: build/bin/Totonel.exe
```

フロントエンドのビルド（`npm run build`）は `wails build` が自動で実行する。

---

# データ保存

## テンプレートDB

`os.UserConfigDir()` を使い、OSごとのユーザー設定ディレクトリに `app.db`（SQLite）を作成する。
exeをどこに置いても・移動しても同じDBを参照するため、データが消えない。

### 開発時

```text
# EXE実行時と同じ場所を参照する（wails dev でも下記パスに app.db が作られる）
Windows: C:\Users\<ユーザー名>\AppData\Roaming\Totonel\app.db
```

### EXE実行時

```text
Windows: C:\Users\<ユーザー名>\AppData\Roaming\Totonel\app.db
macOS:   ~/Library/Application Support/Totonel/app.db
Linux:   ~/.config/Totonel/app.db
```

---

## ログ出力

`logger.NewFileLogger` でDBと同じフォルダに `app.log` を出力する。
起動時に前回のログを削除するため、ログは常に最新の起動分のみ。

### 開発時

```text
# EXE実行時と同じファイルに出力される
Windows: C:\Users\<ユーザー名>\AppData\Roaming\Totonel\app.log
```

### EXE実行時

```text
Windows: C:\Users\<ユーザー名>\AppData\Roaming\Totonel\app.log
```

---

# テンプレート構造

テンプレートは `Template` を親として、Fromファイルの読み込み設定（`FromTemplateConfig`）と
出力列ごとのマッピング（`Mapping` / `MappingSource`）を持つ。

## Template

```json
{
  "id": 1,
  "name": "受注データ変換",
  "created_at": 1764212345,
  "updated_at": 1764212345,
  "template_config": {
    "id": 1,
    "template_id": 1,
    "file_type": "csv",
    "header_row_index": 1,
    "delimiter": ",",
    "encoding": "UTF-8"
  },
  "mappings": [
    {
      "id": 1,
      "template_id": 1,
      "to_column_name": "商品コード",
      "to_column_index": 0,
      "mapping_type": "pipeline",
      "constant_value": "",
      "transform_rules": "[{\"type\":\"padding\",\"params\":{\"length\":10,\"padChar\":\"0\"}}]",
      "sort_order": 0,
      "sources": [
        {
          "id": 1,
          "mapping_id": 1,
          "from_column_name": "品番",
          "from_column_index": 2,
          "priority": 1
        }
      ]
    }
  ]
}
```

- `mapping_type`: `const`（固定値）/ `equal`（そのまま）/ `pipeline`（変換ルール適用）
- `transform_rules`: TransformRuleの配列をJSON文字列としてDBに保存
- `sources`: 参照元（From）の列。結合時は `priority` の順で使用

---

# TransformRule

## 例

```json
[
  {
    "type": "join",
    "params": {
      "delimiter": "-"
    }
  },
  {
    "type": "padding",
    "params": {
      "length": 10,
      "padChar": "0"
    }
  }
]
```

## 変換タイプ一覧

| type | 説明 |
|--------|--------|
| const | 固定値 |
| join | 結合 |
| split | 分割 |
| date | 日付変換 |
| padding | 文字埋め |
| convert | 半角⇔全角 |
| prefix | 接頭辞 |
| replace | 置換 |
| slice | 切り出し |

---

# 既知の課題

- Excel読み込みはシート指定ができず、先頭シート固定（`SheetName` はコメントアウト中）
- 日付変換の出力フォーマットが `YYYY/MM/DD` と `YYYYMMDD` の2種類のみ
- CSV出力はカンマ区切り固定（タブ区切り・囲み文字の指定は未対応）
- Excel出力はシート名・書き込み開始セルの指定が未対応
- ログが起動ごとに上書きされるため、過去の起動分の履歴が残らない
- 開発時とEXE実行時で同じDB（AppData内の `app.db`）を共有している

---

# 今後やりたいこと

- 起動時のアップデート確認（GitHub上の `version.txt` と比較して最新版へ誘導）
- CSV出力オプション（タブ区切り・囲み文字の有無）
- Excel出力でのシート名指定・特定セル位置への書き込み

---

# メモ

## 開発時に忘れやすいこと

### DB保存場所

- `app.db` は **カレントディレクトリではなく** `os.UserConfigDir()` 配下（Windowsは `AppData\Roaming\Totonel\`）に作られる
- ファイル名だけ（`sqlite.Open("app.db")`）で開くとexeの実行場所にDBが散らばるので、必ずフルパスで開く
- `wails dev` とビルド済みexeは同じDBを共有するため、開発中にスキーマやデータを壊すと本体にも影響する
- モデルを追加・変更したら `app.go` の `AutoMigrate` に登録を忘れない

### Release時の注意点

- バージョン番号の更新箇所が2つある
  - [wails.json](./wails.json) の `productVersion` / `fileVersion`
  - [app.go](./app.go) の `NewApp()` 内 `version`（`GetVersion()` でフロントに返す値）
- `wails build` はフロントエンドのビルドも含めて自動実行する（成果物は `build/bin/Totonel.exe`）
- `frontend/dist` は `go:embed` でexeに埋め込まれるため、フロント修正後は必ずビルドし直す

### Wails特有の注意点

- React側から呼び出せるのは `App` 構造体に紐付いたメソッドのみ。internalパッケージの関数は `app.go` にラッパーを用意する
- `frontend/wailsjs/` 配下のバインディングは `wails dev` / `wails build` 時に自動生成されるため手動編集しない
- Wailsのフロントエンドテンプレートは最新ではないため、Tailwind v4 などを使う場合は TypeScript と Vite のアップデートが必要（本プロジェクトは更新済み）
- `gorm.io/driver/sqlite` はGCCが必要なため、純Go製の `github.com/glebarez/sqlite` を使用している