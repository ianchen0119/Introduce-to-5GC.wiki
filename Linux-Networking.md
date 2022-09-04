在核心網路中的所有訊息都可以被分成兩大類：
- Data plane
- Control plane

Control plane 的部分就像是之前介紹的那樣，有各式各樣的網路協定（NAS、NGAP、PFCP、GTP-C）會在核網中被用到。
而 Data plane 不像前者有這麼多協議（只使用 GTP-U），當我們撇開那些控制訊號不看，整個核心網路其實就是一個巨大的 gateway（將通訊網路與外部網路相連），所以接觸核心網路時我們總是可以看到很多處理網路封包的相關技術，對於像筆者這樣的小白來說真的是非常頭痛。

經過了一段時間的磨練後，筆者也漸漸搞懂了一些技術與觀念，為了造福大家（避免自己忘記），本篇文章會講解一些 Linux 中常見的網路觀念或是技術：
- nic
- xdp (ebpf)
- device driver 
- networking subsystem (tc, netfilter, etc)
- kernel module
- socket

## 進入正題

![linux_net](https://user-images.githubusercontent.com/42661015/188310599-fdf9d733-4829-4dd6-87f1-3ed2bb5bce0b.png)

- nic 也就是我們常見的網卡，這邊的網卡可以是實體網卡，也可以是虛擬網卡。
- kernel module 是經過編譯的可執行檔案，我們可以使用 `insmod` 或是 `modprobe` 將模組載入到 kernel，free5gc 的 gtp5g 專案（Data plane of UPF）就屬於 kernel module。
- device driver 是硬體的驅動程式，它可以作為一個靜態檔案存在於 kernel，也可以像 kernel module 一樣，在作業系統運作時動態的載入模組。
- networking subsystem 包含常見的 tc（traffic control）和 netfilter，細節會在後面補充。
- xdp 是一項可以提高系統吞吐量的技術，細節同樣會在稍後補充。

### traffic control

Traffic control 包含了幾個重要的功能：
- SHAPING，控制輸出的傳送效率，可以用來改善 traffic burst 的問題。
- SCHEDULING，為每個 packets transmission 排程，保證某些資料流的頻寬。
- POLICING，與 shaping 類似，不過它只會在 ingress 上執行。
- DROPPING，丟棄 ingress 或是 egress 的封包。

簡單來說，tc 的這些功能是透過 filter + queuing disciplines（qdisc）組成的：

![](https://user-images.githubusercontent.com/42661015/188312367-ffaad6e9-7f1b-4476-9b3d-e36daa894e42.png)

> 圖片來源：https://www.cnblogs.com/charlieroro/p/13993695.html

上圖是一個最基本的 queuing disciplines：pfifo，我們可以看到它由多個 queue 所組成：
- queue 是有優先權之分的（排序為從左至右）
- 將封包放到 queue 的動作稱為 **enqueue**，將封包從 queue 取出為 **dequeue**。
- 永遠從優先權較高的 queue 取出封包

而 filter 則是決定哪些封包能夠被放入 queue，而 filter 有多個[種類](https://man7.org/linux/man-pages/man8/tc.8.html#filters)可供使用者挑選。

### eBPF

在談 eBPF 之前，我們需要來聊聊 BPF（Berkeley Packet Filter）這項技術，BPF 最初由 berkeley 提出，是一項用於過濾封包的機制。
雖著 Linux kernel 的演進，BPF 被採納到核心中並且逐步擴充為 eBPF（Extended BPF），成為 Linux kernel 內建的內部行為分析工具，功能包含：
- 動態追蹤
- 靜態追蹤
- 效能分析

![](https://user-images.githubusercontent.com/42661015/188312935-f8e7162e-d789-48a5-be03-9249bf29e25c.png)

> 圖片來源：https://speakerdeck.com/johnlin/ebpf-based-container-networking

### XDP

![](https://user-images.githubusercontent.com/42661015/188312961-0f199801-9e61-4209-9ff2-6bf6bbcd20fd.png)

> 圖片來源：https://sematext.com/blog/ebpf-and-xdp-for-processing-packets-at-bare-metal-speed/

XDP（eXpress Data Path）是以 eBPF 為基礎的高性能、可編程的網路路徑技術，它可以讓網路封包在不經過作業系統的 networking stack 的情況下完成封包的處理（轉發或是丟棄），它常見於：
- 建立可以抵抗 DDOS 的防火牆工具
- 平衡負載器
- 高性能路由器（也有人拿它開發 upf） 


