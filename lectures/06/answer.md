# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：[glossary_search_glossary]
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要'})
aws_aws___search_documentation({'search_phrase': 'What is S3 Versioning Amazon S3 Developer Guide'})
- 気づき・疑問：JSONファイルにツールの名前や引数を書き込むだけで、エージェントがツールを使えるようになった。自分でコーディングする必要がなく、手軽で良いと感じた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 
- やったこと：glossary_get_lecture_summary を公開するツールに追加した。
- 結果：app.mcp_agent --list-toolsで本ツールが認識された。
"第2回では何を学びますか？"という質問で、glossary_get_lecture_summary({'lecture': 2})としてtool call を行うことができた。
- 気づき・疑問：エージェントにはMCPサーバーが公開しているツールしか見えていないことがわかった。このため余計なツールは登録しないようにすることでコンテキストの節約や、ミスを減らせると考えた。
