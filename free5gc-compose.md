free5gc 的安裝與測試教學都可以在 [free5gc 官網](https://www.free5gc.org/installations/stage-3-free5gc-install-tw/)上取得，如果讀者希望能夠在不使用 VM 的情況下建立核網與 RAN 模擬器的測試環境，可以考慮使用 free5gc-compose 這個專案來進行實驗。

## 進入正題
free5gc-compose 是使用 docker-compose 建立的容器化應用程式，它將每一個 Network Functions 進行容器化，當我們啟動 free5gc-compose 後就可以立刻測試我們的核心網路囉！
### 安裝要求
在使用 free5gc-compose 之前，請先確保你已經在電腦上安裝以下軟體：
- GTP5G kernel module
UPF 的 Data Plane，由於 GTP5G 是 Linux kernel module，根據官網描述，建議你在 kernel 為 5.0.0-23-generic 或 5.4.0 以後的版本下安裝。
> BTW，從這個 [commit](https://github.com/free5gc/gtp5g/commit/7a6bb6ce9209e8861a6e1c8a09dd8243aec447b9) 之後的版本應該都能使 gtp5g 在 5.11 以後的 kernel 上運作。
- Docker Engine
- Docker Compose