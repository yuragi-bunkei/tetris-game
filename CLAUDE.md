# tetris-game

ブラウザで動くテトリス。`index.html` 1ファイルのみの静的サイト（HTML/CSS/JS すべて同一ファイル内）。

## 開発

- ビルド・依存関係・テストは一切なし。`index.html` を直接編集する。
- 動作確認はブラウザで `index.html` を開くだけ（例: `python3 -m http.server` でも可）。
- 外部ライブラリ・CDN は使わない方針。自己完結を保つこと。

## コード構成（index.html 内）

- `<style>`: レイアウトとレスポンシブ対応（640px 以下でタッチ UI に切替）
- `<script>`: ゲームロジック一式
  - 盤面: `COLS=10, ROWS=20`、`board` は 2 次元配列
  - `SHAPES`/`COLORS`: 7 種のテトロミノ定義
  - 主要関数: `valid`（衝突判定）、`merge`、`clearLines`、`drop`、`draw`、`init`
  - 入力: キーボード（矢印 + Space）、タッチボタン、キャンバス上のスワイプの 3 系統。
    操作を追加・変更する際は 3 系統すべてに反映すること。

## 表記

- UI 文言は日本語（`lang="ja"`）。
