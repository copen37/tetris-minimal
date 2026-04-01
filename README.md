# Minimal Tetris

ローカルで即プレイできる、HTML/CSS/JavaScriptのみのシンプルなテトリスです。

## 起動方法

### 方法1: ファイルを直接開く
1. `index.html` をブラウザで開く

### 方法2: ローカルサーバーで開く（推奨）
```bash
cd /Users/openclaw/.openclaw/workspace/main/tetris-minimal
python3 -m http.server 8000
```
ブラウザで `http://localhost:8000` を開く。

## 操作方法

- `←` / `→`: 左右移動
- `↑`: 回転
- `↓`: ソフトドロップ
- `Space`: ハードドロップ

## 実装済み要件

- HTML/CSS/JavaScriptのみで動作
- 単一ページ構成（`index.html`）
- ライン消去
- スコア表示
- ゲームオーバー表示
- ローカル静的ファイルで起動可能
