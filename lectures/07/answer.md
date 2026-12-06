# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：  + website_bucket_name        = (known after apply)
- STEP 3 の plan のうち、`aws_da_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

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
- STEP 4 の `cloudfront_distribution_id`：E3A3IVSX3YM2U9
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T01:45:30.500000+00:00 2026/12/06/[$LATEST]50b3f6f0ab9840ee809f729abbd1da36 Using model: us.amazon.nova-lite-v1:0
2026-12-06T01:45:32.493000+00:00 2026/12/06/[$LATEST]50b3f6f0ab9840ee809f729abbd1da36 Bedrock response: {"output": {"message": {"content": [{"text": "申し訳ありませんが、リアルタイムの天気情報は提供できません。最新の東京の天気予報は、天気予報ウェブサイトやアプリ、例えばウェザーニュース、ヤフー天気、Google 天気などを利用すると最新の情報を得ることができます。\n\n天気予報を確認する簡単な方法は以下です：\n1. ウェブブラウザを開く\n2. ウェザーニュース（weathernews.jp）、ヤフー天気（weather.yahoo.co.jp）、またはGoogle 天気（google.com/weather）などのウェブサイトにアクセスする\n3. 検索バーに「東京」と入力する\n4. 最新の天気予報を確認する\n\nこれらのサイトは定期的に更新され、詳細な天気情報を提供しています。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 12, "outputTokens": 171, "totalTokens": 183, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T01:45:32.496000+00:00 2026/12/06/[$LATEST]50b3f6f0ab9840ee809f729abbd1da36 REPORT RequestId: c0869aff-e0eb-451f-b669-993093dff9d8        Duration: 3792.32 ms    Billed Duration: 4156 ms    Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 362.86 ms
2026-12-06T01:45:46.503000+00:00 2026/12/06/[$LATEST]50b3f6f0ab9840ee809f729abbd1da36 Using model: us.amazon.nova-lite-v1:0
2026-12-06T01:45:48.985000+00:00 2026/12/06/[$LATEST]50b3f6f0ab9840ee809f729abbd1da36 Bedrock response: {"output": {"message": {"content": [{"text": "2023年10月時点で、日本の総理大臣は岸田文雄（きしだ ふみお）です。彼は2021年10月に自由民主党総裁に選出され、同年10月4日に内閣総理大臣に就任しました。\n\n最新の情報を得るには、ニュースサイトや政府の公式ウェブサイトなどを参照することをお勧めします。日本の首相は政局の変化により交代する可能性があるため、常に最新の情報を確認することが重要です。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 198, "outputTokens": 118, "totalTokens": 316, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T01:45:49.000000+00:00 2026/12/06/[$LATEST]50b3f6f0ab9840ee809f729abbd1da36 REPORT RequestId: 19a54511-943b-4489-8b9d-24af4c928522        Duration: 2497.68 ms    Billed Duration: 2498 ms    Memory Size: 128 MB     Max Memory Used: 90 MB
2026-12-06T01:46:09.334000+00:00 2026/12/06/[$LATEST]50b3f6f0ab9840ee809f729abbd1da36 Using model: us.amazon.nova-lite-v1:0
2026-12-06T01:46:10.259000+00:00 2026/12/06/[$LATEST]50b3f6f0ab9840ee809f729abbd1da36 Bedrock response: {"output": {"message": {"content": [{"text": "2023年10月時点で、アメリカ合衆国の大統領はジョー・バイデン（Joe Biden）です。彼は2021年1月20日に第46代として就任しました。\n\n最新の情報については、信頼できるニュースサイトやアメリカ政府の公式ウェブサイトを参照することをお勧めします。大統領の任期は4年間であり、次回の大統領選挙は2024年に予定されています。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 330, "outputTokens": 98, "totalTokens": 428, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T01:46:10.281000+00:00 2026/12/06/[$LATEST]50b3f6f0ab9840ee809f729abbd1da36 REPORT RequestId: 267edbe8-a5d7-4bcc-a464-f2aa7da39255        Duration: 946.44 ms     Billed Duration: 947 ms     Memory Size: 128 MB     Max Memory Used: 90 MB
2026-12-06T01:46:29.919000+00:00 2026/12/06/[$LATEST]50b3f6f0ab9840ee809f729abbd1da36 Using model: us.amazon.nova-lite-v1:0
2026-12-06T01:46:30.910000+00:00 2026/12/06/[$LATEST]50b3f6f0ab9840ee809f729abbd1da36 Bedrock response: {"output": {"message": {"content": [{"text": "申し訳ありませんが、リアルタイムの情報を提供することはできません。この回答が作成された時点では、2023年10月であることはわかりますが、具体的な日付はわかりません。\n\n最新の日付を確認するには、お使いのデバイスのカレンダーアプリケーションやインターネットのカレンダーサイトを利用することをお勧めします。これらのツールはリアルタイムで正確な日付と時刻を提供します。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 441, "outputTokens": 92, "totalTokens": 533, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T01:46:30.912000+00:00 2026/12/06/[$LATEST]50b3f6f0ab9840ee809f729abbd1da36 REPORT RequestId: aa82aa6a-32c4-4561-ab76-fb8d7bd09e55        Duration: 998.70 ms     Billed Duration: 999 ms     Memory Size: 128 MB     Max Memory Used: 90 MB
```

- 気づき・疑問：AWSの標準的なサービスを使ったとの認識だが、直近のことだけでなく、1年以上前のこと(日本の首相やアメリカの大統領)についても正しく答えられないことが分かった。今の年月日を聞いてみると2023年10月時点のデータで学習したモデルのようでありずいぶん古い。これは課金状況やモデルの設定で変更ができるのだろうか。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：演習の手順通りにチャットボットの初回デプロイをし、動作、ログを確認した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：(動作)期待通りにチャットに応答したが、応答内容のベースとなるデータは2023年10月時点、と想定より古かった。(公開範囲)自身のアカウントでログインした場合にはチャットを利用できたが、ログインせずにcurlで使おうとすると期待通りに認証エラーとなった。(月額試算)数回、チャットのやり取りをしたくらいでは$0.00ドル未満となり認識できなかった。試しに自作の文書の要約をさせようと58kbのmdテキストをチャットに入れたところRequest failed with status code 400となった。
- AI ツールを使った箇所と、自分で確かめた範囲：チャットに使われるLLMがいつ時点のデータをもとにしているかを質問から確認した。またどのくらいのテキストを処理できるかを確認しようと58kbとやや多めのmdファイルを投入したところ400エラーとなった。
- 気づき・疑問：LLMがベースとする知識の学習時期は設定や契約で変更できるのか。また特別な処理をしないとmdファイルの各種書式は400エラーとなるのか。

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

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
