---
title: "Amazon SESにメールアドレスを登録し、CloudShellからサンドボックス解除を申請する"
emoji: "📨"
type: "tech"
topics: ["aws", "ses", "cloudshell", "awscli"]
published: true
---

## はじめに

Amazon SESで既存のメールアドレスを送信元にしたいとき、マネジメントコンソールのセットアップ画面を順に進むと、送信ドメインの検証が出てきます。送信元を1つのメールアドレスに絞るなら、SESの「ID」画面から、そのアドレスを個別に検証できます。

未検証の宛先にもメールを送るには、さらに本稼働アクセスを申請します。AWSは申請前のドメイン検証を推奨しています。ドメインを検証していない状態でセットアップ画面から申請に進めない場合は、CloudShellからAWS CLIで申請できます。サンドボックスが解除されるのは、AWSの審査で承認されたあとです。[AWS公式のセットアップ手順](https://docs.aws.amazon.com/ses/latest/dg/getting-started-sending.html) · [本稼働アクセスのリクエスト](https://docs.aws.amazon.com/ja_jp/ses/latest/dg/request-production-access.html)

![送信元のメールアドレスは確認メールで検証し、本稼働アクセスはCloudShellからAWSへ申請する](/images/ses-email-identity-production-access.png)

メールアドレスの検証とサンドボックスの状態は、どちらもAWSリージョン単位です。以下では東京リージョン（`ap-northeast-1`）を使います。アプリが別のリージョンのSESを使う場合は、コンソールの選択とコマンドの `--region` をそのリージョンにそろえます。[Amazon SESのIDの作成と検証](https://docs.aws.amazon.com/ja_jp/ses/latest/dg/creating-identities.html) · [本稼働アクセスのリクエスト](https://docs.aws.amazon.com/ja_jp/ses/latest/dg/request-production-access.html)

## 1. メールアドレスを送信元として検証する

1. Amazon SESのコンソールを開き、メール送信に使うリージョンを選びます。
2. 左メニューの「設定」から「ID（Identities）」を開き、「IDの作成」を選びます。
3. IDタイプに「Eメールアドレス」を選び、送信元にしたい既存のアドレスを入力して作成します。確認メールを受信できるアドレスを指定してください。
4. SESから届いた確認メールのリンクを開き、コンソールのID一覧でステータスが「検証済み（Verified）」になったことを確認します。

検証が済んだら、IDの詳細ページにある「テストメールを送信する」から試せます。サンドボックス内の宛先には、検証済みのアドレスかSESメールボックスシミュレーターを使います。確認メールが届かない場合は、入力したアドレスと迷惑メールフォルダを確認してください。[EメールアドレスIDの作成と検証](https://docs.aws.amazon.com/ja_jp/ses/latest/dg/creating-identities.html) · [コンソールでテストメールを送信する手順](https://docs.aws.amazon.com/ja_jp/ses/latest/dg/send-an-email-from-console.html)

## 2. CloudShellから本稼働アクセスを申請する

AWSマネジメントコンソールの上部からCloudShellを開きます。AWS CLIはインストール済みで、コンソールにサインインしたときの認証情報が引き継がれます。CloudShellを利用できる権限に加えて、申請には `ses:PutAccountDetails`、審査状況の確認には `ses:GetAccount` が必要です。[AWS CloudShellでのCLIの使用](https://docs.aws.amazon.com/ja_jp/cloudshell/latest/userguide/working-with-aws-cli.html) · [SES v2のIAMアクション](https://docs.aws.amazon.com/service-authorization/latest/reference/list_sesv2.html)

次は、パスワードリセットのようなトランザクションメールを送る場合の例です。`https://example.com` と `ses-ops@example.com` は、自分のWebサイトURLと、AWSからの連絡を受け取れるメールアドレスに置き換えます。メールの大半がニュースレターなどの販促メールなら、`--mail-type` には `MARKETING` を指定します。`JA` はAWSからの連絡を日本語で受け取る設定です。[`put-account-details` のリファレンス](https://docs.aws.amazon.com/cli/latest/reference/sesv2/put-account-details.html)

```bash
aws sesv2 put-account-details \
  --region ap-northeast-1 \
  --production-access-enabled \
  --mail-type TRANSACTIONAL \
  --website-url 'https://example.com' \
  --additional-contact-email-addresses 'ses-ops@example.com' \
  --contact-language JA
```

このコマンドは正常終了時も出力がありません。申請後は次の手順で審査状況を確認します。[AWS公式のCLIでの申請手順](https://docs.aws.amazon.com/ses/latest/dg/getting-started-sending.html)

### 申請に使うWebサイトに会社の所在地は必要？

`--website-url` には、申請するサービスや事業の実態と、どんなメールが送られるかをAWSが把握できるWebサイトを指定します。たとえば、会員サービスのパスワードリセット通知を送るなら、会員サービスの公開ページが用途を説明しやすいURLです。AWSの公開手順では、会社所在地の掲載は必須項目として挙げられていません。法人で申請する場合、所在地を掲載した会社概要ページは運営元を説明する補足になります。[本稼働アクセス申請の入力項目](https://docs.aws.amazon.com/ja_jp/ses/latest/dg/request-production-access.html)

AWSの申請手順では、メールの送信を希望した人だけを対象にすることと、バウンス（配信不能）や苦情通知を処理する手順が求められます。申請前に、誰にどんなきっかけで送るかと、配信不能や苦情が発生した宛先をどう扱うかを説明できるようにしておくと、追加質問にも回答しやすくなります。[本稼働アクセスのリクエスト](https://docs.aws.amazon.com/ja_jp/ses/latest/dg/request-production-access.html)

## 3. 審査状況とサポートケースを確認する

申請したリージョンに対して `get-account` を実行し、本稼働アクセスの状態と審査情報を表示します。

```bash
aws sesv2 get-account \
  --region ap-northeast-1 \
  --query '{ProductionAccessEnabled: ProductionAccessEnabled, ReviewStatus: Details.ReviewDetails.Status, CaseId: Details.ReviewDetails.CaseId}' \
  --output json
```

| 表示 | 確認すること |
| --- | --- |
| `ReviewStatus` が `PENDING` | AWSで審査中です。AWSからの連絡を確認します。 |
| `ReviewStatus` が `GRANTED` かつ `ProductionAccessEnabled` が `true` | 対象リージョンで本稼働アクセスが有効です。 |
| `ReviewStatus` が `DENIED` | 申請が承認されなかった状態です。AWSから届いた案内を確認します。 |
| `ReviewStatus` が `FAILED` | AWS側のエラーで申請が受理されなかった状態です。再申請できます。 |

申請にAWS Supportのケースが紐づくと、`CaseId` にケースIDが表示されます。`CaseId` が `null` の場合は、`ReviewStatus` とAWSからの連絡を確認します。ケースで追加の説明を求められた場合は、AWS Support Centerで該当ケースを開いて回答します。[`get-account` のリファレンス](https://docs.aws.amazon.com/cli/latest/reference/sesv2/get-account.html) · [AWS Supportのケース管理](https://docs.aws.amazon.com/ja_jp/awssupport/latest/user/case-management.html)

## おわりに

既存のメールアドレスから送信するなら、SESの「ID」画面でアドレスを検証します。未検証の宛先にも送る段階でCloudShellから本稼働アクセスを申請し、送信に使うリージョンで `ProductionAccessEnabled` が `true` になったことを確認してください。本稼働アクセスが有効になったあとも、送信元には検証済みのIDを使います。[本稼働アクセスのリクエスト](https://docs.aws.amazon.com/ja_jp/ses/latest/dg/request-production-access.html)
