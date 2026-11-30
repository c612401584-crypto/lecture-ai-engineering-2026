# 第6回 解答

## 演習
- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
  （そのあと glossary_search_glossary({'query': 'Model Context Protocol MCP'}) も呼ばれた）
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要'})
  （検索語を変えて、もう1回呼ばれた）

## 宿題
- 取り組んだレベル：基礎
- やったこと：app/mcp_server.py に server.tool()(tools.get_lecture_summary) を1行追加した。
  エージェント側（app/mcp_agent.py、app/mcp_servers.json）は変更していない。
- 結果：
  - --list-tools で、ツールが7個から8個に増え、glossary_get_lecture_summary が表示された
  - 「第2回では何を学びますか？」で glossary_get_lecture_summary({'lecture': 2}) が呼ばれ、第2回の要点をもとに回答した
  - uv run pytest -q：22 passed
- 気づき・疑問：
  - エージェントは起動のたびにサーバーへツール一覧を問い合わせるので、サーバー側を1行変えるだけで、エージェントを変えずに使えるツールが増えた
  - モデルは「第2回」という文から、整数の引数 lecture=2 を自分で作っていた。説明文に「1始まりの整数」と書いてあることが効いていると思う
  - fetch のツール説明文に「このツールでインターネットにアクセスできるようになった」とモデルに向けた文が入っていた。外部のサーバーを足すと、その説明文がそのままモデルに渡るので、提供元を確認する大切さが分かった