# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning overview'})
- 気づき・疑問：用語集､Webページ取得､AWSドキュメント検索の
各ツールが呼ばれ、結果を使って回答した。STEP 2〜4ではいずれも
モデル応答が2回だった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：app/mcp_server.py に server.tool()(tools.get_lecture_summary) を追加して講義概要を取得するツールを公開した。
- 結果：ツール一覧に glossary_get_lecture_summaryが増え、全体で
8個になった。「第2回では何を学びますか？」という質問に対しては、glossary_get_lecture_summary({'lecture': 2}) が呼びだされ、
返された講義概要をもとに回答した。（モデル応答は2回）
- 気づき・疑問：サーバー側でツールを公開すると、エージェント側を変更しなくても次回起動時にツールが認識され、質問に応じて使われることが確認された。
