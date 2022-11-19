
![](https://user-images.githubusercontent.com/42661015/176919038-2b7fc344-203f-4abb-a0c2-7fea088defd2.png)

> **[INFO]**
> 
> 本系列文為 IThome 鐵人賽第十三屆參賽作品：[5G 核心網路與雲原生開發之亂彈阿翔 系列文](https://ithelp.ithome.com.tw/users/20110850/ironman/4961)的初稿。

本系列文介紹 5G 核心網路的概念與實作：
- 從認識 5G 系統概觀到原始程式碼探討
  - 讀規格書讓人想睡覺？沒關係，這邊有懶人包讓你看！
  - 使用世界第一套開源核心網路專案 free5GC 探討實作細節
- 學習網路基礎、認識林姓商人的作業系統如何處理網路封包
  - Kernel & User space 上分別有什麼作法？效能瓶頸在哪裡？
  - 除了使用 Container，還有什麼方法可以隔絕 Process 之間的網路資源
- 了解為什麼各大 CSP（Cloud Service Provider）都想參與核心網路專案的開發/整合
  - 學習使用 docker 將核心網路專案容器化
  - 使用 docker-compose 管理 Network Functions
  - 容器化之後：認識 CNCF 產出的優秀專案（Kubernetes、Prometheus、Helm），將核心網路專案轉型為 Cloud-Native 應用
  - DevOps 與 GitOps 是什麼？怎麼做？

## 寫在開始之前

### 為什麼選擇 5G 核心網路作為主題？
`微服務架構`、`雲原生應用`、`持續整合與持續交付`這幾個名詞在這幾年充滿了整個軟體開發領域，對於像我這樣沒有經驗的軟體開發者來說，要從頭：
- 規劃一個具規模性的網路服務
- 以微服務架構的精神進行系統架構的設計
- 實作它並且保證服務的可靠性、可維護性、可觀察性與可用性
- 設計與實作可靠的持續整合與交付方案
- 將服務部署至公有雲/私有雲

...並非不可能！
但是一個人要做到這麼多事需要耗費非常多的時間。對於我來說，快速掌握這些技術的方式是：
- 站在巨人的角度看世界
- 模仿
- 發想與實踐

於是我決定結合自己本身的研究領域（核心網路）與想要學習的技術（DevOps），大量的閱讀前輩的文章與嘗試，最後就意外的產生這個系列文了。

### 特別感謝
在去年寫完兩個系列的挑戰賽後，我以為就讀碩士期間是不可能再參與 IT 邦幫忙鐵人賽了，這次還能順利參賽需要感謝兩個人：
- 一個是我的指導老師**陳志成**教授，非常感謝老師同意我使用實驗室的開放原始碼專案參賽，相信藉由這次參賽，我能夠讓自己以及讀者群更了解核心網路的運作原理。
- 同樣感謝我的女朋友支持我再度參賽，因為寫稿、內容編排調整花費的都是原本可以用來約會相處的時間，感恩女朋友、讚嘆女朋友！

### 相關資源
- [3GPP 會議報告](https://std-share.itri.org.tw/report/?p=1)
  - 工研院資訊與通訊研究所參與 3GPP 會議的會議紀錄，如果想關注最新的發展，可以閱讀這些會議報告。
- [ONF - SD Core](https://docs.sd-core.opennetworking.org/master/index.html)
  - ONF 的核心網路，文件整合的很清楚。 
- [Awesome5G](https://github.com/calee0219/awesome-5g)
  - 一個包含 5G 專案、學習資源連結的列表
- [TelecomHall Forum](https://www.telecomhall.net/)


## 目錄

### Basics
繁體中文社群幾乎沒有介紹核心網路的文章（即使有也很破碎），導致對核網有興趣的人很難入門（會不知道該怎麼看規格書、該看哪一本規格書），本系列文的基礎章節會以 TS 23.501 與 TS 23.502 這兩份規格書為主軸，介紹 5G 核心網路的核心概念。

- [核心網路的演進](https://github.com/ianchen0119/Introduce-to-5GC/wiki/%E6%A0%B8%E5%BF%83%E7%B6%B2%E8%B7%AF%E7%9A%84%E6%BC%94%E9%80%B2)
- [什麼是 5G NR？](#)
- [Network Functions Overview](https://github.com/ianchen0119/Introduce-to-5GC/wiki/Network-Functions)
- [Network Slicing](https://github.com/ianchen0119/Introduce-to-5GC/wiki/Network-Slicing)
- [SBI 介紹](https://github.com/ianchen0119/Introduce-to-5GC/wiki/Service-Based-Interface)
- [OpenAPI](https://github.com/ianchen0119/Introduce-to-5GC/wiki/OpenAPI)
- [常見符號](https://github.com/ianchen0119/Introduce-to-5GC/wiki/%E5%B8%B8%E8%A6%8B%E7%AC%A6%E8%99%9F)
- [CM & RM](https://github.com/ianchen0119/Introduce-to-5GC/wiki/CM-&-RM)
- [5GMM and Related procedures](https://github.com/ianchen0119/Introduce-to-5GC/wiki/5GMM-Procedures)
- [PDU Session](https://github.com/ianchen0119/Introduce-to-5GC/wiki/PDU-Session)
- [5G Policies](https://github.com/ianchen0119/Introduce-to-5GC/wiki/5G-Policies)
- [5G Authentication](https://github.com/ianchen0119/Introduce-to-5GC/wiki/5G-authentication)
- [5G QoS](https://github.com/ianchen0119/Introduce-to-5GC/wiki/5g-QoS)
- [Token Bucket](https://github.com/ianchen0119/Introduce-to-5GC/wiki/token-bucket)
- [Policy and Charging Control](https://github.com/ianchen0119/Introduce-to-5GC/wiki/Policy-and-Charging-Control)

- UE
 <!-- https://www.techplayon.com/5g-nr-rrc-timers-counters-and-constants/></-->

### Protocols

介紹完核網的基本概念後，會探討除了 SBI 以外的幾個 Interface 分別使用哪些網路協定溝通，從 high layer 到 low layer 介紹每一層的工作與特性。

- [NGAP](https://github.com/ianchen0119/Introduce-to-5GC/wiki/NGAP)
- [PFCP](https://github.com/ianchen0119/Introduce-to-5GC/wiki/PFCP)
- GTP-U
- [TCP & UDP](https://github.com/ianchen0119/Introduce-to-5GC/wiki/TCP-&-UDP)
- [SCTP](https://github.com/ianchen0119/Introduce-to-5GC/wiki/SCTP)
- MPTCP
- [Data Link Layer in 5G NR](https://github.com/ianchen0119/Introduce-to-5GC/wiki/Data-Link-Layer-in-5G-NR)

### Procedures
在核心網路的世界中，每秒都會有大量的流程觸發，如果你嘗試閱讀 3GPP TS 23.502 也會發現它提到了許多讓人頭昏眼花的流程。考慮到系列文的可讀性，筆者會挑選幾個最常見的流程來介紹整個系統的運作，並且選擇最基本的**註冊流程**詳細說明，幫助大家理解規格書上的內容。

- [常見流程](https://github.com/ianchen0119/Introduce-to-5GC/wiki/Common-procedures-in-5G)
- [General Registration](https://github.com/ianchen0119/Introduce-to-5GC/wiki/General-Registration)
- [Registration with AMF re-allocation](https://github.com/ianchen0119/Introduce-to-5GC/wiki/Registration-with-AMF-re-allocation)


### Advanced Topics

結束前兩章後，讀者們應該對核心網路有了基礎的認知，接下來就會進入進階篇章，分析專案原始碼與嘗試其他 DevOps tool 的整合。

- [安裝 free5GC 也能學習網路概念！](https://github.com/ianchen0119/Introduce-to-5GC/wiki/%E5%AE%89%E8%A3%9D-free5GC-%E4%B9%9F%E8%83%BD%E5%AD%B8%E7%BF%92%E7%B6%B2%E8%B7%AF%E6%A6%82%E5%BF%B5%EF%BC%81)
- [學習 Linux Kernel Network NS (namespace)](https://github.com/ianchen0119/Introduce-to-5GC/wiki/%E5%AD%B8%E7%BF%92-Linux-Kernel-Network-NS-(namespace))
- [5G NF 通用架構](https://github.com/ianchen0119/Introduce-to-5GC/wiki/5G-NF-%E9%80%9A%E7%94%A8%E8%BB%9F%E9%AB%94%E6%9E%B6%E6%A7%8B)
- [GO-UPF 原始程式碼解說](https://github.com/ianchen0119/Introduce-to-5GC/wiki/%5BTrace-Code%5D-Go-UPF)
- [Linux Networking](https://github.com/ianchen0119/Introduce-to-5GC/wiki/Linux-Networking)
- [Linux 封包處理流程](https://github.com/ianchen0119/Introduce-to-5GC/wiki/Linux-TCP-IP-Stack)
- [Linux Network Device Driver](https://github.com/ianchen0119/Introduce-to-5GC/wiki/Linux-Network-Device-Driver)
- [gtp5g 原始程式碼解說](https://github.com/ianchen0119/Introduce-to-5GC/wiki/%5BTrace-Code%5D-gtp5g)
- [5G 核心網路與 DevOps](https://github.com/ianchen0119/Introduce-to-5GC/wiki/DevOps-in-5GC)
- [使用 Docker 建構容器](https://github.com/ianchen0119/Introduce-to-5GC/wiki/%E4%BD%BF%E7%94%A8-Docker-%E5%BB%BA%E6%A7%8B%E5%AE%B9%E5%99%A8)
- [Docker Network 介紹](https://github.com/ianchen0119/Introduce-to-5GC/wiki/Docker-network-%E4%BB%8B%E7%B4%B9)
- [使用 free5GC-compose 進行測試](https://github.com/ianchen0119/Introduce-to-5GC/wiki/free5gc-compose)
- [使用 free5gc-compose 模擬 ULCL 拓墣](https://github.com/ianchen0119/Introduce-to-5GC/wiki/ULCL-%E5%AF%A6%E4%BD%9C)
- [使用 Prometheus 結合 free5GC 實作告警系統](https://github.com/ianchen0119/Introduce-to-5GC/wiki/Alert-system-design-in-5GC)
- [為什麼需要 Kubernetes？](https://github.com/ianchen0119/Introduce-to-5GC/wiki/%E7%82%BA%E4%BB%80%E9%BA%BC%E9%9C%80%E8%A6%81-Kubernetes%EF%BC%9F)
- [什麼是 Kubernetes？](https://github.com/ianchen0119/Introduce-to-5GC/wiki/%E4%BB%80%E9%BA%BC%E6%98%AF-Kubernetes%EF%BC%9F)
- [使用 Helm 管理 Kubernetes 資源](https://github.com/ianchen0119/Introduce-to-5GC/wiki/%E4%BD%BF%E7%94%A8-Helm-%E7%AE%A1%E7%90%86-Kubernetes-%E8%B3%87%E6%BA%90)
- [淺談 Infrastructure as Code](https://github.com/ianchen0119/Introduce-to-5GC/wiki/%E6%B7%BA%E8%AB%87-Infrastructure-as-Code)
- [為 free5GC 導入 CI workflow](https://github.com/ianchen0119/Introduce-to-5GC/wiki/CI-CD-Pipeline)
- [設計模式與重構](https://github.com/ianchen0119/Introduce-to-5GC/wiki/%E8%A8%AD%E8%A8%88%E6%A8%A1%E5%BC%8F%E8%88%87%E9%87%8D%E6%A7%8B)
- [軟體設計雜談](https://github.com/ianchen0119/Introduce-to-5GC/wiki/%E8%BB%9F%E9%AB%94%E8%A8%AD%E8%A8%88%E9%9B%9C%E8%AB%87)
## 關於作者

<img src="https://user-images.githubusercontent.com/42661015/183124128-e20bb4b4-5de9-4a23-9f35-15f05d343e6d.jpeg" width=500 />

- [AwesomeCS](https://www.facebook.com/AwesomeCS-100681602024246/)
- Google DSC Lead @NCTU 2021
- 技術文章寫手：
  - [[獲鐵人賽佳作肯定]微自幹的作業系統輕旅行](https://github.com/ianchen0119/AwesomeCS/wiki)
  - [Deno 入門指南](https://ianchen0119.gitbook.io/deno/)
- COSCUP 2021 IT Team lead
- 曾在 SITCON、COSCUP、GDG DevFest、六角學院 擔任講者
- 菜鳥軟體工程師

文章相關問題或勘誤歡迎留言或是發信到我的信箱: `ychen.desl@gmail.com`。