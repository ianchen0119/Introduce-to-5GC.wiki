
![](https://user-images.githubusercontent.com/42661015/176919038-2b7fc344-203f-4abb-a0c2-7fea088defd2.png)

> **[INFO]**
> 
> 本系列文為 IThome 鐵人賽第十三屆參賽作品：[5G 核心網路與雲原生開發之亂彈阿翔 系列文](https://ithelp.ithome.com.tw/users/20110850/ironman/4961)的初稿。

本系列文介紹 5GS 的概念與部分實作，核心網路的實作部分使用開放原始程式碼專案 free5GC 結合 container 技術進行解說。
本系列文預計探討以下主題：
- Network Function Introduction
- Service Based Interface
- 5G Model (OpenAPI)
- Common Identifier in 5GS
- State Management in 5GS (Registration, Connection and Mobility)
- Common Procedures
- 5G Authentication
- Network Protocols
- PDU Session
- QoS Control
- Policy and Charging Control
- Network Slicing
- 5GC Development
- 5GC Network Internals & Operations
- Cloud-native with 5GC

## 寫在開始之前
在去年寫完兩個系列的挑戰賽後，我以為就讀碩士期間是不可能再參與 IT 邦幫忙鐵人賽了，這次還能順利參賽需要感謝兩個人：
- 一個是我的指導老師**陳志成**教授，非常感謝老師同意我使用實驗室的開放原始碼專案參賽，相信夠過這次參賽我能夠讓自己以及更多人都更了解核心網路到底是如何運作的！
- 同樣感謝我的女朋友支持我再度參賽，因為寫稿、內容編排調整花費的都是原本可以用來約會相處的時間，感恩女朋友、讚嘆女朋友！

## 相關論文
- [Paper List](https://github.com/ianchen0119/Introduce-to-5GC/wiki/%E7%9B%B8%E9%97%9C%E8%AB%96%E6%96%87)

## 相關資源
- [3GPP 會議報告](https://std-share.itri.org.tw/report/?p=1)
  - 工研院資訊與通訊研究所參與 3GPP 會議的會議紀錄，如果想關注最新的發展，可以閱讀這些會議報告。
- [ONF - SD Core](https://docs.sd-core.opennetworking.org/master/index.html)
- [Awesome5G](https://github.com/calee0219/awesome-5g)
- [TelecomHall Forum](https://www.telecomhall.net/)

## 目錄

### Basics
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

### Protocol
#### Application Layer
- [NGAP](https://github.com/ianchen0119/Introduce-to-5GC/wiki/NGAP)
- [PFCP](https://github.com/ianchen0119/Introduce-to-5GC/wiki/PFCP)
- GTP-U
#### Transport Layer
- [TCP & UDP](https://github.com/ianchen0119/Introduce-to-5GC/wiki/TCP-&-UDP)
- [SCTP](https://github.com/ianchen0119/Introduce-to-5GC/wiki/SCTP)
- MPTCP

#### Data Link Layer
- [Data Link Layer in 5G NR](https://github.com/ianchen0119/Introduce-to-5GC/wiki/Data-Link-Layer-in-5G-NR)

### Procedures
- [常見流程](https://github.com/ianchen0119/Introduce-to-5GC/wiki/Common-procedures-in-5G)
- [General Registration](https://github.com/ianchen0119/Introduce-to-5GC/wiki/General-Registration)
- [Registration with AMF re-allocation](https://github.com/ianchen0119/Introduce-to-5GC/wiki/Registration-with-AMF-re-allocation)


### Advanced Topics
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