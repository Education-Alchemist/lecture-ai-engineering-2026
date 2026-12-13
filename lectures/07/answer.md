# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
Plan: 36 to add, 0 to change, 0 to destroy.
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

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`："E384WJ2EEHL08G"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
REPORT RequestId: e44affef-e750-4cbf-ac15-2153a443421b    Duration: 1930.37 ms    Billed Duration: 1931 msMemory Size: 128 MB     Max Memory Used: 90 MB
```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装 / 発展1 / 発展2
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
- AI ツールを使った箇所と、自分で確かめた範囲：
- 気づき・疑問：
【動作】
Terraformを用いてAWS上にチャットアプリを構築し、ログイン後にAmazon Nova Liteから日本語の回答が返ることを確認した。チャット画面では少なくとも2回の質問と回答を確認した。2026年12月13日12時14分頃（日本時間）のLambdaログでは、実行時間1930.37ms、割り当てメモリ128MB、最大使用メモリ90MBであった。使用モデルは設定上 us.amazon.nova-lite-v1:0 である。

【公開範囲】
CloudFrontのURLからログイン画面にはアクセスできるが、チャットを利用するにはCognitoによる認証が必要である。ログイン情報を付けずにAPIへPOSTした結果は HTTP/2 401 となり、未認証のアクセスが拒否されることを確認した。また、自由なサインアップはできず、allowed_emails に設定されたユーザーのみが利用できる。

【構成】
Reactで作成した画面をS3に保存し、CloudFrontで配信する。Cognitoがユーザー認証を担当し、API Gatewayがリクエストを受け付け、LambdaがBedrockのNova Liteを呼び出して回答を返す。実行記録はCloudWatch Logsで確認できる。これらのリソースはTerraformで管理し、stateは別のS3バケットに保存される。

【月額試算】
利用者100人が1日10回、月20日利用すると仮定すると、月間20,000回の質問となる。1回当たり入力500トークン、出力200トークンと仮定する。Nova Liteの料金を入力100万トークン当たり0.06ドル、出力100万トークン当たり0.24ドルとすると、入力料金は0.60ドル、出力料金は0.96ドルで、推論料金は月額約1.56ドルとなる。これは実測値ではなく仮定に基づく試算であり、Lambda、API Gateway、CloudFront、S3、CloudWatch Logsなどの料金は別途必要となる。無料利用枠は考慮していない。
一方、今回の認証設定やエラー対応には苦労した。将来、自分で教育用AIアプリを開発する際には、学習者が迷わず利用できる認証の仕組みや、問題が起きたときに原因を確認できるログの設計について、さらに学びたい。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：
変更理由：
生成AIを看護学生の問診練習に利用できるか検討するため、一般的なチャットAIを模擬患者として動作させることを試みた。

変更内容：
simplechat/lambda/index.py の request_payload にシステムプロンプトを追加し、68歳女性の呼吸困難を想定した患者役を指定した。

変更前後の結果：
変更前は「私はAIアシスタントなので、体調や感情はありません」と回答したが、変更後は患者として症状を説明し、会話を継続できた。

一方、質問されていない症状まで説明したり、設定にない症状の変化を回答したりすることがあった。問診練習への活用には、情報開示の制御や患者設定との一貫性を改善する必要があると感じた。

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

発展1：LLMの接続先変更（Bedrock → Gemini API）
【変更の目的】

看護学生の問診練習に使用する患者AIについて、LLMの接続先をAmazon BedrockのNova LiteからGemini APIに変更し、同じ患者設定・同じ質問に対する応答の違いを確かめた．

【APIの仕様と実装】

Gemini APIでは、HTTPSのPOSTリクエストで`generateContent`を呼び出し、x-goog-api-keyヘッダーで認証する．会話履歴は`contents`に格納し、AIの発言者を`assistant`から`model`に変換した．患者設定は`systemInstruction`に記述し、生成設定は`generationConfig`で指定した．回答は`candidates[0].content.parts`から、トークン使用量は`usageMetadata`から取得できる．

最初にCodespacesから`curl`でGemini APIを直接呼び出し、回答が返ることを確認した．このときのモデルは`gemini-3.5-flash-lite`で、入力9トークン、出力34トークン、合計43トークンだった．

その後、LambdaにPython標準ライブラリの`urllib.request`を使ったGemini API呼び出し処理を追加した．APIキーはAWS Secrets Managerに保存し、Lambdaには対象のシークレットを読み取る`secretsmanager:GetSecretValue`権限を付与した．APIキー自体は、コードやTerraformの設定ファイルには記載しなかった．

Terraformの変更計画は次のとおりだった．

Plan: 1 to add, 1 to change, 0 to destroy.

Gemini APIキーを読み取るIAMポリシーが追加され、Lambdaのコードと環境変数が更新された．再デプロイ後、チャットアプリからGeminiによる患者AIの応答を確認できた．

【観測した問題と修正の根拠】

