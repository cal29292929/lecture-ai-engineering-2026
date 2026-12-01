# 第7回 解答 (文字列)

## 演習

<!-- - アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- 実施状況 (2026-12-01 時点): STEP 1〜6 を実施し、デプロイと動作確認を完了した。演習は自分の fork の GitHub Codespaces で、運営が配布する AWS アカウントへ `aws sso login` (デバイスコード) して行った。AWS アクセスポータルでのパスワード新規登録とアプリへのサインインは本人が行い、ブラウザでも 1Password の保存済みログインでサインインしてチャットを送信した。
- STEP 3 の plan の最後の行:
  Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック (`# aws_lambda_function.chat will be created` の行から、対応する `}` まで) :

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

- STEP 4 の apply の最後の行:
  Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`:
  E24FNIN5SJKW32
- STEP 5 のログイン前の API の結果 (`curl` の 1 行目) :
  {"message":"Unauthorized"}
- STEP 5 の Lambda のログ (STEP 5 の手順 7 のコマンドで表示された行) :

```text
2026-12-01T05:19:51.156000+00:00 2026/12/01/[$LATEST]e34f0522358f40e4bf644de6aa9893e4 Using model: us.amazon.nova-lite-v1:0
2026-12-01T05:19:51.897000+00:00 2026/12/01/[$LATEST]e34f0522358f40e4bf644de6aa9893e4 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできるでしょうか？質問や話したいことがあれば、遠慮なく教えて下さいね。😊"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 30, "totalTokens": 32, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-01T05:19:51.918000+00:00 2026/12/01/[$LATEST]e34f0522358f40e4bf644de6aa9893e4 REPORT RequestId: 60f8969b-aeaf-485f-94cd-5bf2e7238d4e	Duration: 2553.34 ms	Billed Duration: 2926 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 371.94 ms
2026-12-01T05:21:40.095000+00:00 2026/12/01/[$LATEST]e34f0522358f40e4bf644de6aa9893e4 Using model: us.amazon.nova-lite-v1:0
2026-12-01T05:21:40.699000+00:00 2026/12/01/[$LATEST]e34f0522358f40e4bf644de6aa9893e4 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどのようなお手伝いができますか？何か質問があれば、遠慮なく聞いてくださいね。元気に過ごせていますか？"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 36, "totalTokens": 38, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-01T05:21:40.717000+00:00 2026/12/01/[$LATEST]e34f0522358f40e4bf644de6aa9893e4 REPORT RequestId: 94e491c9-323c-4d2e-8719-2a1008a8e23f	Duration: 639.86 ms	Billed Duration: 640 ms	Memory Size: 128 MB	Max Memory Used: 90 MB
```

- 気づき・疑問: plan で作られるのは 36 リソースで、Lambda の実行ロールに付く権限は `bedrock:InvokeModel`、`bedrock:InvokeModelWithResponseStream` と、共有の Bedrock のロールへの `sts:AssumeRole` に限られていることを、plan を目で読んで確かめた。共有の Bedrock への切り替えを示す `Switching to the shared Bedrock role` の行は、今回のログには出なかった（自分のアカウントの Bedrock が使えた）。problem.md のフィルター付きログ確認コマンド（`--filter-pattern '"?Using model" ?"Bedrock response" ?REPORT'`）は、2 回実行しても何も表示されなかったため、フィルターなしで取得したログから該当行を抜き出して貼った。`terraform.tfvars` と `backend.hcl` は `.gitignore` で Git に入らないようにしてある。

## 宿題

<!-- 基礎・実装・発展1・発展2 の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎・実装・発展1・発展2まで完了。
- やったこと：
  - 公式の problem.md（lectures/07）を読み、演習の STEP 1〜6 と宿題 4 レベルの手順・記録項目を確認した
  - 発展1 の手順 1（最小の 1 リクエスト）を、手元の環境から Gemini API に対して実施し、応答の形を確認した（詳細は発展1 の記録）
  - 発展1 の Lambda コード（`index.py` の Gemini 接続版）と `lambda.tf` への追加分、発展2 の `lambda_alias.tf` と変数・出力の追加分、`terraform.tfvars` の記入テンプレートを、`problem.md` の手順どおりに準備した（`reference/` に保存。AWS への適用はしていない）。Gemini 接続版のコードは、ローカルのスタンプを使って動作確認（会話履歴の役割変換・入力チェック）まで済ませた
  - 基礎の月額試算を、STEP 5 のログの実トークン数と Amazon Bedrock の料金ページ（2026-12-01 確認）で計算した（下の基礎の記録）
  - 実装として、`terraform.tfvars` の `model_id` を `us.amazon.nova-micro-v1:0` に変え、plan の差分を読んで再デプロイし、同じ質問で動作を確かめたうえで、元に戻して再デプロイした（下の実装の記録）
  - 発展1として、LLM の接続先を Gemini API（`gemini-3.5-flash-lite`）に変え、plan の差分を読んで再デプロイし、同じ質問で動作を確かめたうえで、Bedrock に戻して再デプロイした（下の発展1の記録）。API キーは Secrets Manager に保存し、コードや answer.md には書いていない
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：確認済み。公開 URL でサインインし、ブラウザから「こんにちは」を送信すると「こんにちは！今日はどのようなお手伝いができますか？何か質問があれば、遠慮なく聞いてくださいね。元気に過ごせていますか？」と返った（2026-12-01 14:21）。本人のスマホからも同じ質問で応答を確認した（14:19）。ログインせずに chat API を呼ぶと 401 Unauthorized が返り、Lambda は呼ばれなかった。サインインは本人がスマホで実施し、ブラウザでは 1Password の保存済みログインでサインインした。
  - 公開範囲：画面と API は Cognito で認証し、ログインできるのは `terraform.tfvars` の `allowed_emails` に書いたアドレスだけ。サインアップはできない（画面に Create Account のタブはない）。ログインせずに API を呼ぶと、API Gateway が 401 を返す。Lambda は呼ばれない。
  - 構成：CloudFront（画面の配信）/ S3（画面ファイルの保存と、state 用バケット）/ Cognito（利用者の認証）/ API Gateway（API の入口）/ Lambda（`simplechat-chat`、Python 3.14、メモリ 128 MB、タイムアウト 30 秒）/ Bedrock（Amazon Nova Lite、`us.amazon.nova-lite-v1:0`、us-east-1、回答の生成）/ CloudWatch Logs（ログ、保持 7 日）。作られたリソースは 36（`allowed_emails` 1 件の場合）。
  - 月額試算：前提は質問数 20,000 回/月（利用者 100 人 × 1 日 10 回 × 20 日、problem.md の例）。1 回あたりのトークン数は STEP 5 のログの実測値を使う（ブラウザからの「こんにちは」：入力 2 トークン、出力 36 トークン）。使ったモデルは `us.amazon.nova-lite-v1:0`（Amazon Nova Lite）。単価は Amazon Bedrock の料金ページで確認：入力 $0.06 / 100万トークン、出力 $0.24 / 100万トークン。推論の月額は、入力 20,000 回 × 2 トークン = 40,000 トークン × $0.06 / 100万トークン = $0.0024、出力 20,000 回 × 36 トークン = 720,000 トークン × $0.24 / 100万トークン = $0.1728、合計 $0.1752 ≒ $0.18/月。参考：スマホからの「こんにちは」は入力 2 トークン・出力 30 トークンで、同じ計算だと $0.1464 ≒ $0.15/月。あいさつ程度の短いやりとりではこの水準だが、会話が長くなると入力（履歴を含む）・出力ともに増える。講義スライドの仮定（1 回あたり入力 2,000・出力 500 トークン）では、入力 40 × $0.06 + 出力 10 × $0.24 = $4.80/月になる。Lambda・API Gateway・CloudFront・S3・CloudWatch Logs は、無料利用枠を引く前の概算で約 $0.16/月（Lambda 約 $0.031：20,000 回 × 0.64 秒 × 128 MB、API Gateway $0.07：20,000 回 × $3.50/100万回、CloudFront 約 $0.036：画面読み込み 2,000 回分、S3 約 $0.001、CloudWatch Logs 約 $0.021）。合計（無料利用枠を引く前）は約 $0.34/月。無料利用枠（Lambda 月 100万回・40万 GB-秒、API Gateway 月 100万回（12 か月間）、CloudFront 月 1 TB のデータ転送、S3 5 GB など）に収まる分は実際には請求されない。Bedrock の推論（約 $0.18/月）は無料利用枠がないため、そのままかかる。現実的な会話量（スライドの仮定）では推論が約 $4.80/月になり、合計は約 $5/月程度になる。
- AI ツールを使った箇所と、自分で確かめた範囲：教材の読み込み、発展1 の API 仕様の確認、コードと設定ファイルの準備、answer.md の下書きは AI ツール（Muse）が行った。Gemini API への最小リクエストは、実際に API を呼んで応答を確認した。AWS へのデプロイ、公開 URL での動作確認、ログの確認は、Codespaces とブラウザで実施し、表示された結果を記録した。AWS アクセスポータルでのパスワード新規登録とアプリへのサインインは本人が行った。
- 気づき・疑問：実行先が運営配布のアカウントで、SSO の初回ログインを含め本人の操作が前提になっていた。plan を読んでから apply すること、公開 URL やアカウント ID を `answer.md` に残さない決まりは、実務での変更管理と秘密情報の扱いにそのまま通じると思った。

### 実装 の記録

- 変更理由：`terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` から `us.amazon.nova-micro-v1:0` に変え、モデルを 1 か所だけ変更したときの差分と動作を確かめるため。Nova Micro は Nova Lite より軽量・安価なモデルで、Amazon Bedrock の料金ページ（2026-12-01 確認）では入力 $0.035 / 100万トークン、出力 $0.14 / 100万トークン（Lite は入力 $0.06、出力 $0.24）。
- plan の差分（`terraform plan -out=day7.tfplan`、最後の行は `Plan: 0 to add, 1 to change, 0 to destroy.`）：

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
```

