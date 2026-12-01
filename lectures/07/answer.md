# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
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

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`E33URSZF244QMS`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-01T02:16:49.505000+00:00 2026/12/01/[$LATEST]a05667f463394b2c8e5bd8b0e718615f Using model: us.amazon.nova-lite-v1:0
2026-12-01T02:16:50.315000+00:00 2026/12/01/[$LATEST]a05667f463394b2c8e5bd8b0e718615f Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできますか？何か質問や話したいことがありましたら、遠慮なく教えてくださいね。😊"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 32, "totalTokens": 34, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-01T02:16:50.326000+00:00 2026/12/01/[$LATEST]a05667f463394b2c8e5bd8b0e718615f REPORT RequestId: d6b7cd5c-8ca8-41bc-b29f-80064a53de02  Duration: 2671.97 ms    Billed Duration: 3020 ms  Memory Size: 128 MB       Max Memory Used: 90 MB  Init Duration: 347.98 ms
```

- 気づき・疑問：apply の前に plan を読むことで、作られるリソースが 36 個で削除がないこと、Lambda に許可される操作が Bedrock の呼び出しと共有ロールの引き受けだけであることを確かめられた。トークンなしで API を呼ぶと API Gateway が 401 を返し、Lambda のログには何も残らなかったので、認証は Lambda より手前の入口で行われていると分かった。apply ではほとんどのリソースが数秒でできたが、CloudFront だけ約 3 分かかった。初回の呼び出しには Init Duration（約 0.35 秒）が加わり、合計で約 2.7 秒かかった。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装 / 
- やったこと：配布の simplechat を Terraform で自分の AWS アカウント（us-east-1）に初回デプロイし、画面からのログインと回答、ログイン前の API が 401 になること、Lambda のログを確かめた。ログのトークン数をもとに、推論の月額を試算した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - **動作**：2026-12-01 11:16（JST）に「こんにちは」と質問。モデルは `us.amazon.nova-lite-v1:0`（自分のアカウントの Bedrock。共有ロールへの切り替えはなし）。トークン数は入力 2・出力 32（合計 34）。Lambda の実行時間は 2671.97 ms（課金 3020 ms、初回起動 347.98 ms）。メモリは 128 MB のうち 90 MB を使用。
  - **公開範囲**：画面（CloudFront の URL）は、URL を知っている人なら誰でも開ける。ただしログインできるのは `allowed_emails` に登録した自分のアドレスだけ。画面からのサインアップはできない（Cognito で管理者によるユーザー作成のみ許可）。API はトークンがないと API Gateway が 401 を返し、Lambda は呼ばれない。画面ファイルを置く S3 は一般公開を禁止し、CloudFront からだけ読める設定（OAC）。ログインしないと、質問の送信も回答の取得もできない。
  - **構成**（`terraform state list` で確認）：
    - 画面の配信：`aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website`
    - 画面ファイルの保存：`aws_s3_bucket.website` と関連設定（public_access_block・policy・cors）、`aws_s3_object.*`（index.html・config.js・JS・CSS）
    - 利用者の認証：`aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]`
    - API の入口：`aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_authorizer.cognito`（Cognito のトークンを検証）、resource・method・integration・deployment・`aws_api_gateway_stage.prod`
    - アプリの処理：`aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`、`aws_iam_role.chat_lambda`
    - 回答の生成：Amazon Bedrock（Nova Lite）。呼び出す権限は `aws_iam_role_policy.chat_lambda_bedrock`（`bedrock:InvokeModel` など）
    - ログ：`aws_cloudwatch_log_group.chat_lambda`（保存 7 日）、`aws_iam_role_policy_attachment.chat_lambda_basic`
    - このほか、state 用の S3 バケットをスクリプトで作成（Terraform の管理外）
  - **月額試算**：
    - 前提：利用者 100 人 × 1 日 10 回 × 20 日 = 月 20,000 回
    - 1 回あたりのトークン数（今回のログ）：入力 2、出力 32
    - 単価（Nova Lite、100 万トークンあたり）：入力 $0.06、出力 $0.24
    - 推論の月額 = 20,000 ×（2 × 0.06 ＋ 32 × 0.24）÷ 1,000,000 = 20,000 × 0.0000078 = **約 $0.16／月**
    - 今回は短いあいさつだけなので非常に小さい。会話を続けると、それまでの会話も入力に含まれるため、入力トークンは回数とともに増える。講義の例（入力 2,000・出力 500 トークン/回）で計算すると、40 × 0.06 ＋ 10 × 0.24 = **約 $4.80／月**
    - Lambda・API Gateway・CloudFront・S3・CloudWatch Logs にも、利用量に応じた料金が別にかかる（上の金額は無料利用枠を引く前の推論分のみ）
- AI ツールを使った箇所と、自分で確かめた範囲：手順の読み方、出力の見方、answer.md の書き方を Claude に相談した。コマンドの実行、plan の 3 点（36 to add で削除なし・作られるリソース・Lambda の権限）の確認、画面でのログインと回答、401 の確認、ログの確認は自分で行った。
- 気づき・疑問：plan を読むと、何がどこに作られ、Lambda に何の権限が与えられるかを、適用の前に確かめられた。料金は 1 回のトークン数よりも、会話の履歴が入力に積み上がることのほうが効きそうだと感じた。


### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：`simplechat/terraform/terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` から `us.amazon.nova-micro-v1:0` に変えた。コードは変えずに設定を 1 か所だけ変えて、モデルの違いが速度・費用・回答にどう表れるかを確かめるため。Nova Micro は Lite と同じ Converse API で呼び出せるので、`index.py` は変えなくてよい。
- plan の差分（最後の行と、変わるリソース）：`Plan: 0 to add, 1 to change, 0 to destroy.` 変わるのは `aws_lambda_function.chat` だけで、作り直さずに設定だけを書き換える（update in-place）。変わる値は環境変数 `MODEL_ID` の 1 か所だけ。

```text
  # aws_lambda_function.chat will be updated in-place
  ~ resource "aws_lambda_function" "chat" {
        id                             = "simplechat-chat"
        tags                           = {}
        # (32 unchanged attributes hidden)

      ~ environment {
          ~ variables = {
              ~ "MODEL_ID"                = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"
                # (1 unchanged element hidden)
            }
        }

        # (3 unchanged blocks hidden)
    }

