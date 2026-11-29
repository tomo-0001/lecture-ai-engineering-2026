# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：
- STEP 2 の [tool call]：[tool call]   glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：[tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})
- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：
app/mcp_server.pyに以下を追加した

```
server.tool()(tools.get_lecture_summary)
```

- 結果：
1. 以下の質問をした
```
uv run python -m app.mcp_agent --trace "第2回では何を学びますか？"
```

2. 得られた回答は以下の通り

```
合わせるQLoRAとの違いや、過学習への注意点も扱います。
- **演習**：Google Colab上で小さなモデルを架空FAQデータでLoRA学習させ、学習前後での出力変化などを実際に体験します。

関連回：第2回

--- trace ---
[tool call]   glossary_get_lecture_summary({'lecture': 2})
[tool return] glossary_get_lecture_summary -> # 第2回 ファインチューニングとLoRA
```

テスト実施結果

## この回のねらい

- 事前学習とファインチューニングの違い、ファインチューニングが向く場面と向かない場面を理解する
- LoRAの考え方を理解し、Google Colab上で小さなモデルを…
[usage] 入力 5,942 tokens / 出力 235 tokens / モデル応答 2 回
```

- 気づき・疑問：
今までMCPのことをよくわかっておらず、外部ツールの呼び出しと思っていたが、サーバー上の関数集であり、外部ツールが公開しているツールを使っているということが分かった。
宿題中、pytestが導入されていなかったので躓いた。uv add することで解決した。