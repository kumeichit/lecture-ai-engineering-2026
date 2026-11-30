# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：[glossary_search_glossary]
- STEP 2 の [tool call]： glossary_search_glossary({'query': '3レベル'})

- STEP 3 の [tool call]： fetch_fetch({'url':'https://modelcontextprotocol.io/'})

- STEP 4 の [tool call]： aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})


- 気づき・疑問：
awsで本来は設定に"type": "http"が必要？

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：発展
- やったこと：Claude CodeのMCP呼び出しと今回の実習のMCPサーバ― との設定の相違
- 結果：
Claude Codeの場合、MCPサーバの追加はclaude mcp addで実施します。リモートとローカルでコマンドが違い、ローカルで動くもの（stdio）はclaude mcp add <名前> -- <コマンド> [引数]、リモートのものはclaude mcp add --transport http <名前> <URL>です。保存先は、localとproject およびuserにわかれます。設定後はclaude mcp listか、Claude Code内の/mcpで接続状態を確認できます。

- 気づき・疑問：
認証設定がもう少し必要ではないかと思いました。
