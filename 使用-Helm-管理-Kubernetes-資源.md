如果讀者有使用 Kubernetes 部署服務的經驗，那麼或多或少都會遇到一個問題：當 Service 增長到一定數量，管理與部署 Kubernetes 的資源會變得很麻煩。
舉例來說：
- 如果要部署多個 Pod 會需要維護 Deployment 設定檔
- 如果有流量導向的需求，需要維護 Service 設定檔
- 如果有服務對外的需求，可能還需要維護 ingress 的設定檔

因此，當服務的數量到達一定門檻，每一次的整合與部署都是一種痛！
為了解決這個問題，開源社群發起了 Helm 專案幫助使用者更加便利的管理 Kubernetes 資源。

## Helm 介紹

前面有提到，Helm 是用於管理 Kubernetes 應用程式的解決方案，從應用程式的定義、安裝到部署，甚至是升級，開發者都可以使用 Helm 做到。
> 作者的話：Helm 與 Kubernetes、Prometheus 等專案都是從 CNCF 畢業的喔！

### Helm 設計概念

對於 Helm 來說，每一個應用程式都是一個 Chart，每一個 Chart 都至少包含了：
- Kubernetes 設定檔（模板）
- Chart 的資訊（版本、解說與參數設定）

Helm 透過將 Kubernetes 設定檔模板化的方式，在部署服務時根據使用者希望套用的參數（Values）去產生並安裝 Kubernetes 資源（產出的資源可以稱為 Release）。
簡單來說，如果開發者想要部署多個變形的應用程式，那麼就只需要準備一份 Kubernetes 模板加上多個不同的參數設定（values.yaml）即可！

## 部署 free5GC
筆者用了數篇文章介紹 Kubernetes 與 Docker Container 技術，其實就是為了將 free5GC 部署至 Kubernetes 上鋪程。
本篇文章使用 [towards5gs-helm](https://github.com/Orange-OpenSource/towards5gs-helm) 專案部署 free5GC，該專案已經為我們準備好所有 NF 的 Chart，甚至
整合了 Prometheus 與 Grafana。

### 準備
要部署 free5GC 到 Kubernetes 上，你需要：
- 安裝 Kubernetes（本文使用最簡單的 minikube 進行安裝）
- 設定 CNI
- 安裝 kubectl
- 安裝 helm

## References
- [Deploying 5G core network with Free5GC, Kubernetes and Helm
](https://medium.com/rahasak/deploying-5g-core-network-with-free5gc-kubernets-and-helm-charts-29741cea3922)