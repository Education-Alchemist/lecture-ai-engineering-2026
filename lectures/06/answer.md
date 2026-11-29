# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary、glossary_get_lecture_summary
- STEP 2 の [tool call]：[tool call]   glossary_get_lecture_summary({'lecture': 2})
- STEP 3 の [tool call]：
- STEP 4 の [tool call]：
- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 
- やったこと：
app/mcp_server.py に server.tool()(tools.get_lecture_summary) を追加し、講義内容を取得するツールをMCPサーバーに登録した。
- 結果：
--list-tools で glossary_get_lecture_summary が追加されたことを確認した。「第2回では何を学びますか？」と質問したところ、[tool call] glossary_get_lecture_summary({'lecture': 2}) が表示され、第2回「ファインチューニングとLoRA」の講義内容を取得して回答できた。pytestによるテストは実施していない。
- 気づき・疑問：
MCPサーバーにツールを登録することで、エージェント側のコードを変更せずに利用できる機能を追加できることが分かった。また、--trace によってAIが実際に呼び出したツールを確認できた。
