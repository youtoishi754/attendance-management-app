# Node.js・npm・TypeScript

## 1. Node.js

### 用語の意味
JavaScriptをブラウザ以外の環境でも実行できるJavaScript実行環境。

### 本質理解
通常、JavaScriptはブラウザ上で動作するが、Node.jsを利用することでサーバーサイドやローカル環境でも実行できる。

### 主な用途
- Web API・バックエンド開発
- ファイル操作
- 開発ツールの実行
- フロントエンド開発環境の構築

### 実行例

```javascript
console.log("Hello Node.js");
```

```bash
node app.js
```

Node.jsがJavaScriptのコードを実行する。

## 2. npm（Node Package Manager）

### 用語の意味
Node.jsで利用するパッケージを管理するツール。

### 本質理解
外部ライブラリや開発ツールをインストール・管理する仕組み。

例えば、既存のライブラリを自分で一から開発せずに利用できる。

### 主なコマンド

| コマンド | 役割 |
|---|---|
| `npm init` | package.jsonを作成 |
| `npm install` | パッケージをインストール |
| `npm install パッケージ名` | 指定パッケージを追加 |
| `npm uninstall` | パッケージを削除 |
| `npm run` | 登録されたスクリプトを実行 |

### package.json

プロジェクトの設定や依存パッケージ、実行スクリプトなどを管理するファイル。

```json
{
  "scripts": {
    "start": "node app.js"
  },
  "dependencies": {
    "express": "^5.0.0"
  }
}
```

### 関連ファイル

| ファイル | 役割 |
|---|---|
| package.json | パッケージやプロジェクト設定を管理 |
| package-lock.json | インストールした依存関係の具体的なバージョンを記録 |
| node_modules | インストールしたパッケージを格納 |

## 3. TypeScript

### 用語の意味
JavaScriptに静的型付けなどの機能を追加したプログラミング言語。

### 本質理解
JavaScriptは実行時に型の問題が発覚することがある。

TypeScriptでは変数や関数の引数・戻り値などに型を指定でき、開発段階で型の不整合を検出しやすくなる。

### JavaScriptとの比較

JavaScript：

```javascript
function add(a, b) {
    return a + b;
}

console.log(add(10, "20"));
```

TypeScript：

```typescript
function add(a: number, b: number): number {
    return a + b;
}

console.log(add(10, 20));
```

- `a: number`：引数aは数値型
- `b: number`：引数bは数値型
- `: number`：戻り値は数値型

文字列を渡すなど、型の不整合がある場合はコンパイル時に検出できる。

### TypeScriptの実行

TypeScriptは通常、そのままではJavaScript実行環境で実行できない。

```bash
npm install -D typescript
```

```bash
npx tsc app.ts
```

TypeScriptをJavaScriptに変換することをトランスパイルという。

生成されたJavaScriptをNode.jsやブラウザで実行する。

## 4. 3つの関係性

| 技術 | 役割 |
|---|---|
| Node.js | JavaScriptを実行する環境 |
| npm | パッケージを管理するツール |
| TypeScript | JavaScriptを拡張した型付き言語 |

### 全体像

```text
TypeScript
    |
    | トランスパイル
    v
JavaScript
    |
    | 実行
    v
Node.js

npm
    |
    | パッケージの管理
    v
ライブラリ・開発ツール
```

## 5. 本質まとめ

- Node.js：JavaScriptを実行する環境
- npm：外部パッケージや依存関係を管理するツール
- TypeScript：型によって開発時の安全性を高める言語
- トランスパイル：TypeScriptをJavaScriptに変換する処理

```
