# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：
- STEP 2 の [tool call]：[tool call]   glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'}), [tool call]   glossary_search_glossary({'query': 'MCP'})
- STEP 4 の [tool call]：[tool call]   fetch_fetch({'url': 'https://docs.aws.amazon.com/ja_jp/AmazonS3/latest/userguide/Versioning.html'})
- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 　
- やったこと：mcp_server.pyにglossary_get_lecture_summaryのツールを追加し、呼び出せることを確認する。
- 結果：呼び出すことができることを確認した。
- 気づき・疑問：複数のエージェントから呼び出すことを考えたときは有用に感じた。今回は特に必要を感じなかった。