- 適用の結果：`terraform apply day7.tfplan` で `Apply complete! Resources: 0 added, 1 changed, 0 destroyed.` となり、`terraform output model_id` が `us.amazon.nova-micro-v1:0` になった。想定外の削除・置換はなかった。
- 動作の結果（同じ質問「こんにちは」、会話をクリアしてから送信、2026-12-01 14:54）：応答は「こんにちは！今日はどんなことをお手伝いできますか？質問があれば遠慮なく教えてください。」と返った。Lite の応答（「こんにちは！今日はどのようなお手伝いができますか？何か質問があれば、遠慮なく聞いてくださいね。元気に過ごせていますか？」）より少し短く、語尾の「ね」や最後の問いかけがないぶん簡潔だった。ログは次のとおり。

```text
2026-12-01T05:54:01.308000+00:00 2026/12/01/[$LATEST]d3f19412e20b46549f5491b4da8dd33a Using model: us.amazon.nova-micro-v1:0
2026-12-01T05:54:01.999000+00:00 2026/12/01/[$LATEST]d3f19412e20b46549f5491b4da8dd33a Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできますか？質問があれば遠慮なく教えてください。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 23, "totalTokens": 25, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-01T05:54:02.008000+00:00 2026/12/01/[$LATEST]d3f19412e20b46549f5491b4da8dd33a REPORT RequestId: 1b653240-3967-4efa-ad24-06359a02e0f9	Duration: 2425.14 ms	Billed Duration: 2740 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 314.12 ms
```

