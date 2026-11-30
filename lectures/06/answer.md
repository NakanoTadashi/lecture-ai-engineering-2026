# 第6回 解答

## 演習

- STEP 1 のツールの名前：`glossary_search_glossary`
  - 従来のエージェントでは `search_materials` と `make_quiz` が表示された。
  - どちらもツールの名前・説明文・引数を確認できた。

- STEP 2 の [tool call]：

```text
[tool call]   glossary_search_glossary({'query': '3レベル'})
```

- STEP 3 の [tool call]：

```text
[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
```

- STEP 4 の [tool call]：

```text
[tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})
[tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': '"Using versioning" Amazon S3 S3 バージョニングとは'})
```

- 気づき・疑問：
  - 接続先を設定ファイルに追加するだけで、エージェント本体のコードを変えずに利用できるツールが増えた。
  - `command` を指定する用語集・fetchサーバーは自分の環境で起動し、`url` を指定するAWSサーバーは外部へ接続するという違いを理解した。
  - `--trace` により、モデルが選んだツール・引数・返された情報を確認できた。AWS検索では検索語を変えて2回検索していた。

## 宿題

- 取り組んだレベル：基礎

- やったこと：
  `app/mcp_server.py` に `server.tool()(tools.get_lecture_summary)` を追加し、講義概要を取得する関数をMCPツールとして公開した。
  基礎課題では、`app/mcp_agent.py` と `app/mcp_servers.json` は変更していない。

- 結果：
  回答記入前の `git status --short` で、変更が `app/mcp_server.py` だけであることを確認した。
  ツール一覧に `glossary_get_lecture_summary` が増え、全体のツール数は7個から8個になった。
  「第2回では何を学びますか？」と質問し、次の呼び出しを確認した。

```text
[tool call]   glossary_get_lecture_summary({'lecture': 2})
```

  ツールから第2回の講義概要が返り、その内容に基づく回答が得られた。モデル応答は2回だった。
  `uv run pytest -q` の結果は `22 passed in 4.57s` で、すべてのテストに成功した。

- 気づき・疑問：
  エージェントは起動時にMCPサーバーからツール一覧を取得するため、サーバー側でツールを公開すれば、エージェント本体や接続設定を変更せずに利用できると理解した。
  一覧への追加に加えて、実際の質問で適切な引数とともに呼び出されることをtraceで確認する重要性を学んだ。
