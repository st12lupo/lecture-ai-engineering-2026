# 第6回 解答

## 演習

- `--list-tools` で見えたツール名と、第3回（`--mcp` なし）との違い：
- `--mcp --trace` で見えたツール呼び出し（ツール名と引数）と、`requests` の回数：
- MCP サーバーに公開したツールと、その説明文：
- fetch サーバーを足したときのツール呼び出し（ツール名と引数）：

## 宿題

- 取り組んだレベル：基礎
- やったこと：
  - `app/mcp_server.py` の TODO の下に `server.tool()(tools.get_lecture_summary)` を 1 行書き足し、`get_lecture_summary` を MCP サーバーのツールとして公開した
  - エージェント側（`app/mcp_servers.json`・`app/agent.py`）は変更していない
- 結果：
  - `git status` で、変更されたファイルが `app/mcp_server.py` だけであることを確認した
  - `--list-tools`・`--trace`・`uv run pytest -q` の実行による確認は未実施（手元の PC に uv と API キーの環境がなかったため）
  - 想定される結果：`--mcp --list-tools` に `glossary_get_lecture_summary` が増え、「第2回では何を学びますか？」の質問で `glossary_get_lecture_summary`（`lecture=2`）が呼ばれる
- 気づき・疑問：
  - エージェントは起動するたびにサーバーへツール一覧を問い合わせるので、クライアント側を変えずにサーバー側の 1 行だけで機能を足せる。これが関数を直接登録する第3回との違いだと分かった
  - ツールの説明文は `tools.py` の docstring がそのまま使われるため、モデルが正しいツールを選べるかどうかは docstring の書き方で決まりそうだ
  - 疑問：公開するツールが増えたとき、似た説明のツールどうしをモデルがどう選び分けるのか
