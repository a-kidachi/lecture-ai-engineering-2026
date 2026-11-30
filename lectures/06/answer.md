# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：
  - 直接登録版：search_materials
  - MCP版：glossary_search_glossary
- STEP 2 の [tool call]：
  [tool call]   glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：
  [tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：
  [tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})
  [tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Using versioning S3 developer guide'})
- 気づき・疑問：
  設定ファイルに接続先を追加するだけで、エージェント本体のコードを変更せずにツールを増やせることを確認した。用語集とfetchは自分の環境で起動し、AWSのサーバーにはURLで接続するという違いがあった。また、AWSの検索では検索語を変えて2回ツールを呼び出しており、質問によって呼び出し回数が変わることが分かった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：
  app/mcp_server.pyにserver.tool()(tools.get_lecture_summary)を追加し、講義の概要を取得するツールを公開した。
- 結果：
  ツール一覧にglossary_get_lecture_summaryが追加された。「第2回では何を学びますか？」と質問し、traceで追加したツールの呼び出しを確認した。uv run pytest -qのテストもすべて通った。
- 気づき・疑問：
  サーバー側でツールを公開すると、エージェント側のコードや接続設定を変更せずに利用できた。エージェントが起動時にサーバーからツール一覧を取得する仕組みを確認できた。