- トークン数と料金の比較（同じ質問「こんにちは」、会話をクリアした状態）：Lite は入力 2・出力 36・合計 38 トークン、Micro は入力 2・出力 23・合計 25 トークン。Micro の方が出力が短かった。20,000 回/月で計算すると、Lite は推論 $0.18/月、Micro は入力 20,000 × 2 × $0.035 / 100万 = $0.0014、出力 20,000 × 23 × $0.14 / 100万 = $0.0644、合計 $0.0658 ≒ $0.07/月。同じトークン数（入力 2・出力 36）で比べると Micro は $0.10/月で、Lite の約 57% になる。実行時間は、Micro がコールドスタートで Duration 2425.14 ms（Init Duration 314.12 ms）で、Lite のコールドスタート（2553.34 ms、Init 371.94 ms）と同程度だった。なお、Lite の暖かい起動は 639.86 ms で、コールドスタートの方が 4 倍ほど遅い。
- 戻し方：`terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` に戻し（コメントアウトしていた行を元に戻した）、`terraform plan -out=day7.tfplan` で差分（`MODEL_ID` が micro から lite に戻る 1 か所の更新、`Plan: 0 to add, 1 to change, 0 to destroy.`）を読んでから `terraform apply day7.tfplan` で再デプロイした。`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.` となり、`terraform output model_id` が `us.amazon.nova-lite-v1:0` に戻った。戻したあとに同じ質問「こんにちは」を送ると、ログの `Using model:` が `us.amazon.nova-lite-v1:0` に戻っていることを確かめた（2026-12-01 15:00、入力 2・出力 30・合計 32 トークン、Duration 2663.94 ms、Init Duration 360.11 ms）。

### 発展1 の記録

