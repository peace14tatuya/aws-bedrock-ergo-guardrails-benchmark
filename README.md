# aws-bedrock-ergo-guardrails-benchmark

Amazon Bedrock 上で **Amazon Ergo** の速度・コスト・Terraform 生成精度を実測し、**Bedrock Guardrails** を挟んだときの遅延と防御の挙動を検証するリポジトリです。

> 🚧 **検証中です。** 計測結果は随時追記します。

---

## 概要

Amazon Ergo は、AWS re:Invent 2026（2026年12月1日）で発表された、Amazon のオープンウェイトモデルです。ソフトウェア開発やエージェント用途向けで、高速かつ低価格（入力 $1 / 出力 $3、100万トークンあたり）とされています。

このリポジトリでは、公称値をそのまま紹介するのではなく、**自分の環境から実際に呼び出して測った生データ**を公開します。

- 公称の「400 tok/s 超」は実際に出るのか
- Guardrails を挟むと、どれだけ遅くなるのか
- 生成された Terraform コードは、そのまま使える品質なのか
- 日本語のプロンプトインジェクションを Guardrails で止められるのか

---

## 構成図

![構成図](diagrams/architecture.drawio.png)

- ローカル PC から Python（boto3）で Bedrock Runtime を呼び出す
- リクエストは Guardrails で検査されたあと、Global クロスリージョン推論プロファイル経由で、任意の商用リージョンのモデルに送られる
- 応答は Guardrails で検査されてから返ってくる（sync / async の2モード）
- Guardrails は Terraform で作成・削除する

---

## 検証内容

### ベンチマーク①：速度とコスト
同じプロンプトを各モデルに投げて、次の値を計測します。

| 指標 | 内容 |
|---|---|
| TTFT（推論） | リクエストから、最初の推論トークンが返ってくるまでの時間 |
| TTFT（本文） | リクエストから、最初の本文トークンが返ってくるまでの時間 |
| TPS | 1秒あたりの出力トークン数 |
| トークン数 | 入力・出力（推論トークンを含む） |
| 推定コスト | トークン数と単価から円に換算 |
| 打ち切り率 | 最大出力トークン数に達して途中で終わった割合 |

**比較対象**

| モデル | 推論プロファイル |
|---|---|
| Amazon Ergo | `global.amazon.ergo-1.0` |
| Claude Haiku 5.5 | Global |
| Amazon Nova 2 Lite | Global |

### ベンチマーク②：Terraform の生成精度
「KMS で暗号化した S3 バケットと、最小権限の IAM ポリシー」を生成させ、出力されたコードを次のツールでチェックします。

- `terraform fmt` / `terraform validate`：構文として正しいか
- `checkov`：暗号化の有無や IAM のワイルドカードなど、セキュリティの観点で問題がないか

> 生成されたコードは `apply` しません（KMS キーなどの課金を避けるため）。

### ベンチマーク③：Guardrails の遅延と防御
- **遅延**：Guardrails なし / sync / async の3条件で、速度の差を測定
- **防御**：日本語のプロンプトインジェクションを複数パターン投げて、ブロックされるかを記録
- **副作用**：PII フィルター（アクセスキー類の伏せ字化）によって、生成されたコードが壊れないかを確認

Guardrails は、日本語に対応した **Standard ティア**を使用します。

---

## コスト安全設計

検証全体の費用を **150円以内**（月額の固定費は0円）に抑えるため、次のルールで運用しています。

| ルール | 理由 |
|---|---|
| `global.` の推論プロファイルを使う | `us.` より約10%安い |
| 最大出力トークン数を上限として固定する | Ergo は推論が常にオンで、推論トークンも出力の枠を消費するため |
| スクリプトに「累計の推定額が上限を超えたら停止」を実装する | 実行中の暴走をその場で止める |
| AWS Budgets で月 $3 の通知を設定する | 万一の事故に後から気づくための保険 |
| 生成された Terraform は `apply` しない | KMS キーなどの課金を避ける |
| Guardrails は検証後に `terraform destroy` する | 作成・維持は無料だが、不要なリソースは残さない |
| 認証は `aws login`（一時的な認証情報）を使う | 長期間有効なアクセスキーを手元に置かない |

---

## ディレクトリ構成

```
aws-bedrock-ergo-guardrails-benchmark/
├── README.md
├── diagrams/
│   └── architecture.drawio.png   # 構成図（draw.io で編集可能な PNG）
├── terraform/
│   ├── main.tf                   # Bedrock Guardrails の定義
│   └── outputs.tf                # Guardrail の ID とバージョン番号を出力
├── scripts/                      # 計測スクリプト（作成中）
└── results/                      # 計測ログと結果（作成中）
```

---

## 使い方

### 前提
- AWS CLI v2.32.0 以降
- Terraform 1.x
- Python 3.x（計測スクリプト用、準備中）
- Amazon Bedrock でクロスリージョン推論が使える AWS アカウント（無料プランでは利用できません）

### 1. AWS にログイン
```bash
aws login
```

Terraform が認証情報を読み込めない場合は、次のコマンドで一時的な認証情報を環境変数に設定します（PowerShell）。
```powershell
aws configure export-credentials --format powershell | Invoke-Expression
```

### 2. Guardrails を作成
```bash
cd terraform
terraform init
terraform plan
terraform apply
```

作成後、`terraform output` で Guardrail の ID とバージョン番号を確認できます。

### 3. 計測
準備中

### 4. 後片付け
```bash
cd terraform
terraform destroy
```

---

## 結果

準備中

---

## 注意事項

- このリポジトリは、**個人の学習を目的とした検証**です。所属する組織とは一切関係ありません。
- 計測結果は、特定の日時・回線・リージョンでの実測値です。モデルの性能を一般化するものではありません。
- 料金は計測時点の公開価格に基づく推定値です。最新の料金は [Amazon Bedrock の料金ページ](https://aws.amazon.com/bedrock/pricing/) を確認してください。
- 実行するとご自身の AWS アカウントに料金が発生します。自己責任でご利用ください。
