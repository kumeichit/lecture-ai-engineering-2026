# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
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

- STEP 4 の apply の最後の行：
website_bucket_name = "simplechat-web-31189ee848b9e5a3a6245a1b80"

- STEP 4 の `cloudfront_distribution_id`：
 "E2NCORZMHPDNIU"

- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
"message":"Unauthorized"}(aie2026-exercises)


- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
b1ce51 Bedrock response: {"output": {"message": {"content": [{"text": "日本の四国地方で一番高い山は石鎚山（いしづちさん）です。\n\n石鎚山は愛媛県と高知県の境に位置し、標高は1,982メートルです。石鎚山は日本百名山の一つに数えられ、多くの登山愛好家に親しまれています。また、石鎚山神社が山頂にあり、多くの参拝者も訪れています。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 12, "outputTokens": 103, "totalTokens": 115, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-13T05:23:50.952000+00:00 2026/12/13/[$LATEST]9237dd6e2c9941569c66f33ad3b1ce51 REPORT RequestId: 77156b4b-083a-4159-a5ec-c8055263ef65   Duration: 3139.55 ms   Billed Duration: 3478 ms        Memory Size: 128 MB     Max Memory Used: 90 MB Init Duration: 338.05 ms

```

- 気づき・疑問：
「日本の四国地方で一番高い山を教えてください。」という質問はAI各社のLLMでも高速モデルでは誤回答が多く、指標にしていますがきちんと答えられていました。推論サーバのデプロイは非常に難しく手順が込み入っている印象がありましたが、これほど高速かつ簡易的にできたのは驚きでした。




## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装 / 発展1 / 発展2
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
□動作
使用モデル：Amazon Nova Lite（us.amazon.nova-lite-v1:0）
入力トークン数：12
出力トークン数：103
合計トークン数：115
Lambda実行時間：3,139.55ミリ秒（約3.14秒）
課金対象実行時間：3,478ミリ秒

□公開範囲
Web画面	URLを知っていれば誰でもアクセス可能
チャット機能	Cognitoで認証されたユーザーのみ利用可能
API	インターネットからアクセス可能だが、認証なしのPOSTは拒否
サインアップ	管理者が許可したメールアドレスのみ
ログイン	登録済みユーザーのみ

□構成
演習アプリでの役割	AWSリソース	Terraform上の代表的なリソース
Web画面の保存	Amazon S3	aws_s3_bucket.website
Web画面の配信	Amazon CloudFront	aws_cloudfront_distribution.website
ユーザー認証	Amazon Cognito	aws_cognito_user_pool.chatbot
APIの公開	Amazon API Gateway	aws_api_gateway_rest_api.chatbot
チャット処理	AWS Lambda	aws_lambda_function.chat
AI推論	Amazon Bedrock	Lambdaからモデルを呼び出す
実行ログ	Amazon CloudWatch Logs	aws_cloudwatch_log_group.chat_lambda
アクセス権限	AWS IAM	aws_iam_role.chat_lambda

□月額試算
計算の基礎ならびに根拠となる数字
利用者数	100人
1人あたりの質問数	10回/日
利用日数	20日/月
月間質問数	20,000回
1回の入力トークン数	12
1回の出力トークン数	103
使用モデル	Amazon Nova Liteの場合

区分	100万トークンあたり
入力	$0.06
出力	$0.24
リージョン　米国東部リージョン

入力料金
20,000回 × 12トークン × $0.06 ÷ 1,000,000= $0.0144
出力料金
20,000回 × 103トークン × $0.24 ÷ 1,000,000= $0.4944
推論料金合計
$0.0144 ＋ $0.4944= 月額 $0.5088（約0.51ドル）

- AI ツールを使った箇所と、自分で確かめた範囲：
- 気づき・疑問：
　今回全体のデプロイでも90から150円なので、かなり低額という認識です。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
モデルをAmazon Nova Microに変更した。
理由はさらに小さなモデルでどのようになるか観察した。

- plan の差分（最後の行と、変わるリソース）：
      ~ environment {
          ~ variables = {
              ~ "MODEL_ID"                = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"
                # (1 unchanged element hidden)
            }
        }

- 変更の前後の結果（同じ質問での違い）：
モデルを変更したところ、不正解になった。

"日本の四国地方で一番高い山は「飯豊山（いいとよさん）」です。飯豊山は四国山地の中心部に位置し、標高は1,948メートルです。四国八十八箇所巡礼の第75番札所でもあることで知られています。四国地方の他の山と比べても、飯豊山は最も高い峰として知られています。"

飯豊山は東北地方なので明らかに誤りである。

詳細は以下の通り。

Nova LiteとNova Microの比較
比較項目	Nova Lite	Nova Micro	差
入力トークン	12	12	0
出力トークン	103	93	-10
合計トークン	115	105	-10
実行時間	3.140秒	2.772秒	約11.7%短縮
推論月額	$0.5088	$0.2688	約47.2%削減
AWS全体月額（概算）	$0.60～1.00	$0.35～0.75	約$0.25削減
回答	正解	不正解	品質低下

- 戻し方と、戻した結果：
手入力での修正

で一番高い山は、**石鎚山（いしづちさん）**です。\n\n石鎚山は、愛媛県と高知県の境に位置し、標高は1,982メートルです。石鎚山は、日本百名山の一つにも選ばれており、登山愛好家の方々に人気の山です。また、石鎚山は、四国八十八ヶ所霊場の一つである石鎚寺の近くにあり、修験道の霊場としても知られています。\n\n石鎚山の登山道は、いくつかのコースがありますが、最も一般的なのは、愛媛県の川上村にある登山口から石鎚寺までを結ぶ約1,000メートルの登山道です。このコースは、比較的登りやすく、初心者にもおすすめです。\n\n石鎚山の山頂からは、四国の南海上や、対岸の九州の山々までを一望することができる眺望が楽しめます。また、山頂には石鎚神社の奥宮があり、多くの登山者が参拝しています。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 12, "outputTokens": 264, "totalTokens": 276, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-13T06:24:41.322000+00:00 2026/12/13/[$LATEST]38deb86731ed44d48322d83be2a0e35a REPORT RequestId: 67660319-62f1-4133-8939-0f1411a5aec2   Duration: 4144.44 ms   Billed Duration: 4491 ms        Memory Size: 128 MB     Max Memory Used: 90 MB Init Duration: 346.35 ms

正解に戻りました。


提出はいったんここまで、ただし12/25まで継続を試みもし難しいようであれば片づけを行います。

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

- 片付けの状況：後で行う（予定の時期：12/25までに実施予定　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