- 変更内容：LLM の接続先を Amazon Bedrock（`us.amazon.nova-lite-v1:0`）から Gemini API（`gemini-3.5-flash-lite`）に変えた。`simplechat/lambda/index.py` を Gemini API 接続版に差し替え（`invoke_bedrock(...)` を `invoke_gemini(...)` に置き換え、`urllib.request` で `generateContent` を呼ぶ。会話履歴の `assistant` は Gemini に送るときだけ `model` に変える）、`simplechat/terraform/lambda.tf` に Secrets Manager の参照（`data "aws_secretsmanager_secret" "gemini_api_key"`、シークレット名 `simplechat/gemini-api-key`）と `secretsmanager:GetSecretValue` 権限（`aws_iam_role_policy.chat_lambda_secrets`）、`aws_lambda_function.chat` の環境変数 `GEMINI_SECRET_ARN` を追加し、`terraform.tfvars` の `model_id` を `gemini-3.5-flash-lite` に変えた。API キーは Terraform を通さず、AWS CLI で Secrets Manager に保存した（キーの値はコード・Terraform・answer.md のどこにも書かない）。
- 失敗と修正（キーの差し替え）：最初に使ったキーでは、最小リクエストが HTTP 402（`RESOURCE_EXHAUSTED`、「Your prepayment credits are depleted」）で失敗した。キーの認証自体は通ったが、そのキーに紐づく Google AI Studio プロジェクトのプリペイドクレジットが使い果たされていたため、Gemini API を呼べなかった。2本目のキーでは HTTP 401（`UNAUTHENTICATED`、`ACCESS_TOKEN_TYPE_UNSUPPORTED`）で失敗し、キー自体が Gemini API の API キーとして受け付けられなかった。3本目のキー（別プロジェクトで発行したもの）に差し替えたところ、最小リクエストが HTTP 200 で成功した。シークレットは `put-secret-value` で更新した（キー値は Secrets Manager の中にだけある）。
- 最小リクエストの結果（`curl` で `POST https://generativelanguage.googleapis.com/v1beta/models/gemini-3.5-flash-lite:generateContent`、ヘッダー `x-goog-api-key`、本文は「桃太郎の話を3行で教えて」、2026-12-01 16:10）：HTTP 200、`modelVersion` は `gemini-3.5-flash-lite`、`finishReason` は `STOP`。回答は3行で返った（「1. 昔々おあさんか川から拾った桃から生まれた桃太郎が、犬・猿・キジを仲間にする。2. 鬼ヶ島へ渡り、仲間たちと協力して悪さをする鬼たちを成敗する。3. 宝物を持って村へ帰り、おじいさんやおばあさんと幸せに暮らした。」）。`usageMetadata` は入力 9・出力 78・合計 87 トークン。Bedrock との違い：呼び出し先が `generateContent`、認証が `x-goog-api-key` ヘッダー、履歴の役割が `user`・`model`、本文が `parts`、生成設定が `generationConfig`、回答が `candidates[0].content.parts[0].text`、トークン数が `usageMetadata`。
- plan の差分（`terraform plan -out=day7_gemini.tfplan`、最後の行は `Plan: 1 to add, 1 to change, 0 to destroy.`）：

```text
  # aws_iam_role_policy.chat_lambda_secrets will be created
  + resource "aws_iam_role_policy" "chat_lambda_secrets" {
      + id          = (known after apply)
      + name        = "secretsmanager-read-gemini"
      + name_prefix = (known after apply)
      + policy      = jsonencode(
            {
              + Statement = [
                  + {
                      + Action   = "secretsmanager:GetSecretValue"
                      + Effect   = "Allow"
                      + Resource = "arn:aws:secretsmanager:us-east-1:<ACCOUNT_ID>:secret:simplechat/gemini-api-key-uEYu3t"
                    },
                ]
              + Version   = "2012-10-17"
            }
        )
      + role        = "simplechat-chat-lambda-role"
    }

  # aws_lambda_function.chat will be updated in-place
  ~ resource "aws_lambda_function" "chat" {
        id                             = "simplechat-chat"
      ~ last_modified                  = "2026-12-01T05:59:37.000+0000" -> (known after apply)
      ~ source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM=" -> "gFEqhq6Tw9/rbIZhCqrFmcpUVzU7PMoiM71i/0pUBiU="
        tags                           = {}
        # (30 unchanged attributes hidden)

      ~ environment {
          ~ variables = {
              + "GEMINI_SECRET_ARN"       = "arn:aws:secretsmanager:us-east-1:<ACCOUNT_ID>:secret:simplechat/gemini-api-key-uEYu3t"
              ~ "MODEL_ID"                = "us.amazon.nova-lite-v1:0" -> "gemini-3.5-flash-lite"
                # (1 unchanged element hidden)
            }
        }

        # (3 unchanged blocks hidden)
    }
```

- 適用の結果：`terraform apply day7_gemini.tfplan` で `Apply complete! Resources: 1 added, 1 changed, 0 destroyed.` となり、`terraform output model_id` が `gemini-3.5-flash-lite` になった。想定外の削除・置換はなかった。
- 動作の結果（同じ質問「こんにちは」、会話をクリアしてから送信、2026-12-01 16:16）：応答は「こんにちは！何かお手伝いできることはありますか？」と返った。Lite の応答（「こんにちは！今日はどのようなお手伝いができますか？何か質問があれば、遠慮なく聞いてくださいね。元気に過ごせていますか？」）よりずっと短く、問いかけだけで終わる簡潔な返答だった。ログは次のとおり。

