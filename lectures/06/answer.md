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
- 結果：
- 気づき・疑問：