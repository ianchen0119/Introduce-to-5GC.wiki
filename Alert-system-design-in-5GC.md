在我們搜尋 5G 核心網路的時候，時常會看到以下關鍵字：
- NFV - Network Functions Virtualization
- SDN - Software Defined Networking
- Cloud Native

其實這些技術不僅是應用在核心網路，只要是任何大型的網路服務系統，那麼它們的 system design 也都跟這些技術脫不了關係。

## 雲原生的系統監控
當我們將 Network Function 虛擬化跳脫專用硬體的限制後，我們可以讓核心網路運作在筆電、桌機、工作站，或是電腦中的 Container、公有雲、私有雲等等。
讓核心網路運作在公有雲或是私有雲平台其實也就實踐了 Cloud Native 的設計概念：
> 雲端原生架構和技術是設計、建構和操作工作負載的方法，這些工作負載是在雲端中建置，並充分利用雲端運算模型。

對於一個 Cloud Native 應用來說，如何搜集運作在不同節點上的系統資訊、錯誤偵測與告警系統的建置就會是一個挑戰。幸運的是，CNCF（Cloud Native Computing Foundation）啟動了孵化器的計畫，在 CNCF 孵化器下也產出了很多知名的專案，如：Argo、Helm、Prometheus... 等等，本章的重點就會圍繞在 Prometheus 以及 Grafana 的介紹。

### Prometheus

![image](https://user-images.githubusercontent.com/42661015/179158260-b9376faa-7bb9-43ce-b8cc-26efa585ae05.png)

只要點開 prometheus 的官網就可以看到一句大大的標語：
> Power your metrics and alerting with the leading
open-source monitoring solution.

這段標語清楚的告訴我們 prometheus 是一個開源的 monitoring solution。
此外，prometheus 不止作為一個監控系統，它還是一個時序性的資料庫：
- 它能夠儲存多個 dimension 的資料
- 支援 long-term storage
- 強大的查詢功能（使用 PromQL 查詢特定的資料）
- 使用 pulling 的方式向 application 蒐集資訊
- 提供多種圖形和儀表板
- 超容易設定