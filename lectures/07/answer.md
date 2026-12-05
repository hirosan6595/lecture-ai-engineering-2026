# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。終わらなかった STEP は、空欄のままでかまいません。 -->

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
      + source_code_hash               = "ViUGuAuVGZr3M5rOjdYeXB0JTR2TFVdsZfFalmfvEOc="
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
              + "MODEL_ID" = "us.amazon.nova-lite-v1:0"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    } 
```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E20X5ADOPRFI91
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-04T06:46:57.598000+00:00 2026/12/04/[$LATEST]78b50fa1e4a3404493ed6d59665b11ab Using model: us.amazon.nova-lite-v1:0
2026-12-04T06:47:00.149000+00:00 2026/12/04/[$LATEST]78b50fa1e4a3404493ed6d59665b11ab Bedrock response: {"output": {"message": {"content": [{"text": "Amazon Bedrock は、Amazon Web Services (AWS) が提供する新しい機械学習プラットフォームです。このサービスは、開発者が人工知能（AI）モデルを構築、トレーニング、デプロイするための強力なツールを提供することを目的としています。\n\n以下は、Amazon Bedrock の主要な機能と特徴です：\n\n1. **汎用モデルの提供**：Amazon Bedrock は、さまざまな機械学習タスクに適した汎用モデルを用意しています。これにより、開発者は特定のタスクに最適化されたモデルを選択できます。\n\n2. **カスタムモデルの構築**：開発者は、自身のデータセットを使用してカスタムモデルをトレーニングすることもできます。これにより、特定の業界や用途に合わせてモデルを調整することが可能になります。\n\n3. **モデルのデプロイとスケーリング**：Amazon Bedrock は、モデルのデプロイとスケーリングを容易にします。これにより、開発者は大規模なアプリケーションに適したモデルを迅速に展開できます。\n\n4. **統合された開発環境**：Amazon Bedrock は、AWS のエコシステムと統合されており、他の AWS サービス（例：Amazon SageMaker、AWS Lambda）とシームレスに連携します。\n\n5. **セキュリティとコンプライアンス**：AWS の強力なセキュリティ基盤を活用し、データの保護とコンプライアンスを確保します。\n\nAmazon Bedrock は、機械学習エンジニアやデータサイエンティストがより効率的に AI アプリケーションを構築し、デプロイすることを可能にするプラットフォームとして位置づけられています。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 7, "outputTokens": 369, "totalTokens": 376, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-04T06:47:00.159000+00:00 2026/12/04/[$LATEST]78b50fa1e4a3404493ed6d59665b11ab REPORT RequestId: 0f1bad6f-32a6-407e-a68f-b47f8a3cef75        Duration: 4407.11 ms    Billed Duration: 4737 ms    Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 329.56 ms
```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

- 動作：2026年12月4日 15:47ごろ（JST）チャットで質問を送り、`us.amazon.nova-lite-v1:0` から応答が返ることを確認した。入力は7トークン、出力は369トークンだった。Lambdaの実行時間は4,407.11 ms、最大メモリ使用量は90MB。
- 公開範囲：CloudFrontの画面はURLを知っていれば開けるが、チャットの利用には Cognitoでのログインが必要である。認証トークンなしでAPIに投げても `HTTP/2 401`となった。セルフサインアップは無効で、allowed_emailsに指定され、Cognitoに登録された利用者のみがログインできる。
- 構成：CloudFrontがS3に保存された画面ファイルを配信する。Cognitoが利用者を認証し、API Gatewayがトークンを検証しLambdaにリクエストを渡す。LambdaがBedrockを呼び出し、実行ログは CloudWatch Logsに記録される。
- 月額試算：100人が1日10回、月20日使うと仮定し、月の使用回数を20,000回とする。演習の実測値を当てはめると、月の入力は140,000トークン、出力は7,380,000トークンになる。AmazonNovaLiteの単価を100万トークンあたり入力0.06USD、出力0.24USDと仮定すると、月額の推論料金は `0.14×0.06+7.38 ×0.24=1.78USD`となる。

- AIツールを使った箇所と、自分で確かめた範囲：
提出用のLambdaログの抜き出し方、ログのトークン数を月額試算に使う方法を聞いた。ログの内容の詳細については自分で確かめた。
- 気づき・疑問：

### 実装 の記録
<!-- 実装に取り組んだ場合だけ書きます。 -->
- 変更したところと理由：
  - simplechat/lambda/index.pyのinferenceConfig.maxTokensを512→64に変更（ほかの設定は不変）
  - 理由：出力の上限を小さくすると、同じ質問で回答・トークン数・応答時間がどう変わるかを確かめる。変更前の回答は93トークンだったので64にすれば途中で切れる可能性

- plan の差分（最後の行と、変わるリソース）：
  - 最後の行：`Plan: 0 to add, 1 to change, 0 to destroy.`
  - 変わるリソース：`aws_lambda_function.chat`（update in-place）。`source_code_hash` が `"ViUG…" -> "5vQa…"` に変わり、`last_modified` が更新される。モデル ID・権限・API Gateway・画面は変わらない
  - 削除・置き換えがないことを確かめてから apply した：`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`

- 変更の前後の結果（同じ質問での違い）：
  - 質問：「Terraform の state とは何か、3文で説明して」（新しい会話の1問目として送信）

    | 項目 | 変更前（21:00） | 変更後（21:17） |
    |---|---|---|
    | モデル | nova-lite | nova-lite |
    | inputTokens | 14 | 14 |
    | outputTokens | 93 | 64 |
    | stopReason | end_turn | max_tokens |
    | 回答 | 3文で完結 | 2文目の途中（「〜計画および適用」）で切れた |
    | Duration | 2,991.96 ms（Init 404 ms） | 2,803.99 ms（Init 354 ms） |

  - 公開版への反映は、公開 URL からの呼び出しで `stopReason: max_tokens`・`outputTokens: 64` になったことで確認した
  - 応答時間の差は約 190 ms と小さく、どちらもコールドスタートを含む1回だけなので、maxTokens の効果とは断定しない

- 戻し方（実際に戻した場合はその結果）：`git restore simplechat/lambda/index.py` → `git diff` で差分なしを確認 → terraform plan（source_code_hashが "5vQa…" -> "ViUG…"に戻った　1 to change）→ apply
  - 結果（21:30）：サインアウトして履歴を消し、同じ質問を送った。inputTokens 14、outputTokens 88、stopReason: end_turn で、回答は3文で完結し、元の動作に戻った
  - outputTokensが93と88で違うのは、temperature=0.7による生成の揺らぎのため
  と思われる（コードは変わらず）
  - 補足：21:24 にも送ったが、画面の履歴が残っていて inputTokens 263（会話の続き）だったため、サインアウトしてやり直した

### 発展1 の記録

<!-- 発展1 に取り組んだ場合だけ書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：

### 発展2 の記録

<!-- 発展2 に取り組んだ場合だけ書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます）。 -->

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
- 片付け：実施した（2026-12-05-22:13(JST)）
  - terraform destroy：Destroy complete! Resources: 36 destroyed.
  - delete-state-bucket.sh で state 用バケットを削除した
  - コンソールで S3・CloudFront・Lambda・API Gateway・Cognito・CloudWatch Logs に残っていないことを確認した