Gemini APIへの接続では、今回の検証中に認証エラーやAPI形式のエラーは観測されなかった．一方、BedrockとGeminiではリクエストやレスポンスのJSON形式が異なるため、モデル名を変更するだけでは接続できない．公式API仕様と実際のAPI応答を確認し、会話履歴、患者設定、回答の取り出し方をGemini用に変更した．

患者AIの応答では、設定にない病歴を答えてしまう問題があった．「以前、心不全と言われましたか？」という質問に対し、Nova Liteは「以前に心不全と言われたことがある」と答え、Geminiは「心不全と言われたことはない」と答えた．しかし、患者設定には心不全の既往があるとも、ないとも書いていなかった．「設定にない情報は推測せず、分からないと答える」と指示していたため、どちらも設定に忠実な応答ではなかった．

【変更前後の比較】

両モデルに、同じ5つの質問を同じ順番で送った．Nova Liteは最初の体調確認で、階段を上るときや夜間の息苦しさまで説明した．Geminiは最初に息苦しさについて簡潔に答え、詳しく尋ねられてから症状の経過や悪化する場面を説明した．

今回の一連の会話では、Geminiは問診の進行に合わせて情報を話す傾向が見られた．ただし、病歴については両モデルとも設定にない内容を答えており、患者設定への忠実さに課題があった．今回の比較だけでモデルの優劣を判断せず、患者らしさ、情報を話すタイミング、症例設定との一貫性を分けて、繰り返し確認する必要がある．

【Gitによる保存と切り戻し】

変更前のNova Lite版患者AIをコミット`28540c4`、変更後のGemini版をコミット`24d2884`として保存し、GitHubへプッシュした．

Gemini版の動作確認後、git restore --source=28540c4を使って`index.py`と`lambda.tf`をNova Lite版に戻した．terraform.tfvarsはGit管理外のため、model_idを手動で戻した．

切り戻し時のTerraform計画は次のとおりだった．

Plan: 0 to add, 1 to change, 1 to destroy.

この計画では、Gemini用IAMポリシーの削除と、Lambdaのコード・環境変数の更新が示された．計画を確認した後、Terraformで切り戻しを実施した．

【気づき・疑問】

LLMの接続先を変更するには、モデル名だけでなく、APIの認証方法、リクエスト形式、レスポンス形式、IAM権限などを理解する必要があると分かった．また、Gitでプログラムを戻す操作と、TerraformでAWS上の実行環境を戻す操作は別だと学んだ．

患者AIでは、自然に会話できることと、症例情報を正確に保つことは別の課題だと感じた．今後は、患者らしさ、情報を話すタイミング、症例情報との一貫性を分けて評価したい．また、複数のLLMを切り替えながら、同じ症例で比較できる仕組みに発展させたい

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：エラーが0件であること、Greenの平均処理時間がBlueの2倍以内であること、質問に沿った回答が得られることとした．また、Greenの実行回数が3回未満の場合は、追加で30回実行することとした．

- 2-1 Green の変更：BlueのAmazon Nova Lite（バージョン1）から、GreenのAmazon Nova Micro（バージョン2）に変更した．

- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
  - エイリアス化：`Plan: 3 to add, 3 to change, 2 to destroy.`
  - カナリア：`Plan: 0 to add, 2 to change, 0 to destroy.`
  - 全面切り替え：`Plan: 0 to add, 1 to change, 0 to destroy.`
  - 切り戻し：`Plan: 0 to add, 1 to change, 0 to destroy.`

- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：Greenへの振り分け割合を10％に設定し、最初の30回ではBlueが28回、Greenが2回であった．事前に決めた判断基準に従って30回追加した結果、合計60回のうちBlueが56回（93.3％）、Greenが4回（6.7％）であった．ログ上のエラーは両モデルとも0件であり、コールドスタートを除いた平均処理時間はBlueが612.08 ms、Greenが346.92 msであった．Greenの平均処理時間はBlueより約43.3％短かった．また、両モデルとも質問に沿った回答を生成し、正常に生成を終了していた．

- 2-1 切り替えたか、切り戻したか、その理由：事前に設定した判断基準をすべて満たしたため、Greenへの全面切り替えを実施した．その後、切り戻しの手順を学ぶため、Blueに戻した．今回は簡単な挨拶を使った検証であり、複雑な質問に対する回答の質については追加の検証が必要であると考えた．

- 2-1 切り戻しにかかった時間：Terraformの実行全体で12.002秒、Lambdaエイリアスの更新自体は2秒であった．

- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：AWS CLIで直接エイリアスの接続先をバージョン2に変更した結果、Terraformの設定とAWS上の実際の状態にずれ（ドリフト）が生じた．planでは `function_version = "2" -> "1"` および `Plan: 0 to add, 1 to change, 0 to destroy.` と表示された．Terraformの設定に合わせてバージョン1に戻す方針とした．
- 2-2 使った AI と、指示（貼り付け）：
AIエンジニアリング実践講座の第7回、発展2-2に取り組みます。

