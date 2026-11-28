# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：
- STEP 2 の [tool call]：search_materials
fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 3 の [tool call]：
- STEP 4 の [tool call]：glossary_get_lecture_summary({'lecture': 2})
- 気づき・疑問：MCPサーバってこんな簡単に実装できるし、自社サーバでなくても簡単に接続できるのが楽でもあり、セキュリティのリスクもあると思った。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：app/mcp_server.pyにserver.tool()(tools.get_lecture_summaryを追加
- 結果：search_glossaryのdocstringを読みLLMに使い方も教えず実行した。
- 気づき・疑問：別で作ったものをLLMが実行できるようにするのは、人が作った処理をあとはAIに任せるという処理ができることなのでこれはすごいと思った。今はこういう時代なんだな…。
