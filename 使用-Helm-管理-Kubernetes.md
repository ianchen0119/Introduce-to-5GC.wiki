如果讀者有使用 Kubernetes 部署服務的經驗，那麼或多或少都會遇到一個問題：當 Service 增長到一定數量，管理與部署 Kubernetes 的資源會變得很麻煩。
舉例來說：
- 如果要部署多個 Pod，可能會需要維護 Deployment 設定檔
- 如果有流量導向的需求，可能需要維護 Service 設定檔