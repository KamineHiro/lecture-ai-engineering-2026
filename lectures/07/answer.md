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

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`E86PPSK3GWT4J`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T15:26:46.801000+00:00 2026/12/06/[$LATEST]85488ae8fdce46babcb334484465acfb Using model: us.amazon.nova-lite-v1:0
2026-12-06T15:26:47.730000+00:00 2026/12/06/[$LATEST]85488ae8fdce46babcb334484465acfb Bedrock response: {"output": {"message": {"content": [{"text": "こんばんは！現在時刻をお知らせするのは難しいですが、お住まいの地域の時刻を知りたい場合は、スマートフォンやコンピューターの時計、またはインターネットのワールドタイム機能をご利用いただけます。お手元にあるデバイスの時刻設定をご確認いただくことで、正確な時刻を知ることができます。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 12, "outputTokens": 73, "totalTokens": 85, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T15:26:47.732000+00:00 2026/12/06/[$LATEST]85488ae8fdce46babcb334484465acfb REPORT RequestId: 4f540a4b-5140-4a7f-953f-240057711f82      Duration: 2654.35 ms    Billed Duration: 2986 ms        Memory Size: 128 MB     Max Memory Used: 90 MB    Init Duration: 331.20 ms
2026-12-06T15:35:19.296000+00:00 2026/12/06/[$LATEST]3a206f36bbcd4e45bdeee7b591f9995d Using model: us.amazon.nova-lite-v1:0
2026-12-06T15:35:20.105000+00:00 2026/12/06/[$LATEST]3a206f36bbcd4e45bdeee7b591f9995d Bedrock response: {"output": {"message": {"content": [{"text": "やっほー！元気そうでよかったですね！今日は何か特別なことを計画していますか？何かお手伝いできることがあれば教えてください！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 96, "outputTokens": 37, "totalTokens": 133, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T15:35:20.116000+00:00 2026/12/06/[$LATEST]3a206f36bbcd4e45bdeee7b591f9995d REPORT RequestId: 73673ad0-7786-493f-8127-eae93c2c8d0a      Duration: 2581.89 ms    Billed Duration: 2919 ms        Memory Size: 128 MB     Max Memory Used: 90 MB    Init Duration: 336.66 ms
2026-12-06T15:35:32.461000+00:00 2026/12/06/[$LATEST]3a206f36bbcd4e45bdeee7b591f9995d Using model: us.amazon.nova-lite-v1:0
2026-12-06T15:35:35.489000+00:00 2026/12/06/[$LATEST]3a206f36bbcd4e45bdeee7b591f9995d Bedrock response: {"output": {"message": {"content": [{"text": "素晴らしいですね！AWSはクラウドコンピューティングサービスを提供する非常に強力なプラットフォームです。勉強を始めたばかりであれば、まずは以下のような基本的なコンポーネントから学ぶことをお勧めします：\n\n1. **EC2 (Elastic Compute Cloud)**: 仮想サーバーを利用するためのサービスです。OSやアプリケーションをインストールして使用できます。\n\n2. **S3 (Simple Storage Service)**: オブジェクトストレージサービスで、データの保存やバックアップに使用されます。\n\n3. **IAM (Identity and Access Management)**: ユーザーやグループのアクセス権限を管理するサービスです。\n\n4. **RDS (Relational Database Service)**: データベースサービスで、MySQL、PostgreSQL、Oracle、SQL Serverなどのリレーショナルデータベースを簡単にデプロイできます。\n\n5. **Lambda**: サーバーレスコンピューティングサービスで、イベントに応じてコードを実行できます。\n\n6. **VPC (Virtual Private Cloud)**: プライベートなネットワーク環境を提供するサービスで、EC2やRDSなどのリソースを安全に配置できます。\n\n7. **CloudFormation**: インフラストラクチャをコードとして管理できるサービスで、リソースのデプロイや更新を自動化できます。\n\n8. **SNS (Simple Notification Service)** と **SQS (Simple Queue Service)**: メッセージングサービスで、アプリケーション間の非同期メッセージングや通知に使用されます。\n\n9. **CloudWatch**: リソースの監視やログ管理を行うサービスです。\n\n10. **Route 53**: ドメインネームシステム (DNS) サービスで、ウェブサイトやアプリケーションのドメイン名を管理できます。\n\nまずはAWS Management Consoleにアクセスして、これらのサービスを試してみましょう。AWSの公式ドキュメントやチュートリアルも参考にすると良いでしょう。頑張ってください！何か質問があれば、いつでも聞いてください。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 144, "outputTokens": 414, "totalTokens": 558, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T15:35:35.491000+00:00 2026/12/06/[$LATEST]3a206f36bbcd4e45bdeee7b591f9995d REPORT RequestId: e3fa1e6d-c662-4b32-9f35-7ba8287a96c7      Duration: 3029.60 ms    Billed Duration: 3030 ms        Memory Size: 128 MB     Max Memory Used: 90 MB
2026-12-06T15:36:03.169000+00:00 2026/12/06/[$LATEST]3a206f36bbcd4e45bdeee7b591f9995d Using model: us.amazon.nova-lite-v1:0
2026-12-06T15:36:05.973000+00:00 2026/12/06/[$LATEST]3a206f36bbcd4e45bdeee7b591f9995d Bedrock response: {"output": {"message": {"content": [{"text": "もちろんです！IAM（Identity and Access Management）はAWSのサービスで、ユーザーやグループのアクセス権限を管理するためのツールです。IAMはAWSリソースへの安全なアクセスを提供し、誰が何をできるかを制御します。以下にIAMの基本的な概念と機能をわかりやすく説明します。\n\n### IAMの基本的な概念\n\n1. **ユーザー**: 個々の人間やアプリケーションがIAMを使用してアクセスするエンティティです。各ユーザーには一意のIDが割り当てられます。\n\n2. **グループ**: ユーザーの集合体で、グループに属するユーザーは同じアクセス権限を持ちます。グループにユーザーを追加することで、複数のユーザーに同じ権限を簡単に適用できます。\n\n3. **ポリシー**: ポリシーは、特定のAWSリソースへのアクセス権限を定義するJSON形式の文書です。ポリシーはユーザーやグループにアタッチして適用します。\n\n4. **ロール**: ロールは、一時的にAWSリソースへのアクセス権限を委譲するためのポリシーです。ロールは信頼関係を持つサービスやアカウント間で使用できます。\n\n### IAMの基本的な機能\n\n1. **ユーザーの作成**: IAMコンソールから新しいユーザーを作成し、ユーザー名とパスワードを設定します。\n\n2. **グループの作成**: グループを作成して、ユーザーにアクセス権限を簡単に割り当てます。\n\n3. **ポリシーの作成**: ポリシーを作成して、ユーザーやグループに特定の権限を付与します。例えば、S3バケットへの読み取り/書き込み権限を付与するポリシーを作成できます。\n\n4. **ロールの作成**: ロールを作成して、サービスやアカウント間で一時的に権限を委譲します。例えば、EC2インスタンスがS3バケットにアクセスする必要がある場合に、ロールを作成してEC2インスタンスにアタッチします。\n\n### IAMのベストプラクティス\n\n1. **最小権限の原則**: ユーザーやグループに必要な最小限の権限のみを付与します。過剰な権限を与えてしまうと、セキュリティリスクが高まります。\n\n2. **パスの使用**: パスを使用してユーザーやグループを整理します。例えば、開発者向けと管理者向けにパスを分けることで、"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 570, "outputTokens": 512, "totalTokens": 1082, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T15:36:05.977000+00:00 2026/12/06/[$LATEST]3a206f36bbcd4e45bdeee7b591f9995d REPORT RequestId: db8b4c0f-c505-4ea4-9cba-1f22a169a975      Duration: 2808.04 ms    Billed Duration: 2809 ms        Memory Size: 128 MB     Max Memory Used: 90 MB
```

- 気づき・疑問：挨拶程度の質問には短めの文章で返ってきた。現在時刻のように、モデルには分からないことは「分からない」と答えていた。一方で、AWS や IAM の解説を頼むと回答はかなり長めだった。IAM の解説は途中で切れていた（`stopReason: "max_tokens"`）。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装 / 発展1 / 発展2
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
- AI ツールを使った箇所と、自分で確かめた範囲：
- 気づき・疑問：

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
