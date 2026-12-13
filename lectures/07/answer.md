# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Releasing state lock. This may take a few moments...
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
  # aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::801829805030:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }

```

- STEP 4 の apply の最後の行：website_bucket_name = "simplechat-web-e6198dabaee29fc7f560ddd524"
- STEP 4 の `cloudfront_distribution_id`： cloudfront_distribution_id = "E2HKXUVZXA5OOE"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-13T15:52:34.012000+00:00 2026/12/13/[$LATEST]8f6abf95b536454285c8911824ca155c Using model: us.amazon.nova-lite-v1:0
2026-12-13T15:52:36.246000+00:00 2026/12/13/[$LATEST]8f6abf95b536454285c8911824ca155c Bedrock response: {"output": {"message": {"content": [{"text": "「LLM」は、英語の頭字語で、多くの異なる意味を持つことがあります。具体的な意味は文脈によって異なりますが、以下にいくつかの一般的な意味を挙げます：\n\n1. **Master of Laws (LL.M.)**:\n   - 法学修士号のことで、法律の専門的な知識や研究を深めるための修士号プログラムです。通常、法学士（LL.B.）を取得した人がさらに学ぶためのものです。\n\n2. **Large Language Model (LLM)**:\n   - 機械学習、特に自然言語処理（NLP）分野で使われる用語で、大規模な言語モデルを指します。これらのモデルは膨大な量のテキストデータを使って学習され、自然言語の生成、理解、翻訳などのタスクに使用されます。例えば、Open AssistantやChatGPTは、このようなLLMに基づいています。\n\n3. **Low Level Manager (LLM)**:\n   - 企業や組織で使用されることがある役職名で、中間管理職を指します。この場合は、上級管理職や一般の従業員よりも少し上の階級に位置する役職です。\n\n4. **Legacy Learning Management (LLM)**:\n   - 企業や組織で使用されることがある用語で、従来の学習管理システム（LMS）を指すことがあります。\n\nこれらのいずれが文脈に応じて正しい意味なのかは、文脈によって異なります。具体的な文脈がわからない場合は、詳細な情報を提供していただくか、質問の文脈についてもう少し詳しく教えていただければ、より正確な解答を提供できます。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 5, "outputTokens": 369, "totalTokens": 374, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-13T15:52:36.248000+00:00 2026/12/13/[$LATEST]8f6abf95b536454285c8911824ca155c REPORT RequestId: 121d6248-4f8b-42b8-b79c-1349cbac5f68    Duration: 2237.85 ms    Billed Duration: 2238 ms        Memory Size: 128 MB     Max Memory Used: 90 MB
```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：

ログで確かめたこと：
入力トークン数、出力トークン数、合計のトークン数、入力トークンの読み込みキャッシュ、入力トークンの書き込みキャッシュ、処理時間、料金が発生した時間、メモリサイズ、最大のメモリ使用量

公開範囲：
登録されたアカウントのみが使える。
ログインしない場合、HTTP/1.1 401 Unauthorizedとなる。

構成：
画面の配信　aws_cloudfront_distribution.website
画面ファイルの保存　aws_s3_bucket.website
利用者の認証　	aws_cognito_user_pool.chatbot
APIの入り口　	aws_api_gateway_rest_api.chatbot
アプリの処理　aws_lambda_function.chat
回答の生成　Amazon Bedrock
ログ　	aws_cloudwatch_log_group.chat_lambda

月額計算：
1000回/日
入力トークン数20/回
出力トークン数500/回と仮定する
"us.amazon.nova-lite-v1:0"　入力トークン	$0.06/100MToken 出力トークン：	$0.24/100MToken
約$3.64(約545円)

- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
- AI ツールを使った箇所と、自分で確かめた範囲：
料金プランが分からずに、探すためにAIツールを使用した
- 気づき・疑問：
Cacheという項目があったので繰り返し利用した時にキャッシュが利用され料金が節約されるのではないかと考えている。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済 
- `terraform destroy` の最後の行：Releasing state lock. This may take a few moments...
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
