# AWS 高可用性 Web3層アーキテクチャ構築（CloudFormation / IaC）

## 1. プロジェクト概要
オンプレミスからのクラウド移行および実務の標準的なWeb基盤を想定し、**高可用性・セキュリティ・再現性（IaC化）**を意識したWeb3層アーキテクチャをAWS上に設計・構築しました。

まずはマネジメントコンソールからの手動構築によってネットワークの疎通や依存関係・障害切り分けを検証した上で、同一環境を **CloudFormation（YAML）** としてコード化し、数分で自動構築・一括削除（コスト最適化）できる状態を実現しています。

---

## 2. システム構成図

```mermaid
flowchart LR
    User([インターネット / ユーザー]) -->|HTTP: 80| IGW[Internet Gateway]

    subgraph VPC [VPC: 10.0.0.0/16]
        IGW --> ALB[ALB: alb-sg]

        subgraph AZ1 [ap-northeast-1a]
            subgraph Pub1a [Public Subnet: 10.0.1.0/24]
                EC2_1A[EC2: Web-1A / web-sg]
            end
            subgraph Priv1a [Private Subnet: 10.0.11.0/24]
                RDS[(RDS: MySQL / db-sg)]
            end
        end

        subgraph AZ2 [ap-northeast-1c]
            subgraph Pub1c [Public Subnet: 10.0.2.0/24]
                EC2_1C[EC2: Web-1C / web-sg]
            end
            subgraph Priv1c [Private Subnet: 10.0.12.0/24]
                Standby[予備サブネット]
            end
        end

        ALB -->|HTTP: 80| EC2_1A
        ALB -->|HTTP: 80| EC2_1C
        EC2_1A -->|MySQL: 3306| RDS
        EC2_1C -->|MySQL: 3306| RDS
    end
```

---

## 3. 動作確認エビデンス（構築・負荷分散・IaC完了画面）

### ALBによるマルチAZ負荷分散の切り替え確認（1A / 1C）
<img width="1585" height="735" alt="FireShot Capture 592 -  -  my-alb-957576733 ap-northeast-1 elb amazonaws com" src="https://github.com/user-attachments/assets/4a8482bd-ab9e-40a1-9952-35047224f652" />
<img width="1585" height="735" alt="FireShot Capture 593 -  -  my-alb-957576733 ap-northeast-1 elb amazonaws com" src="https://github.com/user-attachments/assets/e8fb85c7-81f1-4c86-9a47-9e1c647ef3da" />

### CloudFormationによる全自動構築の切り替え確認（1A / 1C）
<img width="1585" height="735" alt="FireShot Capture 600 -  -  cfn-my-alb-2024626401 ap-northeast-1 elb amazonaws com" src="https://github.com/user-attachments/assets/f27e3a0e-a5e3-4f28-956d-f421ed569c16" />
<img width="1585" height="735" alt="FireShot Capture 601 -  -  cfn-my-alb-2024626401 ap-northeast-1 elb amazonaws com" src="https://github.com/user-attachments/assets/47655a16-c9b0-4879-a99d-1fe4777eb680" />



## 4. 使用技術・AWSサービス一覧

| カテゴリ | サービス / 技術 | 用途・設定内容 |
| :--- | :--- | :--- |
| **ネットワーク** | VPC, Subnet, Internet Gateway, Route Table | 独自CIDR (`10.0.0.0/16`) 設計、2AZ × 2層（計4サブネット）分割、ルーティング制御 |
| **負荷分散** | Application Load Balancer (ALB) | 複数AZのEC2に対するHTTPトラフィックの分散・ヘルスチェック |
| **コンピューティング** | EC2 (Amazon Linux 2023 / t3.micro), Apache | UserDataを用いたWebサーバーの自動プロビジョニング |
| **データベース** | Amazon RDS (MySQL) | プライベートサブネットへの配置（パブリックアクセス無効化） |
| **セキュリティ** | Security Group | 役割別の3層分割およびセキュリティグループID参照による最小権限通信制御 |
| **IaC（自動化）** | AWS CloudFormation (YAML) | 全リソースのコード化、ワンクリック構築および一括削除の実装 |

