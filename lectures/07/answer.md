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
- STEP 4 の `cloudfront_distribution_id`：E106KLCI12OIY7
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T14:30:31.773000+00:00 2026/12/06/[$LATEST]b2831b70aa8948f39be2bed9397f3fef Using model: us.amazon.nova-lite-v1:0
2026-12-06T14:30:32.783000+00:00 2026/12/06/[$LATEST]b2831b70aa8948f39be2bed9397f3fef Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！再びのご挨拶ありがとうございます。今日はどんなことをして過ごしていますか？何か質問や相談があるなら、いつでも聞いてくださいね。元気で過ごせていますか？何か特別な計画や趣味などありますか？ぜひ教えてください！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 46, "outputTokens": 65, "totalTokens": 111, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T14:30:32.794000+00:00 2026/12/06/[$LATEST]b2831b70aa8948f39be2bed9397f3fef REPORT RequestId: b8bb71aa-b244-4706-a6e4-0f9d3d136756    Duration: 2755.51 ms       Billed Duration: 3076 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 320.02 ms
```

- 気づき・疑問：
 logに出てきたusageを見ると、"inputTokens": 46, "outputTokens": 65だった。
 実際に、一度目に「こんにちは」だけ送ったら入力は2トークンだったが、二度目に送ったときに46トークンになったのは、一度目の前のやりとりも一緒に送られているのが、数字で体感できた。


## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：チャットアプリをTerraformでAWSにデプロイし、ログイン・回答・ログ・ログインなしで実施しようとした場合に、エラー401が出力される事を確かめた。また、月額を試算した
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
    動作：日本時間 2026-12-07 9:24 に「こんにちは」と入力し、回答をus.amazon.nova-lite-v1:0モデルが生成した。トークン数は入力 2、出力 29、合計 31、Lambda＋Bedrockの時間は 2579.98 msだった。
    
    公開範囲：URLを知っていれば誰でもログイン画面までは開けるが、メールアドレスとパスワードでログインする必要がある。ログイン後、AIとチャットできるような作りとし、誰でも無制限に使えないように公開範囲を絞っている。また、新規ユーザがメールアドレスを登録してログインできるようになるわけではなく、事前にterraform.tfvars の allowed_emails に書いたアドレスのみがログインできる。ログインせずに APIを直接呼ぶと HTTP/2 401 で弾かれる。
    
    構成：
      画面の配信（CloudFront）：aws_cloudfront_distribution.website
      画面ファイルの保存（S3）：aws_s3_bucket.website
      利用者の認証（Cognito）：aws_cognito_user_pool.chatbot
      API の入口（API Gateway）：aws_api_gateway_rest_api.chatbot
      アプリの処理（Lambda）：aws_lambda_function.chat
      回答の生成（Bedrock）：aws_iam_role_policy.chat_lambda_bedrock（呼ぶ許可）、aws_lambda_function.chatの環境変数 MODEL_ID（モデルの指定）
      ログ（CloudWatch Logs）：aws_cloudwatch_log_group.chat_lambda
    
    月額試算：
      前提：質問数は 社員500人が全員 × 100回 × 20日 ＝ 1,000,000回（100万回）
            1回の入力46・出力65 (会話の履歴を少し含んだ値として46を使う)
            Amazon Nova Lite（米国東部）は、入力 100万トークンあたり 0.06ドル、出力 100万トークンあたり 0.24ドル

      1. 1か月の入力トークン ＝ 1,000,000回 × 46 → 100万トークンあたりで割ると 46
      2. 1か月の出力トークン ＝ 1,000,000回 × 65 → 100万トークンあたりで割ると 65
      3. 月額 ＝（1 × 0.06）＋（2 × 0.24）＝ 18.36 ドル


      ※ 長い会話では入力がもっと増えるので、この試算は少なめに出ている
      ※ Bedrock の推論だけの金額。Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の料金は含まない


- AI ツールを使った箇所と、自分で確かめた範囲：
    AI ツールを使った箇所
      コマンドの意味、出力のどこを見るかの説明
      必要な部分だけを出すコマンドの提示（Lambda のブロックの切り出し、grep '^Plan:' など）
      ログの各数字、terraform state list の各リソースの意味の説明
      動作・構成・月額試算の書き方の型（□ 埋め）と、書いた文への指摘
    自分で確かめた範囲
      コマンドを実行し、各ログの見方や実行内容を確認した
      ブラウザでのログインと、チャットでの動作確認
      terraform state listの一覧からリソースを選んで役割に対応づけを確認
      料金ページで Nova Lite の単価を調べ、前提を決めて計算し確認
- 気づき・疑問：
    出力の方が単価が4倍なので、費用の約85%は出力で決まっている
    「こんにちは」に返ってきた回答は、モデルのクセなのか長すぎると感じた
    人が対応する場合と比べると、どのくらいの件数から元が取れるのか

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
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。
