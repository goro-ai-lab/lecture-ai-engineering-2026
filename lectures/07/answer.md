# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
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
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`："E1PTQFQ7ORBD77"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
Using model: us.amazon.nova-lite-v1:0
Bedrock response: {"output": {"message": {"content": [{"text": "Amazon S3は、オブジェクトストレージサービスであり、大量のデータを保存し、保護し、長期的に保管するための手段を提供します。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 13, "outputTokens": 35, "totalTokens": 48, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
REPORT RequestId: d552ab10-8e9f-4ea7-980d-f0380d1b9268    Duration: 4466.25 ms Billed Duration: 4782 ms        Memory Size: 128 MB     Max Memory Used: 92 MB  Init Duration: 314.94 ms
```

- 気づき・疑問：
CLIからの直接呼び出しは日次制限で失敗したが、チャット画面からは回答を取得できた。認証なしのAPI呼び出しでは想定どおり401が返り、ログイン後の質問はLambdaのログで処理を確認できた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：TerraformでチャットアプリをAWSにデプロイし、ブラウザからの質問と回答、未認証時のAPI応答、CloudWatchの実行ログを確認した。
- 基礎の記録
  - 動作：ログイン後に「Amazon S3の役割を一文で教えてください。」と質問し、日本語の回答を得た。CloudWatch Logsで同じリクエストの完了記録（2026年12月6日22時49分27.821秒、日本時間）を確認した。モデルは `us.amazon.nova-lite-v1:0`、入力13トークン、出力35トークン、Lambdaの実行時間は4,466.25 msだった。
  - 公開範囲：URLを知っている人はログイン画面を開ける。自己サインアップは無効で、チャットを使えるのは招待されてログインした利用者に限られる。認証トークンを付けずにAPIを呼ぶと `HTTP/2 401` が返った。
  - 構成：CloudFrontがS3に保存した画面を配信し、Cognitoがログインを受け付ける。API Gatewayがトークンを検証した後、LambdaがBedrockに質問を送る。Lambdaの処理はCloudWatch Logsで確認できる。
  - 月額試算：100人が1日10回、月20日使うと仮定した（月20,000回）。毎回が今回の一問一答と同じ長さなら、月の入力は26万トークン、出力は70万トークンになる。Nova Liteの100万トークン当たりの単価（入力0.06米ドル、出力0.24米ドル）で、推論費用は 0.26 × 0.06 ＋ 0.70 × 0.24 ＝ **0.1836米ドル／月**。無料枠適用前で、Lambdaなど他のサービスの利用料は別途かかる。[Amazon Bedrockの料金](https://aws.amazon.com/bedrock/pricing/)・[AWSによるNova Liteの単価説明](https://aws.amazon.com/blogs/machine-learning/customizing-text-content-moderation-with-amazon-nova/)
- AIツールを使った箇所と、自分で確かめた範囲：コマンドの説明、単価の確認、試算と記録の整理にはAIを使った。自分ではplanを読んでapplyを実行し、ブラウザでの回答、未認証時の401、ログに残った実行時刻・トークン数・実行時間を確かめた。
- 気づき・疑問：画面で読んだ回答をログと照らし合わせると、どのモデルがどれだけのトークンを使い、何秒かかったかまで分かった。会話を続けると入力がどのくらい長くなり、今回の試算とどの程度差が出るかも確かめたい。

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

- 片付けの状況：後で行う（次回、実装の動作確認と結果の記録を終えた後（１週間程度））
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
