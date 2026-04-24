# Claude Desktop × Blender MCP セットアップ手順 (Windows)

Claude DesktopからBlenderをAIで操作できるようにする手順をまとめます。

## 前提条件

- Windows 10/11
- [Blender](https://www.blender.org/) インストール済み
- [Claude Desktop](https://claude.ai/download) インストール済み
- Python インストール済み（`python --version` で確認）

---

## 1. blender-mcp をクローン・インストール

```powershell
git clone https://github.com/ahujasid/blender-mcp.git
cd blender-mcp
python -m pip install -e .
```

---

## 2. uv / uvx をインストール

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

インストール後、PATHを通す（現在のセッション用）：

```powershell
$env:Path = "C:\Users\<ユーザー名>\.local\bin;$env:Path"
```

確認：

```powershell
uvx --version
```

---

## 3. Blender アドオンをインストール

1. Blender を起動
2. Edit → Preferences → Add-ons → **Install**
3. `blender-mcp/addon.py` を選択して有効化

---

## 4. Claude Desktop の設定ファイルを編集

設定ファイルの場所：

```
C:\Users\<ユーザー名>\AppData\Roaming\Claude\claude_desktop_config.json
```

以下の内容を追記（`mcpServers` を追加）：

```json
{
  "mcpServers": {
    "blender": {
      "command": "C:\\Users\\<ユーザー名>\\.local\\bin\\uvx.exe",
      "args": ["--python", "3.12", "blender-mcp"]
    }
  }
}
```

> **注意：** `<ユーザー名>` は自分のWindowsユーザー名に置き換えてください。
>
> Python 3.14 では依存パッケージ `pyiceberg` のビルドに失敗します（`Microsoft Visual C++ 14.0` が必要なため）。`--python 3.12` を指定することで uvx が自動的に Python 3.12 を使用します。

---

## 5. Claude Desktop を再起動

Claude Desktop を完全に終了して再起動します。

設定画面（開発者 → ローカルMCPサーバー）で `blender` が **running** になっていれば成功です。

---

## トラブルシューティング

| エラー | 原因 | 対処 |
|--------|------|------|
| `No module named blender_mcp.__main__` | `python -m` では起動不可 | `uvx` に切り替える |
| `spawn uvx ENOENT` | Claude DesktopがuvxのPATHを認識していない | 設定ファイルに絶対パスで指定する |
| `Failed to build pyiceberg` | Python 3.14非対応 | `--python 3.12` を引数に追加する |
| `blender-mcp==0.x.x` not found | 存在しないバージョンを指定 | バージョン指定を削除してlatestを使う |

---

## 動作確認

接続後、Claude に以下のように話しかけるとBlenderを操作できます：

- 「シーンに球体を追加して」
- 「立方体を赤くして」
- 「ライトをシーンに追加して」

---

## 参考リポジトリ

- [ahujasid/blender-mcp](https://github.com/ahujasid/blender-mcp)
- [astral-sh/uv](https://github.com/astral-sh/uv)
