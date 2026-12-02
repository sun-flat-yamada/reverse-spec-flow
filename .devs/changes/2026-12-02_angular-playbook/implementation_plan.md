# 実装計画: Angular（TypeScript）の SPA 向け Playbook `angular-typescript` を足す

## 目的

Angular のコードを解析対象にすると、`--playbook` に合うものが無く `_template` の雛形が置かれ、`G-ENUM-SOURCE` が FAIL する
（オーナーの指示 2026-12-02: Angular 12 などの古い版も対象）。Angular 2〜21 の SPA の分母（画面・REST の呼び出し・モジュール）を
2 経路で数える Playbook を足す。codebase-atlas と同じ内容（両リポジトリの playbooks/ は同一）。

## 方針

- `docs/authoring-playbook.md` の手順に従い、実在の OSS で走査コマンドを実測してから配布する:
  RealWorld の Angular 版（Angular 12.2.17 / 17.2.1 / 21.2.12 の 3 断面）・angular-spotify（Angular 12.1.1・Nx 73 プロジェクト）。
- 画面（NODE-EP）= ルート定義が指す部品（経路A）/ どのテンプレートにも埋め込まれない部品（経路B）。
- REST（NODE-BND）= パスの文字列を渡す HTTP 動詞の呼び出し（経路A）/ HttpClient と URL を受け取るラッパーの型を持つ受け手の呼び出し（経路B）。
- MOD = angular.json / workspace.json の projects（Nx の文字列の値も数える）。
- 版（NgModule / standalone、`loadChildren` / `loadComponent`、`*ngIf` / `@if`）で数え方を変えない。版の書き分けは spec-appendix に置く。

## 変更

- `playbooks/angular-typescript/`（README・enumeration・practices・spec-appendix・gate-snippets.sh）
- `selftest.sh`: `REAL_PBS` に追加、落とし穴ごとの合成フィクスチャの検査
- README.md / README_ja.md / docs/how-it-works.md の Playbook 一覧

## 検査

- `./selftest.sh` が base より失敗を増やさない。
- 実対象で `init.sh --playbook angular-typescript` → `gates.sh phase1` の `G-ENUM-SOURCE` が未記入で FAIL、実数を書くと PASS に転じる。
