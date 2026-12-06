# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```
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

```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`："ERIJ6UYKC054X"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：content-type: application/json
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```
2026-12-06T04:32:01.177000+00:00 2026/12/06/[$LATEST]cceccde417634cb6b76fa85e024297ef Using model: us.amazon.nova-lite-v1:0
2026-12-06T04:32:03.595000+00:00 2026/12/06/[$LATEST]cceccde417634cb6b76fa85e024297ef Bedrock response: {"output": {"message": {"content": [{"text": "今年の冬の関西圏内のスキー状況は、いくつかの要因によって左右されます。\n\n1. **天候状況**: 関西圏内のスキー場は基本的に標高が高い場所にあり、天候に大きく影響されます。雪の量や気温はスキー場の運営に直接影響を与えます。\n\n2. **気象予報**: 最新の気象予報をチェックすることをおすすめします。気象庁や各スキー場の公式ウェブサイトでは、定期的に雪の状態や天候予報を更新しています。\n\n3. **スキー場のオープン状況**: 多くのスキー場は12月上旬からオープンし始めます。各スキー場の公式ウェブサイトやSNSでオープン状況や雪況を確認できます。\n\n4. **コロナ対策**: コロナウイルス感染症対策がまだ続いているので、各スキー場の感染症対策や営業時間、入場制限などの情報を事前に確認しておくことも大切です。\n\n例えば、有名なスキー場としては、兵庫県の六甲山スキー場や和歌山県のくろしおスノーリゾートなどがあります。これらのスキー場では、早めに雪の状態やオープン時期を発表していることが多いです。\n\n具体的な情報は、関西圏内のスキー場の公式ウェブサイトや旅行サイトで最新の情報をチェックすることをお勧めします。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 12, "outputTokens": 294, "totalTokens": 306, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T04:32:03.598000+00:00 2026/12/06/[$LATEST]cceccde417634cb6b76fa85e024297ef REPORT RequestId: 7a9aec0f-e902-454e-90fb-854240f10e85  Duration: 4147.37 ms    Billed Duration: 4487 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 339.22 ms

```

- 気づき・疑問：AWSを利用して、AIチャットボットを構築することができた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 
- 基礎の記録（動作・公開範囲・構成・月額試算。）：
・動作
時刻：2026-12-06T04:32:01.177000+00:00
使ったモデル：us.amazon.nova-lite-v1:0
トークン数："inputTokens": 12, "outputTokens": 294, "totalTokens": 306, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0
実行時間：Duration: 4147.37 ms    Billed Duration: 4487 ms
・公開範囲：指定されたメールアドレスを持つもののみ。ログインしないとチャットが使えない。
構成：CloudFront→Amazon Cognitoでユーザー認証→API Gateway→AWS Lambda→Amazon Bedrock AIモデル→Amazon CloudWatch Logsに保存
月額試算：利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回
1000000トークンで入力は$0.06、出力は$0.24
"inputTokens": 12, "outputTokens": 294
20000*(0.06/1000000*12+0.24/1000000*294)=$1.425

- AI ツールを使った箇所と、自分で確かめた範囲：
allowed_emails のメールアドレスにAWSからメールが届かなくて、AIを使った。
- 気づき・疑問：手軽にチャットボットを公開できるが、使用人数や使用回数が増えると料金が気になるところ。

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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-... を削除しました。