Plan: 0 to add, 1 to change, 0 to destroy.
```

  apply の最後の行：`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`（約 8 秒で完了）

- 変更の前後の結果（同じ質問での違い）：画面を再読み込みして会話の履歴を消してから、「徳島県の名物を3つ、理由をつけて教えて」を送った。変更後の最初の 1 回は Lambda の起動時間（Init Duration）が加わるため、同じ質問を 2 回送り、2 回目と比べた。

| 項目 | 変更前：Nova Lite | 変更後：Nova Micro（2 回目） |
|---|---|---|
| ログの `Using model:` | `us.amazon.nova-lite-v1:0` | `us.amazon.nova-micro-v1:0` |
| トークン数（入力／出力） | 13 ／ 312 | 13 ／ 414 |
| 実行時間 | 2729.78 ms | 2465.71 ms |
| 1 秒あたりの出力 | 約 114 トークン | 約 168 トークン |
| 単価（100 万トークンあたり、入力／出力） | $0.06 ／ $0.24 | $0.035 ／ $0.14 |
| 1 回あたりの推論費用 | 約 $0.000076 | 約 $0.000058 |
| 回答の事実の誤り | 「徳島はうどん県」（うどん県は香川県） | 「鳴門金時はスイカ」（実際はさつまいも） |

  - 変更が公開版に反映されたことは、ログの `Using model:` が `nova-micro` に変わったことで確かめた
  - Micro は出力が約 1.3 倍に増えたのに実行時間は短く、生成が速かった。単価も低いので、出力が増えても 1 回あたりの費用は約 2 割安くなった
  - 正確さについては、どちらのモデルも、もっともらしい誤りを出した。Micro の誤りは、名物の種類そのものを取り違える大きなものだった。Micro の 1 回目にも「鳴門の渦潮は世界自然遺産に登録されている」という誤りがあった
  - `index.py` の `temperature` が 0.7 なので、同じ質問でも毎回答えが変わる。そのため、数回の比較だけでは正確さの差を断定できない

- 戻し方と、戻した結果：`terraform.tfvars` は Git で管理していないので、`git restore` ではなく、手で `model_id = "us.amazon.nova-lite-v1:0"` に書き直した。もう一度 plan を作り、差分が変更のときと逆向き（`"us.amazon.nova-micro-v1:0" -> "us.amazon.nova-lite-v1:0"`、`Plan: 0 to add, 1 to change, 0 to destroy.`）になっていることを確かめてから apply した。結果は `Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`（約 7 秒）。そのあと 11:39（JST）に質問を送り、ログの `Using model:` が `us.amazon.nova-lite-v1:0` に戻ったことを確かめた。設定 1 か所の変更なので、戻すときも同じ手順で、数秒で済んだ。

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済（2026-12-01）
- `terraform destroy` の最後の行：`Destroy complete! Resources: 36 destroyed.`（事前に `terraform plan -destroy` で `Plan: 0 to add, 0 to change, 36 to destroy.` を確認してから実行）
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`（state の過去の版 15 件と削除マーカー 8 件を削除したあと、バケットを削除）