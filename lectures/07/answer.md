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

- どこまで進んだか：基礎・実装まで完了。発展1・発展2 は未実施（実装の記録を終えた段階）。
- やったこと：
  - 公式の problem.md（lectures/07）を読み、演習の STEP 1〜6 と宿題 4 レベルの手順・記録項目を確認した
  - 発展1 の手順 1（最小の 1 リクエスト）を、手元の環境から Gemini API に対して実施し、応答の形を確認した（詳細は発展1 の記録）
  - 発展1 の Lambda コード（`index.py` の Gemini 接続版）と `lambda.tf` への追加分、発展2 の `lambda_alias.tf` と変数・出力の追加分、`terraform.tfvars` の記入テンプレートを、`problem.md` の手順どおりに準備した（`reference/` に保存。AWS への適用はしていない）。Gemini 接続版のコードは、ローカルのスタンプを使って動作確認（会話履歴の役割変換・入力チェック）まで済ませた
  - 基礎の月額試算を、STEP 5 のログの実トークン数と Amazon Bedrock の料金ページ（2026-12-01 確認）で計算した（下の基礎の記録）
  - 実装として、`terraform.tfvars` の `model_id` を `us.amazon.nova-micro-v1:0` に変え、plan の差分を読んで再デプロイし、同じ質問で動作を確かめたうえで、元に戻して再デプロイした（下の実装の記録）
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

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：Gemini API / gemini-3.5-flash-lite（最小リクエストの事前確認のみ。Lambda への組み込みと再デプロイは未実施）
- API の仕様（認証・リクエストとレスポンスの形）：`POST https://generativelanguage.googleapis.com/v1beta/models/gemini-3.5-flash-lite:generateContent`、認証はヘッダー `x-goog-api-key`。リクエストは `{"contents":[{"role":"user","parts":[{"text":"..."}]}]}` で、会話履歴の `assistant` は送るときだけ `model` に読み替える。生成の設定は `generationConfig`（`maxOutputTokens`・`temperature` など）。レスポンスの本文は `candidates[0].content.parts[0].text`、トークン数は `usageMetadata`（`promptTokenCount` / `candidatesTokenCount` / `totalTokenCount`）
- API キーの渡し方：problem.md の手順どおり、AWS CLI で Secrets Manager（`simplechat/gemini-api-key`）に保存し、Lambda にはシークレットの ARN だけを環境変数で渡して、実行時に `GetSecretValue` で読む予定（Terraform の変数や state には残さない）。シークレットの作成はデプロイ時に行う
- 観測した失敗と、その原因・修正の根拠：最小リクエストでは失敗なし（HTTP 200）。「桃太郎の話を3行で教えて」に対し、回答は 1 行で返った（行数の指示は厳密には守られなかった）
- 動作の結果（Lambda のログなど）：手元からの最小リクエストで、入力 9 トークン・出力 37 トークン、`finishReason` は `STOP`。Lambda のログは未実施
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：未実施

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 未実施（`lambda_alias.tf` と変数・出力の追加は、problem.md の掲載コードどおりに `reference/` へ準備済み。カナリア判断基準は、デプロイ時に Green を出す前に決める）

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：行わない。演習・宿題の指示により、作ったリソースは残したままにする。`terraform destroy` と `delete-state-bucket.sh` は実行しない。
- `terraform destroy` の最後の行：（未実施）
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：（未実施）
