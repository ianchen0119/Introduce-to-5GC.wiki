
在先前的文章有稍微介紹過常見的 DevOps Tools，而本篇文章筆者會分享幫 free5GC 開源專案加入 CI pipeline 的實作！

## 進入正題

### 設計選擇

已知的 CI/CD Tools 大概有：Circle CI、Jenkins、Drone CI、GitLab CI 以及 GitHub Actions，我想，每有哪一個 solution 一定是最好的，只有最合適當的！
而我們的需求有：
- 能與 GitHub 整合
- 要有較高的執行權限（因為 UPF 會需要跑 Linux Kernel Module）

原先我們是考慮以自建 Drone CI 去整合目前的專案，但偶然我有看到了兩個很有趣的東西：
- GitHub Actions 提供 Self-hosted runner
- [Act](https://github.com/nektos/act) - Run your GitHub Actions locally 🚀

前者幫我解決了 Linux kernel module 沒辦法 inject 到 GitHub-hosted runner 的問題，而後者可以讓我在本地開發與測試 workflow，這樣可以提高 CI pipeline 的開發效率。

### 專案介紹