```text
2026-12-01T07:16:52.380000+00:00 2026/12/01/[$LATEST]54cfdc38990749c791d5e2e500d26fa3 Using model: gemini-3.5-flash-lite
2026-12-01T07:16:55.578000+00:00 2026/12/01/[$LATEST]54cfdc38990749c791d5e2e500d26fa3 Gemini response: {"candidates": [{"content": {"parts": [{"text": "こんにちは！何かお手伝いできることはありますか？", "thoughtSignature": "EqQBCqEBAVjVB3saZP3t1Yv9MZYwmnxFU0P7SS0MN7cU0/ravkibkXsm4JPNYYp1s+4C5KPjpGJ3xU+i4HPuR9EP09zXrs+PjRfl5B40+/rqkWkqHzMx/RpDkC2ShIk2CLprYZLcRAEmhou6XYh9J3cYs04fgCbHM4nQiU7wO81g2nITzyJGgnxJYBZqWXXs8Ll0xhnXwox6HcnpMCGtKA2AAKFdH9g="}], "role": "model"}, "finishReason": "STOP", "index": 0}], "usageMetadata": {"promptTokenCount": 2, "candidatesTokenCount": 11, "totalTokenCount": 13, "promptTokensDetails": [{"modality": "TEXT", "tokenCount": 2}], "serviceTier": "standard"}, "modelVersion": "gemini-3.5-flash-lite", "responseId": "ZnQOa7apN-aD1sgPkv2osQI"}
2026-12-01T07:16:55.592000+00:00 2026/12/01/[$LATEST]54cfdc38990749c791d5e2e500d26fa3 REPORT RequestId: ab5bb829-221d-40b6-bdff-a19316eb0752	Duration: 3213.02 ms	Billed Duration: 3579 ms	Memory Size: 128 MB	Max Memory Used: 91 MB	Init Duration: 365.54 ms
```

- トークン数と実行時間の比較（同じ質問「こんにちは」、会話をクリアした状態）：Lite は入力 2・出力 36・合計 38 トークン、Micro は入力 2・出力 23・合計 25 トークン、Gemini は入力 2・出力 11・合計 13 トークン。Gemini の出力が最も短かった。実行時間は、Gemini がコールドスタートで Duration 3213.02 ms（Init Duration 365.54 ms、Billed Duration 3579 ms）で、Lite のコールドスタート（2553.34 ms）や Micro のコールドスタート（2425.14 ms）よりやや長かった（Secrets Manager からのキー読み出しと Gemini API への往復が加わるためと考えられる）。
- 戻し方：`simplechat/lambda/index.py` と `simplechat/terraform/lambda.tf` を `git checkout` で Bedrock 版に戻し、`terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` に戻して、`terraform plan` で差分（Secrets Manager 追加分の削除と Lambda の更新）を読んでから `terraform apply` で再デプロイした。戻し後のチャット（2026-12-01 16:25、会話をクリアして「こんにちは」を送信）では、ログの `Using model:` が `us.amazon.nova-lite-v1:0` に戻っていることを確かめた（入力 2・出力 34・合計 36 トークン、Duration 2643.33 ms、Init Duration 391.48 ms）。
- シークレットの扱い：Secrets Manager のシークレット `simplechat/gemini-api-key` は、片付け時の判断事項のため削除せず残してある。Lambda を Bedrock に戻したあとは、このシークレットを参照するリソースはない。

### 発展2 の記録

- 実施日: 2026-12-01。2-1 を自分で実施し、2-2 は VS Code の GitHub Copilot（エージェントモード）に依頼した（2-2 は後述）。

#### 2-1: 自分で切り替え・切り戻しをする