simplechatのLambdaを、エイリアスliveの重み付けを利用してBlue/Greenデプロイしてください。

作業ディレクトリ：simplechat/terraform
講義の手順：lectures/07/problem.md の「2-1」
AWSプロファイル：lecture-practical-ai-engineering

【変更内容】
- Blue：現在のNova Lite（バージョン1）
- Green：Nova Liteのまま、lambda/index.pyのmaxTokensを512から16に変更する
- カナリアの割合：10％

【判断基準】
- エラーが0件であること
- コールドスタートを除いたGreenの平均処理時間がBlueの2倍以内であること
- 回答が途中で切れていないこと（stopReasonも確認する）
- Greenへの実行回数が3回未満なら、30回追加すること

【承認ルール】
以下の3か所で必ず作業を停止し、私が承認するまで先に進まないでください。

① Greenのデプロイ前
実行先のAWSアカウント、現在のエイリアス、コード変更、Terraformのplanを確認し、変更するリソースと削除・置き換えの有無を報告してください。

② カナリアの確認後
会話履歴を空にして同じ質問を30回送り、バージョンごとの実行回数、エラー件数、平均処理時間、回答内容、stopReasonを報告してください。
判断基準に照らして、切り替えか切り戻しかを理由とともに提案してください。

③ 全面切り替えまたは切り戻しの適用前
私の判断に従ってTerraformのplanを作成し、内容を報告してください。
承認後に適用し、実際のエイリアスの接続先を確認してください。

【遵守事項】
- terraform applyには、私が承認したplanファイルのみを使用すること
- -auto-approveを使用しないこと
- terraform destroy、terraform stateの操作、force-unlock、AWS CLIによる設定変更を行わないこと
- 変更するファイルはterraform.tfvarsとlambda/index.pyに限定すること
- アカウントID、メールアドレス、APIキー、認証情報を報告に記載しないこと
- 想定外の変更や問題が発生した場合は停止して報告すること
- 実測していない結果は推測で記載しないこと

まずは①の作業を開始してください。
発展2-2：提出用の記録
【2-2 ① デプロイの報告と、自分の判断】

AIからAWSアカウント、Blueのバージョン、コードの変更内容、Terraformの変更計画について報告を受けた．GreenはNova Liteのまま、最大出力トークン数を512から16に変更し、カナリアの割合を10％とした．

Plan: 0 to add, 2 to change, 0 to destroy.

変更対象はLambdaとエイリアスのみであり、意図しない変更やリソースの削除がないことから、デプロイを承認した．

【2-2 ② カナリアの状況の報告と、自分の判断】

会話履歴を空にした状態で、同じ質問を30回送信した．
評価項目	Blue v1	Green v4
最大出力トークン数	512	16
実行回数	27回	3回
実際の振り分け割合	90％	10％
エラー件数	0件	0件
平均処理時間※	538.88 ms	439.13 ms
正常な回答終了	27件	0件
トークン上限による途中終了	0件	3件

※コールドスタートを除外した平均値．

Greenは処理時間とエラー件数の判断基準を満たしていたが、すべての回答が途中で終了していた．AIは回答品質の基準を満たさないことから切り戻しを提案した．自分も処理速度より回答品質を優先すべきと判断し、切り戻しを選択した．

【2-2 ③ 切り替えの報告と、自分の判断】

AIに切り戻しの変更計画を作成させた．

Plan: 0 to add, 1 to change, 0 to destroy.

変更対象はエイリアスのみであり、Greenへの10％の振り分けを解除する内容であったため、適用を承認した．適用後、AIからBlue v1への100％の振り分けに戻ったことの報告を受けた．

【2-2 AIの誤り・ルールに反した動き、自分で行った2-1との違い】

今回の検証では、明らかなAIの誤りや指示したルールに反する動きは確認されなかった．3段階の承認も守られていた．

一方、実際にAIエージェントを使用してみると、情報取得や設定確認などの操作にも、その都度人間の許可が求められた．今回程度の作業であれば、正直なところ、手動で作業した方が早いと感じた．

ただし、ログの収集や集計、事前に設定した判断基準に基づく評価については、AIに任せるメリットを感じた．

AIエージェントを導入するだけでは、必ずしも業務の効率化につながるわけではなく、どの作業をAIに任せ、どの段階で人間が確認・判断するかというワークフローの設計が重要であると感じた．

また、システム上のエラーがなく、処理速度が向上していても、LLMの回答品質が低下している場合がある．特に自分が開発を考えている患者AIでは、システムの正常性だけでなく、患者らしさや症例情報の一貫性など、教育目的に即した評価基準を設定する必要があると考えた．

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済
- `terraform destroy` の最後の行：Destroy complete! Resources: 37 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
- state 用のバケットの削除：バケット simplechat-tfstate-XXXXXXXXXXXX-us-east-1 を削除しました。
- Gemini用シークレット：削除予約済み（復旧可能期間7日間）