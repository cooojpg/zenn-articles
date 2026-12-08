---
title: "Amazon SESにメールアドレスを登録し、CloudShellからサンドボックス解除を申請する"
emoji: "📨"
type: "tech"
topics: ["aws", "ses", "cloudshell", "awscli"]
published: true
---

## はじめに

Amazon SESで、すでに持っているメールアドレスからメールを送りたい。そんなときは、SESの「ID」画面から送信元のアドレスを1つずつ登録できます。

最初は「サンドボックス」という状態で、メールを送れる宛先が限られています。検証していない宛先にも送りたいときは、AWSに解除を申請します。私もこの手順でAWS CLIから申請し、承認後にSESを使えるようになりました。[AWS公式のサンドボックス解除手順](https://docs.aws.amazon.com/ja_jp/ses/latest/dg/request-production-access.html)

![送信元のメールアドレスは確認メールで検証し、本稼働アクセスはCloudShellからAWSへ申請する](/images/ses-email-identity-production-access.png)

この記事では東京リージョン（`ap-northeast-1`）を使います。別のリージョンでメールを送る場合は、SESの画面とコマンドの `--region` を、実際に使うリージョンにそろえてください。

## 1. 送信元のメールアドレスを登録する

1. Amazon SESを開き、左メニューの「設定」から「ID（Identities）」→「IDの作成」と進みます。
2. 「Eメールアドレス」を選び、送信元にしたいアドレスを入力します。確認メールを受け取れるアドレスを使ってください。
3. SESから届いたメールのリンクを開きます。ID一覧で「検証済み（Verified）」になれば登録完了です。確認メールが見つからなければ、迷惑メールフォルダも見てみてください。[AWS公式の登録手順](https://docs.aws.amazon.com/ja_jp/ses/latest/dg/creating-identities.html)

登録できたら、IDの詳細画面にある「テストメールを送信する」から試せます。サンドボックスでも、自分の検証済みアドレスや、SESが用意しているテスト用の宛先には送れます。[テストメールの送り方](https://docs.aws.amazon.com/ja_jp/ses/latest/dg/send-an-email-from-console.html)

## 2. CloudShellからサンドボックス解除を申請する

AWSでは、解除の申し込みを「本稼働アクセスのリクエスト」と呼びます。AWSは先にドメインを検証する方法を勧めています。セットアップ画面でドメインの検証を求められて申請に進めないときは、CloudShellから申請できます。[AWS公式の申請手順](https://docs.aws.amazon.com/ja_jp/ses/latest/dg/request-production-access.html)

AWSの画面上部からCloudShellを開きます。AWS CLIは最初から入っていて、AWSにログインしたときの権限でそのまま使えます。[CloudShellの使い方](https://docs.aws.amazon.com/ja_jp/cloudshell/latest/userguide/working-with-aws-cli.html)

下の例では、パスワード再設定などの通知を送る想定で `TRANSACTIONAL` を選んでいます。メルマガなどの案内が中心なら `MARKETING` を使います。`https://example.com` は申請に使うWebサイトのURLに、`ses-ops@example.com` はAWSからの連絡を受け取れるアドレスに置き換えてください。`JA` を選ぶとAWSからの連絡が日本語になります。[申請コマンドの詳細](https://docs.aws.amazon.com/cli/latest/reference/sesv2/put-account-details.html)

```bash
aws sesv2 put-account-details \
  --region ap-northeast-1 \
  --production-access-enabled \
  --mail-type TRANSACTIONAL \
  --website-url 'https://example.com' \
  --additional-contact-email-addresses 'ses-ops@example.com' \
  --contact-language JA
```

エラーが出ずにコマンドが終われば、申請は送れています。成功してもメッセージは表示されません。権限エラーが出る場合は、申請に `ses:PutAccountDetails`、あとの審査確認に `ses:GetAccount` があるか確認してください。[AWS公式のCLI手順](https://docs.aws.amazon.com/ses/latest/dg/getting-started-sending.html) · [SESの権限一覧](https://docs.aws.amazon.com/service-authorization/latest/reference/list_sesv2.html)

### どのWebサイトを申請に使う？

会社として申請するなら、会社名や所在地が分かるWebサイトを `--website-url` に入れると伝わりやすいです。たとえば、会社概要とサービス紹介が載っている自社サイトです。AWSはこのURLを、どんなメールを送る予定か知るために使います。[AWS公式の申請項目](https://docs.aws.amazon.com/ja_jp/ses/latest/dg/request-production-access.html)

メールは受け取りを希望した人にだけ送ります。メールが届かなかったり、苦情が来たりしたときにどう対応するかも決めておくと、AWSから質問が来たときに答えやすいです。

## 3. 審査状況とサポートケースを確認する

AWSの審査で承認されると、サンドボックスが解除されます。進み具合は、申請したのと同じリージョンで次のコマンドを実行すると分かります。

```bash
aws sesv2 get-account \
  --region ap-northeast-1 \
  --query '{ProductionAccessEnabled: ProductionAccessEnabled, ReviewStatus: Details.ReviewDetails.Status, CaseId: Details.ReviewDetails.CaseId}' \
  --output json
```

| `ReviewStatus` の表示 | 意味 |
| --- | --- |
| `PENDING` | 審査中です。AWSからの連絡を待ちます。 |
| `GRANTED` | 承認されました。 |
| `DENIED` | 申請が通りませんでした。AWSから届いた案内を確認します。 |
| `FAILED` | AWS側のエラーで申請できませんでした。もう一度申請できます。 |

`ProductionAccessEnabled` が `true` なら、申請したリージョンで解除できています。

`CaseId` に番号が出たら、AWS Support Centerでそのケースを開けます。AWSから質問が来たら、そこで回答します。`CaseId` が `null` なら、`ReviewStatus` やAWSからの連絡を確認してください。[確認コマンドの詳細](https://docs.aws.amazon.com/cli/latest/reference/sesv2/get-account.html) · [AWS Supportのケースの見方](https://docs.aws.amazon.com/ja_jp/awssupport/latest/user/case-management.html)

## おわりに

まずは送信元のアドレスを登録して、自分宛てに1通送ってみると分かりやすいです。まだ検証していない宛先にも送りたいときは、CloudShellから解除を申請します。解除できたら、引き続き登録済みのアドレスを送信元に使えます。