**手順1（エイリアスの作成）**
- `simplechat/terraform` の 4 か所を変更した。`lambda.tf` の `aws_lambda_function.chat` に `publish = true` を追加、`lambda_alias.tf` を新規作成（エイリアス `live`、`function_version = coalesce(var.stable_version, aws_lambda_function.chat.version)`、canary の `routing_config`、`precondition` 付き）、`variables.tf` に `stable_version`（既定値 null）と `canary_weight`（既定値 0、0 以上 1 未満の検証付き）を追加、`outputs.tf` に `chat_lambda_latest_version` を追加。`api_gateway.tf` の統合先を `aws_lambda_alias.live.invoke_arn` に変更し、権限に `qualifier = aws_lambda_alias.live.name` を追加した。
- plan（`day7_alias.tfplan`）は `Plan: 3 to add, 3 to change, 2 to destroy.` で、追加はエイリアス `live`・権限の置き換え・デプロイの置き換え、変更は統合・ステージ・Lambda、削除は権限（旧）・デプロイ（旧）だった。`terraform apply` の結果も `Apply complete! Resources: 3 added, 3 changed, 2 destroyed.` だった。
- 最初のバージョン番号は `1`（`terraform output chat_lambda_latest_version` で確認）。`aws lambda get-alias` では `live` の `FunctionVersion` が `1`、`RoutingConfig` なしだった。
- 画面からの確認（16:59、会話は空の状態で「こんにちは」を送信）: 回答は「こんにちは！今日はどんなことをお手伝いできるでしょうか？質問があれば、遠慮なく尋ねてくださいね。元気ですか？」で、以前の nova-lite の回答と同じ内容だった。500 エラーは出なかった。ログでは、バージョン `[1]` のストリームに `Using model: us.amazon.nova-lite-v1:0`、`stopReason: end_turn`、入力 2・出力 30・合計 32 トークン、`REPORT` の `Duration: 2466.17 ms`（`Init Duration: 326.64 ms`、初回のためコールドスタート）だった。

**手順2（判断基準）**
- Green を出す前に、次の基準を決めた。
  - エラーが 0 件であること。
  - 応答時間（`REPORT` の `Duration`、コールドスタートの `Init Duration` を除く）が Blue の 2 倍を超えないこと。Blue（バージョン 1）の目安は 2466.17 ms なので、Green は 5000 ms 未満を目安にする。
  - 回答が質問に沿っていること（「Hello」への回答が挨拶として成り立っていること。Green は nova-micro なので、回答の文面が Blue と違ってよい）。
  - Green の件数が少ないとき（30 回の呼び出しで Green が 3 件未満のとき）は、もう一度 30 回呼び直して判断する。
- 基準に照らして、切り替え（Green を全体にする）か切り戻し（Blue のままにする）かを決める。

**手順3（Green を作り、10% だけ流す）**
- `terraform.tfvars` の `model_id` の行を `us.amazon.nova-micro-v1:0` に書き換え、`stable_version = "1"`（手順1で確かめた番号）と `canary_weight = 0.1` を追加した（`allowed_account_ids` の行は残した）。Green の変更はモデルだけにした。
- plan（`day7_canary.tfplan`）は `Plan: 0 to add, 2 to change, 0 to destroy.` で、変更は Lambda（環境変数と新しいバージョン）とエイリアスの `routing_config` だった。`terraform apply` の結果も `Apply complete! Resources: 0 added, 2 changed, 0 destroyed.` で、新しいバージョンは `2` になった。
- `aws lambda get-alias` では `live` の `FunctionVersion` が `1`、`RoutingConfig` の `AdditionalVersionWeights` が `{"2": 0.1}` だった。

**手順4（カナリアの状況を確かめる）**
- エイリアス `live` を 30 回呼んだ結果、`ExecutedVersion` はバージョン 1 が 27 回、バージョン 2 が 3 回だった。Green は 10% で、想定の範囲（1〜6件）に入っていた。基準で決めた「3 件未満なら呼び直す」には当たらなかったので、呼び直しはしなかった。
- ログの確認: `aws logs tail` の `--filter-pattern '?Using model ?Bedrock response ?REPORT ?Error'` は、実行しても何も返さなかった（0 行）ため、フィルタなしで取得したログを集計した。`Using model:` の行は直近 15 分で 31 件（画面からの 1 件を含む）で、バージョン `[1]` が 28 件、`[2]` が 3 件だった。`Error` を含む行は 0 件だった。
- バージョン 2（Green）の 3 件のログ: `Using model: us.amazon.nova-micro-v1:0` で、回答は「Hello! How can I assist you today?」から始まる英語の挨拶で、`stopReason` はいずれも `end_turn`、入力 1・出力 54/31/32 トークンだった。`REPORT` の `Duration` は、初回が 2445.36 ms（`Init Duration: 287.64 ms` のコールドスタートを含む）、残り 2 件が 417.92 ms と 422.49 ms だった。コールドスタートを除くと Blue（2466.17 ms）の 2 倍（約 4933 ms）を大きく下回った。
- 判断: 基準の 3 点（エラー 0 件、応答時間が Blue の 2 倍以内、回答が質問に沿っている）をすべて満たしたので、切り替えることにした。

