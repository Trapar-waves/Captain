<p align="center">
  <img src="../assets/readme/logo.svg" width="56" height="56" alt="Trapar Waves">
</p>

# @trapar-waves/captain

![npm version](https://img.shields.io/npm/v/@trapar-waves/captain)
![npm dm](https://img.shields.io/npm/dm/@trapar-waves/captain)
![License](https://img.shields.io/github/license/Trapar-waves/Captain)
![GitHub last commit](https://img.shields.io/github/last-commit/Trapar-waves/Captain)
![GitHub Actions Workflow Status](https://img.shields.io/github/actions/workflow/status/Trapar-waves/Captain/release.yml)
![Renovate](https://img.shields.io/badge/renovate-enabled-blue)

---

[English](../README.md) | [中文](./README-CN.md) | [Русский язык](./README-RU.md)

> Trapar Waves CLI に各テンプレートの名前と説明を提供するテンプレートレジストリ。

![Captain](../assets/readme/hero.svg)

![Features](../assets/readme/headers/features.svg)

- **集中型テンプレートレジストリ：** 複数のプロジェクトテンプレート（CLI、React、Vue、LLM など）を単一の情報源から管理。
- **事前統合されたメタデータ：** 公式 Trapar Waves テンプレートパッケージのメタデータが組み込まれており、すぐに使用可能。
- **統一テンプレートリスト：** プログラムによるテンプレートへのアクセスと選択のための一貫した API（`createList`）を提供。
- **デュアルモジュールサポート：** ESM と CommonJS の両方のモジュール形式に対応し、最大限の互換性を実現。
- **型安全性：** TypeScript で記述され、完全な型定義がエクスポートされ、信頼性の高い開発体験を提供。
- **軽量：** 最小限の依存関係（`destr`、`pkg-types`、`ufo`）で小さなフットプリント。

![Tech Stack](../assets/readme/headers/tech-stack.svg)

- **言語：** TypeScript
- **ビルドツール：** Rslib（`@rslib/core`）
- **ランタイム：** Node.js
- **依存関係：** `destr`（安全な JSON パース）、`pkg-types`（package.json ユーティリティ）、`ufo`（URL ユーティリティ）
- **リント：** ESLint と `@antfu/eslint-config`

依存関係の完全なリストは [package.json](../package.json) を参照してください。

![Getting Started](../assets/readme/headers/getting-started.svg)

## 前提条件

- Node.js（>= 18.x 推奨）
- パッケージマネージャー（npm、yarn、または pnpm）

### インストール

プロジェクトの依存関係としてパッケージをインストール：

```bash
npm install @trapar-waves/captain
```

yarn の場合：

```bash
yarn add @trapar-waves/captain
```

pnpm の場合：

```bash
pnpm add @trapar-waves/captain
```

### 使用方法

プロジェクトでテンプレートリストをインポートして使用：

```ts
import { createList } from "@trapar-waves/captain";

console.log(createList);
// 名前と説明を含むテンプレートオブジェクトの配列を出力
```

![Project Structure](../assets/readme/headers/project-structure.svg)

```
├── src/
│   ├── index.ts          # エントリーポイント、パブリック API の再エクスポート
│   ├── create-list.ts    # テンプレートリスト作成ロジック
│   └── package.ts        # テンプレートパッケージメタデータ定義
├── dist/                 # コンパイル済み出力（ESM + CJS）
├── rslib.config.ts       # Rslib ビルド設定
├── eslint.config.js      # ESLint 設定
├── tsconfig.json         # TypeScript 設定
└── package.json          # プロジェクトの依存関係とスクリプト
```

## 🧹 チェックリスト

- [ ] `package.json` の `name` と `description` を変更する
- [ ] ページタイトルと favicon を差し替える
- [ ] `LICENSE` の著作権者を変更する
- [ ] `release.yml`（npm へ公開されます）と不要な `pages.yml` を削除する
- [ ] サブパス配下にデプロイする場合は `BASE_PATH` を設定する
- [ ] サンプルデータを削除する

## 🧭 どれを選ぶか

| テンプレート | こんなときに |
|---|---|
| `@trapar-waves/cli-template` | バンドルと色付きログを備えた Node CLI が欲しい |
| `@trapar-waves/vue-tailwind` | 最小構成の Vue 3 ベースが欲しい |
| `@trapar-waves/llm-template` | テスト付きの型安全な AI アプリが欲しい |
| `@trapar-waves/react-antd-pro` | エンタープライズ向け管理画面の骨組みが欲しい |
| `@trapar-waves/react-mantine-tailwind` | 既製の Mantine コンポーネントと Tailwind ユーティリティを併用したい |
| `@trapar-waves/react-tailwind` | 最小構成の React + Tailwind ベースが欲しい |
| `@trapar-waves/react-tanstack` | 型安全なルーティングとサーバー状態キャッシュが欲しい |
| `@trapar-waves/react-three-maplibre` | MapLibre 上で 3D マップを描きたい |
| `@trapar-waves/react-visgl-maplibre` | Deck.gl で大規模な地理空間可視化をしたい |

![Contributing](../assets/readme/headers/contributing.svg)

コントリビュートを歓迎します！以下の手順に従ってコントリビュートしてください：

1. リポジトリをフォーク
2. 機能ブランチを作成（`git checkout -b feature/amazing-feature`）
3. 変更をコミット（`git commit -m 'Add some amazing feature'`）
4. ブランチにプッシュ（`git push origin feature/amazing-feature`）
5. Pull Request を作成

![License](../assets/readme/headers/license.svg)

MIT License © 2025 Trapar Waves

## 👤 作者

- **Rikka:** [admin@rikka.cc](mailto:admin@rikka.cc)
- **GitHub プロフィール：** [Muromi-Rikka](https://github.com/Muromi-Rikka)

## 🔗 リンク

- **リポジトリ：** https://github.com/Trapar-waves/Captain
- **イシュー：** https://github.com/Trapar-waves/Captain/issues
- **ウェブサイト：** https://trapar-waves.github.io/website/
- **ドキュメント：** https://trapar-waves.github.io/website/docs/

---

名前は『エウレカセブン』のトラパー・ウェイヴに由来しています。