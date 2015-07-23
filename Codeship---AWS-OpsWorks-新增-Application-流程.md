_簡報： https://speakerdeck.com/neson/automated-deploy-flow-with-codeship-and-opsworks-and-hubot_

此法目前支援：Rails 4.x.x 的部署。

---

## 1. 在 OpsWorks 上建立新的 App

來到 [AWS OpsWorks Console](https://console.aws.amazon.com/opsworks)，選擇 Stack，點選 「Apps」→「+ App」。

填寫 **Settings**、**Data Sources**、**Environment Variables**、**Add Domains**。

> 「Name」欄位因為會作為 App 的放置目錄，為了未來指令好打，可以盡量使用短名或簡寫，待第一次部署完成後再改成原名即可。

**Application Source** 會是未來自動設定，選擇「Other」即可。

**SSL Settings** 的部分，如果已經在 ELB 設置了 SSL，就設為關閉。

儲存後，點進新建立的 App，可以找到該 App 的 **OpsWorks ID**，會是一串 36 碼的 UUID，記錄下來以備使用。

## 2. 建立 Database

_(如果需要)_

使用 PostgreSQL 的話，可以用 `psql -h hostname -U username` 指令連線到 database，再下 SQL 指令 `CREATE DATABASE db_name;` 建立資料庫。

## 3. 設定 Codeship CD

_使用的 deploy script: https://gist.github.com/Neson/77729219e4232f55c85d_

在 [Codeship](https://codeship.com) 上建立一個新的 Project，或是編輯現有 Project。

首先設定環境變數，參照 [script 的說明](https://gist.github.com/Neson/77729219e4232f55c85d)，一共需要設定：

- `AWS_ACCESS_KEY_ID` - AWS API 的 access key，需要在 AWS 設定 [IAM](http://aws.amazon.com/iam/) 後取得。此 User 需要有 該 OpsWorks Stack 的 Deploy 權限，以及管理一個 S3 Bucket 的 Policy (用來上傳 build 好的 source code，如[範本](#aws-s3-policy))。
- `AWS_SECRET_ACCESS_KEY` - AWS API 的 secret access key，需要在 AWS 設定 [IAM](http://aws.amazon.com/iam/) 後取得。
- `APP_NAME` - App 的名稱，可以隨意取個獨一無二的。
- `S3_BUCKET` - 用來上傳放置 build 好的 source code 的 AWS S3 Bucket 名稱。
- `OPS_STACK_ID` - Deploy 目標的 AWS OpsWorks Stack ID，可以在 [AWS OpsWorks Console](https://console.aws.amazon.com/opsworks) 的 Stack 頁面中找到。
- `OPS_APP_ID` - Deploy 目標的 AWS OpsWorks App ID，剛剛在建立新 App 時記下來的。或可以在 [AWS OpsWorks Console](https://console.aws.amazon.com/opsworks) 的 Stack 頁面中找到。
- `NOTIFICATION_WEBHOOK_URL` - 選用，可以在每次啟動 Deploy 時送通知。

七個項目。

> 建議將這些環境變數設定在 Configure Environment，而不要在 deploy script 時 export，以免敏感資訊在 log 中洩露。

然後設定 Deployment，設定好來源 branch 後選擇 Custom Script，在 Deployment Commands 中輸入：

```bash
curl -L http://git.io/codeship_rails_opsdeploy | sh
```

即可。

如果需要把同一份 source deploy 到不同 branch 的話，可以在這行指令上面，另外加上 export 環境變數來指定新的 `APP_NAME` 以及 `OPS_APP_ID` 即可：

```
export APP_NAME=AppStaging
export OPS_APP_ID='xxx'
```

## 5. Push to Start Deploy and Go!

完成，日後只有新的 code push，就會自動跑 testing 和 deploy 程序立即上線新修改。

## P.S.

### 範例 source code

#### AWS S3 Policy

```json
{
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:*"
      ],
      "Resource": [
        "arn:aws:s3:::名稱/*"
      ]
    }
  ]
}
```