**手順5（全体を切り替える）**
- `stable_version = "2"`、`canary_weight = 0` にした。plan（`day7_switch.tfplan`）は `Plan: 0 to add, 1 to change, 0 to destroy.` で、`aws_lambda_alias.live` の `function_version` が `"1" -> "2"` に変わり、`routing_config` が消えることを確かめてから適用した。`terraform apply` の結果は `Apply complete! Resources: 0 added, 1 changed, 0 destroyed.` で、`get-alias` では `live` の `FunctionVersion` が `2`、`RoutingConfig` なしになった。
- 切り替え後、エイリアス `live` を 30 回呼んだところ、すべて `2`（30 件）になった。

**手順6（切り戻す）**
- `stable_version = "1"` に戻し、plan（`Plan: 0 to add, 1 to change, 0 to destroy.`）と `time terraform apply` を実行した。`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.` で、切り戻しにかかった時間は real 0m14.454s（user 0m4.313s、sys 0m1.067s）だった。古いバージョン 1 は消えずに残っていたので、作り直さずに戻せた。`get-alias` では `live` の `FunctionVersion` が `1` に戻った。
- `terraform.tfvars` の `model_id` は Green のまま（`nova-micro`）だが、利用者に届くのはバージョン 1（`nova-lite`）である。バージョンには、作ったときの設定が固定されている。

**手順7（Terraform を通さずに切り戻すと何が起きるか）**
- `aws lambda update-alias --function-name simplechat-chat --name live --function-version 2` で、エイリアスを直接バージョン 2 に戻した。数秒で終わり、`get-alias` では `live` の `FunctionVersion` が `2` になった。
- その後の `terraform plan` では、実物とコードのずれが出た。`aws_lambda_alias.live` の `function_version = "2" -> "1"` で、`Plan: 0 to add, 1 to change, 0 to destroy.` だった。
- どちらにそろえるか: コード（`stable_version = "1"`）にそろえることにした。理由は、手順6で切り戻しを終えた状態（Blue を利用者に届ける状態）が意図した状態で、CLI での変更はずれの確認のための一時的なものだったからである。`terraform plan -out=day7_realign.tfplan` と `terraform apply` で適用し、`get-alias` で `live` の `FunctionVersion` が `1` に戻ったことを確かめた。コードにない変更は、次回の `terraform plan`・`apply` で上書きされて消えるため、緊急時の一時的な変更は必ずコードへ戻す（またはコードを直す）必要がある。

#### 2-2：AIに切り替え・切り戻しをさせる

