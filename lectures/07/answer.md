# 第7回 解答

実施日：2026年12月4日／取り組んだ範囲：基礎・実装

## 演習・基礎

- plan：`Plan: 36 to add, 0 to change, 0 to destroy.`
- 初回デプロイ：完了。招待メール、ログイン、回答を確認（初回applyの完了行は未転記）。
- CloudFront ID：`E2EK7F8BYGGY0S`
- 認証：トークンなしのAPI呼び出しは`HTTP/2 401`。チャットは登録ユーザーのみ利用でき、自由な新規登録は禁止。
- モデル：`us.amazon.nova-lite-v1:0`。自分のアカウントでは日次トークン制限エラーとなり、アプリが共有Bedrockへ切り替えたことをログで確認。

| 役割 | サービス・主なリソース |
|---|---|
| 画面配信・保存 | CloudFront `website`、S3 `website`（S3は公開禁止） |
| 認証 | Cognito `chatbot`、`allowed` |
| API受付 | API Gateway `chatbot`、Cognito authorizer |
| 処理・推論 | Lambda `chat`、Bedrock Nova Lite |
| ログ | CloudWatch Logs `chat_lambda`（保持7日） |
| 管理記録 | S3のstate用バケット |

月額試算：月20,000回（100人×10回×20日）、毎回入力8・出力321トークンと仮定。入力100万トークン0.06 USD、出力0.24 USDとして、推論費用は以下のとおり。

```text
20,000 × (8 × 0.06 + 321 × 0.24) ÷ 1,000,000 = 1.5504 USD／月
```

通常単価・無料枠適用前の試算で、今回の実請求額ではない。会話履歴が増えると入力も増え、他のAWSサービス料金は別途かかる。
出典：[料金ページ](https://aws.amazon.com/bedrock/pricing/)／[AWS公式のNova単価表](https://aws.amazon.com/blogs/machine-learning/effective-cost-optimization-strategies-for-amazon-bedrock/)（2026年12月4日確認）。

<details>
<summary>STEP 3：Lambdaのplan（IDは伏字）</summary>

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

</details>

<details>
<summary>STEP 5：実行ログ</summary>

モデル・共有ロールへの切り替え・実行時間の行：

```text
2026-12-04T10:25:21.245000+00:00 2026/12/04/[$LATEST]a619b43369074b9f90456c0777b51c60 Using model: us.amazon.nova-lite-v1:0
2026-12-04T10:25:22.814000+00:00 2026/12/04/[$LATEST]a619b43369074b9f90456c0777b51c60 Switching to the shared Bedrock role (temporary, for lecture 7): arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock
2026-12-04T10:25:26.006000+00:00 2026/12/04/[$LATEST]a619b43369074b9f90456c0777b51c60 REPORT RequestId: 32cba863-6d03-477d-8950-52cec2f09771  Duration: 6580.61 ms    Billed Duration: 6929 ms    Memory Size: 128 MB    Max Memory Used: 92 MB    Init Duration: 348.20 ms
```

同じリクエストの`Bedrock response:`（10:25:25.995 UTC）から終了理由・使用量を抜粋：

```json
{"stopReason":"end_turn","usage":{"inputTokens":8,"outputTokens":321,"totalTokens":329,"cacheReadInputTokenCount":0,"cacheWriteInputTokenCount":0}}
```

</details>

## 実装

- 変更：`simplechat/lambda/index.py`の`maxTokens`を512→128に変更。出力量と回答の完結性を比較した。
- 差分：`Plan: 0 to add, 1 to change, 0 to destroy.`。Lambdaの`source_code_hash`のみ更新。
- 比較：同じ質問「クラウドとは何ですか？」を使用。ログで以下を確認した。

| 項目 | 変更前 | 変更後 |
|---|---:|---:|
| 生成上限 | 512 | 128 |
| 入力／出力トークン | 8／321 | 8／128 |
| 終了理由 | `end_turn` | `max_tokens` |
| Lambda実行時間 | 6580.61 ms | 5220.87 ms |

変更後は文章の途中で停止した。生成量の上限は、費用と回答の完結性を合わせて設定する必要がある。実行時間は各1回の参考値。

戻し方：上限を512へ戻し、`terraform plan -out=day7-restore.tfplan`後、`terraform apply day7-restore.tfplan`で反映した。

```text
Apply complete! Resources: 0 added, 1 changed, 0 destroyed.
```

## AIの利用

ChatGPTで手順・ログ・費用試算・提出文を整理した。編集、コマンド実行、plan確認、ログイン、質問、ログ取得は自分で行った。

## 片付け

実施済み（2026年12月4日）。

```text
Destroy complete! Resources: 36 destroyed.
バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。
```

state内に管理中の資源がないことを確認し、16件のバージョンと9件の削除マーカーも削除した。S3、CloudFront、Lambda、API Gateway、Cognito、CloudWatch Logsの一覧を照会し、今回の対象が残っていないことを確認した。
