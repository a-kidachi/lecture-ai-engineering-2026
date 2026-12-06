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
- STEP 4 の `cloudfront_distribution_id`：`E2GE6FM2RRE2UE`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T16:22:39.762000+00:00 2026/12/06/[$LATEST]c16a71a0c59244b88f8abfee47c31fb3 Using model: us.amazon.nova-lite-v1:0
2026-12-06T16:22:42.265000+00:00 2026/12/06/[$LATEST]c16a71a0c59244b88f8abfee47c31fb3 Bedrock response: {"output": {"message": {"content": [{"text": "クラウドとデプロイは、IT関連の概念ですが、異なる意味を持ちます。\n\n1. **クラウド (Cloud)**：\n   - **定義**：クラウドは、インターネットを通じてリソース（サーバー、ストレージ、ソフトウェアなど）を提供するサービスの総称です。\n   - **特徴**：\n     - オンデマンドの利用：必要なリソースをいつでも利用可能。\n     - スケーラビリティ：リソースの増減が容易。\n     - コスト効率：初期投資が少なく、使用状況に応じて支払うペイ・アズ・ユー・ゴー方式が多い。\n\n2. **デプロイ (Deploy)**：\n   - **定義**：デプロイとは、アプリケーションやソフトウェアを運用環境に配置し、利用可能にするプロセスのことです。\n   - **特徴**：\n     - アプリケーションのリリース：開発したソフトウェアを本番環境に導入する。\n     - 自動化：CI/CDツールを使用して、デプロイプロセスを自動化することも多い。\n     - フェーズ：開発、テスト、ステージング、本番など、複数のフェーズを経ることが多い。\n\n**まとめ**：\n- **クラウド**はサービスの提供形態であり、**デプロイ**はアプリケーションを運用環境に配置するプロセスです。クラウドを利用してデプロイを行うことも一般的です。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 19, "outputTokens": 310, "totalTokens": 329, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T16:22:42.282000+00:00 2026/12/06/[$LATEST]c16a71a0c59244b88f8abfee47c31fb3 REPORT RequestId: 8d84ce42-77e6-4286-8561-fea632b6121c    Duration: 4286.22 ms    Billed Duration: 4639 ms        Memory Size: 128 MB       Max Memory Used: 90 MB  Init Duration: 351.92 ms
```

- 気づき・疑問：
  - Terraformを利用することで、複数のAWSリソースを一括で構築し、実行前に変更内容を確認できることを学んだ。また、未認証アクセスが拒否されることを実際に確認し、安全な公開における認証の重要性を理解した。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：
  - Terraformを利用してAWS上にチャットアプリをデプロイした。
  - ログイン、AIからの回答取得、未認証アクセスの拒否、実行ログの確認を行った。
  - 構築されたAWSリソースを確認し、月額推論費用を試算した。

- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作
    - 確認日時：2026年12月7日 01:22頃（日本時間）
    - 使用モデル：Amazon Nova Lite（us.amazon.nova-lite-v1:0）
    - 入力トークン数：19
    - 出力トークン数：310
    - 合計トークン数：329
    - Lambda実行時間：4286.22 ms
    - Lambda割り当てメモリ：128 MB
    - Lambda最大使用メモリ：90 MB

  - 公開範囲
    - CloudFrontのURLには誰でもアクセスできるが、未認証の場合はログイン画面が表示される。
    - Cognitoに事前登録された利用者のみチャット機能を利用できる。
    - 一般利用者による新規登録は禁止されている。
    - 認証情報なしでAPIへアクセスした場合、HTTPステータス401が返ることを確認した。

  - 構成
    - CloudFront：画面配信（aws_cloudfront_distribution.website）
    - S3：画面ファイル保存（aws_s3_bucket.website）
    - Cognito：利用者認証（aws_cognito_user_pool.chatbot）
    - API Gateway：API受付・認証（aws_api_gateway_rest_api.chatbot）
    - Lambda：チャット処理（aws_lambda_function.chat）
    - Bedrock：AIによる回答生成（LambdaからNova Liteを呼び出す）
    - CloudWatch Logs：ログ管理（aws_cloudwatch_log_group.chat_lambda）
    - IAM：実行権限管理（aws_iam_role.chat_lambda）
    - terraform state listにより、36件の管理対象リソースと8件のデータソースを確認した。

  - 月額試算
    - 利用者数：1人
    - 1日あたりの質問数：10回
    - 月間利用日数：30日
    - 月間質問数：300回
    - 1回あたりの入力トークン数：19
    - 1回あたりの出力トークン数：310
    - 入力単価：100万トークンあたり0.06 USD
    - 出力単価：100万トークンあたり0.24 USD
    - 計算式：300 × (19 × 0.06 + 310 × 0.24) ÷ 1,000,000
    - 月額推論費用：0.022662 USD（約0.023 USD/月）
    - 参考：Amazon Bedrock料金ページ（https://aws.amazon.com/bedrock/pricing/）
    - 無料枠適用前の推論費用のみの試算であり、その他のAWSサービスの料金は含めていない。会話履歴や回答の長さによって費用は変動する。

- AI ツールを使った箇所と、自分で確かめた範囲：
  - ChatGPTを利用して操作手順の確認、実行結果の解説、月額費用の計算、回答内容の整理を行った。
  - AWSへのログイン、Terraformの実行、チャットアプリの操作、認証の確認、ログの取得は自分で実施した。

- 気づき・疑問：
  - AIアプリケーションを公開するためには、AIモデルだけでなく、画面配信、認証、API、権限管理などの複数の仕組みが必要であることを理解した。また、トークン数と利用回数から推論費用を試算できることを学んだ。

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
- `terraform destroy` の最後の行：`Destroy complete! Resources: 36 destroyed.`
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`