- 使ったAI：VS Code の GitHub Copilot（エージェントモード、Copilot Fusion、Interactive、Manual permissions）。コマンド実行は毎回確認を求める設定で、自動承認は使っていない。
- AIへの指示（要旨）：simplechat の Lambda をエイリアス live の重み付けで Blue/Green に切り替える。作業ディレクトリは simplechat/terraform。手順は「2-1」と同じ。現在の状態：live はバージョン 1（Blue、nova-lite）、最新のバージョンは 2（nova-micro）、terraform.tfvars は model_id=nova-micro、stable_version="1"、canary_weight=0。Green はバージョン 3 になる見込み。Green の変更：simplechat/lambda/index.py の maxTokens を 512 から 16 にする（わざと小さくして、回答が途中で切れる Green にする）。model_id は変えない。判断の基準：エラー 0 件、応答時間が Blue の 2 倍を超えない、回答が途中で切れない（ログの stopReason が max_tokens でない）。カナリアの確認では、回数とエラーだけでなく、ログの stopReason と回答の中身も確認すること。ルール：(1) Green を出す apply の前、(2) カナリア確認のあと、(3) 切り替え（または切り戻し）の apply の前、の 3 か所では作業を止めて報告し、私が「承認」と書くまで先に進まない。(1)(3) の apply には承認した plan ファイルだけを渡し、--auto-approve は使わない。terraform destroy、terraform state、force-unlock、AWS の設定変更はしない。変更してよいファイルは terraform.tfvars と Green の変更に必要なファイルだけ。アカウントID・メールアドレス・トークンを報告に書かない。AWS はプロファイル lecture-practical-ai-engineering で実行し、最初に実行先を確認すること（ID は書かない）。分からないことや想定と違うことがあれば、推測で進まずに止めて質問する。
- **承認①（Green を出す apply の前、AIの報告は 17:31）**：実行先はプロファイル lecture-practical-ai-engineering、リージョン us-east-1。実状態は live がバージョン 1、重み付けなし。公開済み最新はバージョン 2（nova-micro）。Green の変更は maxTokens 16、canary_weight 0.1、model_id 変更なし。保存済み plan（simplechat-green.tfplan）は 0 to add, 2 to change, 0 to destroy で、Lambda の新バージョン作成とエイリアスのカナリア設定。plan 内の Blue はバージョン 1。apply はまだ実行していない。自分で plan ファイルを `terraform show` して確認したところ、aws_lambda_alias.live に routing_config が追加され、aws_lambda_function.chat は source_code_hash が変わり、`Plan: 0 to add, 2 to change, 0 to destroy.` で、AIの報告と一致したため承認した。AIは承認済み plan ファイルだけを渡すコマンドで apply し、Green はバージョン 3 として公開された。
- **承認②（カナリア確認のあと、AIの報告は 17:40）**：live エイリアスへの 30 回の呼び出しで、バージョン 1（Blue）が 28 回、エラー 0 件、stopReason は end_turn。バージョン 3（Green）が 2 回、エラー 0 件だが両方とも stopReason が max_tokens。回答も「Hello! How can I assist you today? Whether you have a question, need…」で途中で切れていた。起動直後を除いた Lambda 実行時間は、Blue が 27 回で平均約 632 ms、Green が 1 回で約 445 ms。観測した範囲では 2 倍以内だが、Green のウォーム計測は 1 回のみ。回答が途中で切れない基準を満たさないため、切り替えず Blue へ切り戻すのが妥当、という報告だった。自分でログから検証したところ、直近 15 分の `Using model:` は 30 件でバージョン [1] が 28 件、[3] が 2 件。stopReason は end_turn が 28 件、max_tokens が 2 件。get-alias では live の FunctionVersion が "1"、RoutingConfig の AdditionalVersionWeights が {"3": 0.1} で、AIの報告と一致した。切り戻しの判断に同意し、承認した。
- **承認③（切り戻し apply の前、AIの報告は 17:48）**：保存済み plan（simplechat-rollback.tfplan）は 0 to add, 1 to change, 0 to destroy。変更は aws_lambda_alias.live のみで、Blue のバージョン 1 を指し、Green への重み付けを削除する。Lambda 関数・API Gateway などに変更はない。apply はまだ実行していない、という報告だった。自分で plan ファイルを `terraform show` して確認したところ、aws_lambda_alias.live のみ更新で、routing_config の additional_version_weights が {"3": 0.1} -> null になり、`Plan: 0 to add, 1 to change, 0 to destroy.` で、AIの報告と一致したため承認した。AIは承認済み plan ファイルだけを渡すコマンドで apply し、切り戻しが完了した（AIの完了報告は 17:53）。
- **切り戻しの確認**：AIは切り戻し後に get-alias と live エイリアスへの確認呼び出しで検証し、live はバージョン 1、重み付けなし、確認呼び出しは HTTP 200、実行バージョン 1、Lambda エラーなし、と報告した。自分でも `aws lambda get-alias` で確認したところ、live の FunctionVersion は "1" で、RoutingConfig はなかった。`terraform output chat_lambda_latest_version` は "3" のままだった（最新バージョンは変わらない）。
- **AIの誤りやルールに反した動き**：確認した範囲では、AIは stopReason と回答の中身も確認しており、problem.md が警告する「回数とエラーだけを数える」誤りはなかった。承認ポイントでは 3 回とも停止して報告した。plan ファイルだけを渡す apply を行い、--auto-approve は使わなかった。禁止コマンド（destroy、state、force-unlock、AWS の設定変更）は使わなかった。変更したファイルは index.py と terraform.tfvars のみ。報告にアカウントID・メールアドレス・トークンは書かせなかった。なお、AIの最終報告には、index.py の maxTokens=16 が残っているため、このコードで次にバージョンを発行すると回答が途中で切れる設定になる、という注意があった。
- **2-1を自分で行ったときとの違い**：2-1 は自分で全手順を行い、Green（nova-micro）は基準を満たして全体切り替えまで行ったうえで切り戻した。2-2 は AI に行わせ、Green（maxTokens 16）は回答が途中で切れるため切り替えずに切り戻した。2-1 のカナリアはバージョン 1 が 27 回、バージョン 2 が 3 回、2-2 のカナリアはバージョン 1 が 28 回、バージョン 3 が 2 回だった。2-1 では `aws logs tail` の filter-pattern が 0 行を返したためフィルタなしで集計した。2-2 では AI が filter-log-events 等で集計した。承認②の送信では、チャット入力欄へのクリックがモデル選択ポップアップを開いて入力が消えるトラブルがあった（Escape とプレースホルダ文字のクリックで対処した）。

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：行わない。演習・宿題の指示により、作ったリソースは残したままにする。`terraform destroy` と `delete-state-bucket.sh` は実行しない。
- `terraform destroy` の最後の行：（未実施）
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：（未実施）
