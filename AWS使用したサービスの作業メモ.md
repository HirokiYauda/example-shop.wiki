## 概算の出し方
- 転送量の調べ方
```
https://beyondjapan.com/blog/2016/03/howmuch-traffic-data/
```
- メモリ使用量とか調べる
```
https://qiita.com/rsooo/items/42f0902d42bab6ecf175
```

<br>

## 初期設定
- ルートユーザーにMFA設定
- IAMユーザーで、請求情報にアクセスする場合は、設定変更

<br>

## IAM 
- 管理ユーザー作成
- 開発グループとユーザー作成
- 各サービスはロールで制限

<br>

## Billing
- 設定から、メール通知やアラートを許可
- コストエクスプローラーの有効化
- Budgetsで、予算超過した際に、メールで通知されるよう設定
- Cost & Usage Reportsで、料金や使用状況をレポート化して、S3に保存

<br>

## Trusted Advisor
- 推奨設定をメールで通知するように設定する

<br>

## セキュリティ強化するサービス(個人のため、今回使用しない)
```
CloudTrail, Config. GuardDuty, Security Hub, WAF
```

<br>

## VPC
- 学ぶため、今回はデフォルトVPC使用しない

### VPC作成
- IPアドレス設計レシピ
```
https://dev.classmethod.jp/articles/vpc-cidr/
```
- テナンシー
```
ハードウェアを占有したいときに使用
```

<br>

### サブネット作成
- IPv4 CIDR ブロックは、VPCで設定したIPアドレスの範囲内で指定

<br>

### ルートテーブル作成
- 作成したサブネットに関連付ける
- パブリックサブネットとプライベートサブネット用のテーブルを作成

<br>

### インターネットゲートウェイ作成
- VPCにアタッチする
- ルートテーブル項目から、インターネットゲートウェイを設定