---

## 5. 設計意図・工夫したポイント

### ① マルチAZ構成による高可用性（冗長化）の確保
* 単一障害点（SPOF）を排除するため、2つのアベイラビリティーゾーン（`ap-northeast-1a` / `ap-northeast-1c`）にサブネットおよびWebサーバー（EC2）を分散配置しました。
* ALBのターゲットグループによるヘルスチェックと負荷分散により、片系障害時でもサービスが継続できる構成としています。

### ② 多層防御を意識したネットワーク・セキュリティ設計
* **サブネットの役割分離：** Web層はインターネット通信が可能なパブリックサブネットへ、DB層（RDS）はインターネットゲートウェイへのルートを持たないプライベートサブネットへ配置し、外部からの直接アクセスを完全に遮断しました。
* **セキュリティグループの連鎖制御：** `alb-sg` → `web-sg` → `db-sg` の3層に分割し、インバウンドルールのソースにIPアドレスではなく上位層のセキュリティグループIDを指定することで、想定外の経路からの通信を防止しています。

### ③ CloudFormationによるIaC化と検証コストの最適化
* 手動構築で各リソースの依存関係やパラメータを確認した後、同じ構成を `web-3tier-architecture.yaml` としてコード化しました。
* AWS Systems Manager（SSMパラメータストア）から最新のAmazon Linux 2023 AMI IDを動的に取得する仕組みを取り入れ、AMI IDの陳腐化を防いでいます。
* 検証終了後はスタック削除により全リソース（RDSスナップショット含む）を一括破棄できるため、ランニングコストを最小限に抑えつつ、いつでも同一環境を5〜10分で再現可能です。

---

## 6. 構築時のトラブルシューティング（一次切り分け・復旧経験）

手動構築の検証過程において、以下の事象が発生した際、ネットワークおよび設定の一次切り分けを実施して復旧させました。

* **発生事象：** ALBのターゲットグループにおいて、片系（`1c`側）のEC2インスタンスのみヘルスチェックが `Unhealthy` となり、トラフィックが振り分けられない状態が発生。
* **切り分けと原因特定：**
  1. 対象EC2のサブネット配置およびルートテーブル（IGWへのデフォルトルート有無）を確認
  2. セキュリティグループ（`web-sg`）のインバウンド許可ルール（ALBからのHTTP:80許可）を確認
  3. サブネット設定・通信経路の不備によりUserDataによる `httpd` インストールが完了していなかったことを特定
* **対応・結果：** 正しいパブリックサブネットおよびセキュリティグループを指定して再構築・ターゲット再登録を実施し、ステータスが `Healthy` へ復旧。ブラウザ更新時に `1A` と `1C` の応答が正常に切り替わることを確認しました。

---

## 7. デプロイ手順（再現方法）

1. 本リポジトリ内の `web-3tier-architecture.yaml` をダウンロードします。
2. AWSマネジメントコンソールにて **CloudFormation** を開き、「スタックの作成（新しいリソースを使用）」を選択します。
3. テンプレートファイルのアップロードから `web-3tier-architecture.yaml` を指定し、任意のスタック名を入力して作成を実行します（約5〜10分で `CREATE_COMPLETE` となります）。
4. 完了後、「出力（Outputs）」タブに表示される `ALBWebsiteURL` へ `http://` でアクセスし、リロードごとに `1A` と `1C` の表示が切り替わることを確認します。
5. 検証終了後は、CloudFormationの画面から該当スタックの「削除」を実行することで、すべてのリソースが自動的に削除されます。

---

## 8. 今後の拡張予定（ロードマップ）
* [ ] **Auto Scaling の導入：** CPU使用率に応じたEC2インスタンスの自動増減の実装
* [ ] **HTTPS化（SSL/TLS対応）：** Route 53 および ACM を用いた独自ドメインでの暗号化通信の実装
* [ ] **運用監視の自動化：** CloudWatch アラームおよび SNS を用いた障害検知・メール通知の実装
