IaC（Infrastructure as Code）是近年來很夯的技術名詞之一，它的概念是為了更好的整合維運以及開發，舉例來說：
在 IaC 出現之前，當 Developer 交付新的程式碼後或是我們需要針對不同的需求、客戶來部署一個新的服務，可能會需要一個全新的環境部署這個服務，假設這個服務是部署在 GCP 好了，那麼開發者或是維運者至少需要手動的進行以下步驟：
- 設定 VM 的網路環境（CIDR、Gateway、Firewall...）
- 為它建立新的 VM Instance
- 建立 Instance 的存取方法

而 IaC 正式為了解決大量人工部署所提出的概念。

## Terraform 介紹

![image](https://user-images.githubusercontent.com/42661015/184100142-821a6b0e-62b5-45ff-b7e9-3decc0e684ad.png)

Terraform 是由 HashiCorp 推出的開源專案，它是一個 IaC 的解決方案（有廣大的社群資源和討論熱度，不怕出問題時求助無門），透過撰寫 terraform 的組態檔案，讓我們可以用寫程式的方式去部署我們的 infrastructure。

### Terraform 的支援度

Terraform 支援多個熱門的雲端平台（至少 AWS、GCP 以及 Azure 都支援），換句話說，只要我們在本地的電腦設定好雲端平台對應的存取工具（以 AWS 來說就是 `aws-cli`），我們就能使用 Terraform 管理 infrastructure。

### IaC 的優勢
Iac 的好處不單單只是避免工人智慧，使用程式碼管理、更新 infra 的最大好處就是我們能對它做版本控制，舉裡來說：在私有的 Terraform 專案上使用 Git 進行版本控制後，我們想要 review 最近 infrastructure 的改變，或是想退回更動之前都非常容易。

## 進入正題：如何使用 Terraform？
在學習 Terraform 之前，我們需要釐清一些觀念：
- Terraform 使用的程式語言為 HCL（HashiCorp Configuration Language），它是一個用於描述架構的組態語言。
- 使用 Terraform 部署與管理 infra，可以分成幾個階段：
  - 描述專案中的 infrastructure
  - 為 infrastructure 撰寫 HCL
  - 安裝 infrastructure 所需要的 Terraform 插件（plugins）
  - 預覽 Terraform 將對現有的 infra 帶來什麼改變
  - 套用這些更動

有了這些基本觀念後，我們就可以更近一步認識 Terraform 啦！

### 安裝 Terraform

HashiCorp 的[官方網站](https://learn.hashicorp.com/tutorials/terraform/install-cli)上有各個平台的安裝方式，以個人常用的 Mac 來說，我們可以使用 `brew` 來安裝 Terraform：
```
$ brew tap hashicorp/tap
$ brew install hashicorp/tap/terraform
```

執行完上述命令後，在終端機輸入 `terraform` 就能看到以下訊息：

![image](https://user-images.githubusercontent.com/42661015/184102459-e655bd1f-cb7b-4463-921e-df110d006f89.png)

如果相關訊息有正常顯示，那麼就代表 terraform 已經順利的安裝在你的個人環境上囉。

> 補充：啟用自動補齊
> Terraform 支援命令的自動補齊，使用者可以在終端機輸入以下命令啟用它：
> ```
> $ terraform -install-autocomplete
> ```

### 建置 Terraform 專案