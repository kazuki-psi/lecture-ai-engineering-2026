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
- STEP 4 の `cloudfront_distribution_id`："E34OSIVJ2ZSRF0"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-02T11:48:21.647000+00:00 2026/12/02/[$LATEST]1d517ec6990c41fcb92008f48dc587d8 Using model: us.amazon.nova-lite-v1:0
2026-12-02T11:48:22.751000+00:00 2026/12/02/[$LATEST]1d517ec6990c41fcb92008f48dc587d8 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなお手伝いができますか？質問や話題があれば、どんどん話してくださいね！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 26, "totalTokens": 28, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-02T11:48:22.768000+00:00 2026/12/02/[$LATEST]1d517ec6990c41fcb92008f48dc587d8 REPORT RequestId: 8a30c80c-8cf9-4dab-9452-e2f70bfa6fe7    Duration: 3019.44 ms  Billed Duration: 3374 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 354.09 ms
```

- 気づき・疑問：指示どうりに進めたら完了することはできたが、何がどう動いているのかよくわからないまま終わってしまった印象。宿題で理解を深めたい。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装 / 発展1 / 発展2
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
     - 動作：時刻は、2026-12-02T11:48:21.647000+00:00。モデルは、us.amazon.nova-lite-v1:0、トークン数はinputTokens": 2, "outputTokens": 26。実行時間は3019.44 ms。
     - 公開範囲：URLは誰でも開ける。ログインできるのはallowed_emailsにあるもののみ。画面には Create Account のタブはなく、allowed_emails にないアドレスでは、サインアップもログインもできない。ログインしないとチャットはできない。
     - 構成：
     ```  
    画面の配信：CloudFront（aws_cloudfront_distribution.website）
    画面ファイルの保存：S3（aws_s3_bucket.website、aws_s3_object.index_html、aws_s3_object.frontend[...]、aws_s3_object.config_js）
    利用者の認証：Cognito（aws_cognito_user_pool.chatbot、aws_cognito_user_pool_client.chatbot、aws_cognito_user.allowed[0]）
    API の入口：API Gateway（aws_api_gateway_rest_api.chatbot、aws_api_gateway_resource.chat、aws_api_gateway_method.chat_post、aws_api_gateway_authorizer.cognito など）
    アプリの処理：Lambda（aws_lambda_function.chat）
    回答の生成：Lambda から Bedrock を呼び出す。モデル呼び出し権限は aws_iam_role_policy.chat_lambda_bedrock で設定している（Bedrock 自体のリソースはこの state にはない）
    ログ：CloudWatch Logs（aws_cloudwatch_log_group.chat_lambda）
    ```
     - 月額試算：
     ```
     1か月の質問数は、
     利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回と仮定
     1 回あたりの入力・出力のトークン数は、3回のchatの平均で入力105.33、出力248
     入力単価$0.06、出力単価$0.24
     推論の月額 = 質問数 ×（入力トークン数 × 入力単価 ＋ 出力トークン数 × 出力単価）
     = 2.107×$0.06+4.96×$0.24=$0.1264+$1.1904=$1.3168≈$1.32
     推論料金は約$1.32/月
     ```
- AI ツールを使った箇所と、自分で確かめた範囲：公開範囲はcopilotに質問ののち、problem.mdで確かめた。構成はlistの出力をcopilotに要約してもらった。月額試算の単価などは自分で確かめた。
- 気づき・疑問：構成はわかったが、それぞれのサービスの詳細までは理解できていないので疑問は残る。チャットの入出力は実際どのくらいのトークン数がどうなるかはわからないと思った。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：モデルを変更した。モデルが変わった時の挙動を調べるため。
- plan の差分（最後の行と、変わるリソース）：
Plan: 0 to add, 1 to change, 0 to destroy.

Changes to Outputs:
  ~ model_id                   = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"
- 変更の前後の結果（同じ質問での違い）：最近のアメリカ大統領選挙について尋ねたところ、意外にもmicroの方が候補の詳細や日程について詳細に答えてきた。
- 戻し方と、戻した結果：terraform.tfvars を書き換えてもどし、モデルが元のものに戻った。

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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：Versions: 19 件を削除しました。
DeleteMarkers: 12 件を削除しました。
バケット --- を削除しました。
