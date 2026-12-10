# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Releasing state lock. This may take a few moments...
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
      + source_code_hash               = "brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0="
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

- STEP 4 の apply の最後の行：website_bucket_name = "simplechat-web-514e78e906db1efdab6b8d7528"
- STEP 4 の `cloudfront_distribution_id`：E1GMGY55WE41P1
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-07T07:54:28.062000+00:00 2026/12/07/[$LATEST]a9c720cd7257469c8c5371e62b580b12 Using model: us.amazon.nova-lite-v1:0
2026-12-07T07:54:28.889000+00:00 2026/12/07/[$LATEST]a9c720cd7257469c8c5371e62b580b12 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできますか？何か質問があれば、いつでも聞いてくださいね。😊"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 28, "totalTokens": 30, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T07:54:28.903000+00:00 2026/12/07/[$LATEST]a9c720cd7257469c8c5371e62b580b12 REPORT RequestId: 14556f86-c0d4-44e5-9146-1b6b4eeadbce        Duration: 2609.14 ms    Billed Duration: 2954 ms    Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 344.58 ms
```

- 気づき・疑問：コマンドラインからの手続きによってwebアプリを公開できて興味深く感じた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 
- やったこと：動作・公開範囲・構成・月額試算の確認
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
   - 動作 : 026-12-07 07:54 UTCに、s.amazon.nova-lite-v1:0で回答が返った。入力は2トークン、出力は28トークン。Duration は 2609.14 ms。  
公開範囲 : URLを知っているとログイン画面にアクセスできる。allowed_emailsに登録されている者のみがサインアップでき、APIはCognitoでログインしたもののみ利用できる。  

    - 構成 : 

      | 役割 | AWS サービス |
      |---|---|
      | 画面ファイルの保存・配信 | S3・CloudFront |
      | ログイン | Cognito |
      | チャット API の入口 | API Gateway |
      | 質問を受け取ってモデルを呼ぶ処理 | Lambda |
      | 回答の生成 | Bedrock の Amazon Nova Lite |
      | 実行ログの保存 | CloudWatch Logs |
    - 月額試算 : 先程は動作確認用に挨拶だけした。そこで量子力学に関する質問を新たに行い、試算することにした。
      月間利用者100人が1日10回、月20日使うと仮定し、月20,000回の質問で試算した。テスト1回で入力30トークン、出力512トークンを観測した。`stopReason` は `max_tokens` だったため、毎回の出力が上限に達する場合として計算した。Lambda は同じテストの `Billed Duration` 3.691秒と割り当てメモリ128 MBを使った。

      | サービス | 計算の前提 | 月額（USD） |
      |---|---|---:|
      | Amazon Bedrock | Nova Lite。入力60万トークン × $0.06/100万 ＋ 出力1,024万トークン × $0.24/100万 | $2.4936 |
      | AWS Lambda | 20,000回 × 3.691秒 × 0.125 GB × $0.0000166667/GB秒 ＋ 20,000回 × $0.20/100万回 | $0.1578 |
      | Amazon API Gateway | REST APIの `POST` と `OPTIONS` を各20,000回、応答のデータ転送を0.2 GBと仮定 | $0.1580 |
      | Amazon CloudFront | 日本向けの画面配信を月2 GB、HTTPSリクエストを月6,000回と仮定 | $0.2352 |
      | Amazon S3 | 画面ファイルとTerraform stateを合計約2 MB、GETを月6,000回と仮定 | 約 $0.003 |
      | Amazon CloudWatch Logs | 1質問あたり5 KB、月0.1 GBのログ取り込みと7日間の保存を仮定 | 約 $0.051 |
      | Amazon Cognito | Essentialsの月間アクティブユーザー100人 × $0.015 | $1.5000 |
      | **合計** | **無料利用枠適用前** | **約 $4.60** |

      **無料利用枠を適用した場合**

      無料利用枠適用前の月額は約4.60米ドルと試算した。月20,000回の質問を想定した場合、Lambda（約9,228 GB秒・2万回）、CloudFront（転送2 GB・6,000回）、CloudWatch Logs（取り込み約0.1 GB）、Cognito（月間アクティブユーザー100人）は、それぞれの無料枠に空きがあれば月額0ドルになる。

      | 無料利用枠の適用条件 | 月額の試算 |
      |---|---:|
      | 上記4サービスに加え、API GatewayとS3の利用分も無料枠で全額まかなえる場合 | 約 $2.49 |
      | 上記4サービスは無料枠内で、API GatewayとS3に無料枠を適用しない場合 | 約 $2.65 |

      いずれもBedrockの推論料金約2.49ドルを含み、AWSクレジットは差し引いていない。API GatewayとS3の無料枠はアカウントの適用条件によって異なるため、講義の配布アカウントでの実際の請求額は未確認。
- AI ツールを使った箇所と、自分で確かめた範囲：動作確認。実際のログなどをたどり確認した。
- 気づき・疑問：max_tokensで止まるような高難度の質問を投げたので、流石に無料枠では収まらないのだなと感じた。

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

- 片付けの状況： 後で行う（予定の時期：12/10　　）
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-xxxxyyyyzzzz-us-east-1 を削除しました。
