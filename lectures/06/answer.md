# 第6回 解答

## 演習

- STEP 1 のツールの名前：`glossary_search_glossary`
- STEP 2 の [tool call]：`[tool call]  glossary_search_glossary({'query': '3レベル'})`
- STEP 3 の [tool call]：`[tool call]  fetch_fetch({'url': 'https://modelcontextprotocol.io/'})`
- STEP 4 の [tool call]：`[tool call]  aws_aws___search_documentation({'search_phrase': 'Amazon S3 Versioning overview', 'topics': ['general']})`
- 気づき・疑問：エージェントのコードを変更せず、設定ファイルにサーバーを追加するだけで、使えるツールが増えた。STEP 4 では、日本語で質問すると、モデルが英語の検索語を作って AWS のドキュメントを検索した。`--trace` を見ることで、モデルがどのツールを選び、どんな引数を渡し、何が返ってきたかを確認できた。

## 宿題

- 取り組んだレベル：発展
- やったこと：Codex の公式資料を読み、MCP サーバーの設定場所、起動コマンドの指定方法、URL の指定方法、設定の有効範囲を、演習の `app/mcp_servers.json` と比較した。
- 結果：演習では JSON の `mcpServers` に各サーバーを書く。Codex では TOML の `[mcp_servers.サーバー名]` に書く。どちらも、演習の `fetch` のように手元で起動する場合は `command` と `args`、`aws` のように外部で動いているサーバーに接続する場合は `url` を使う。Codex の `~/.codex/config.toml` はユーザー共通で、信頼済みプロジェクトの `.codex/config.toml` はそのプロジェクトだけに適用される。
- 気づき・疑問：演習では `fetch` も `aws` も同じツール一覧に表示されたが、実行ログを見ると、前者は Codespace 内で起動し、後者は AWS 側に接続していた。この違いを確かめてから Codex の設定例を読むと、なぜ一方には起動コマンドが必要で、もう一方には URL を書くのか理解できた。

確認日：2026年11月29日  
参照：OpenAI 公式「Model Context Protocol」 https://learn.chatgpt.com/ja-JP/docs/extend/mcp?surface=cli
