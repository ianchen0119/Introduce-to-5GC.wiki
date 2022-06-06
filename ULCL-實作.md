## ULCL 介紹


## 小試身手：使用 free5gc-compose 模擬 ULCL 場景
- [Patch File](https://github.com/ianchen0119/free5gc-compose/blob/feat/ulcl/0001-update-ulcl-example-for-free5gc-v3.1.1.patch)

目前 free5GC 的官方文件對於 ULCL 的設定方式並沒有交代的非常清楚，唯一的教學影片又需要架設多台 Virtual Machine。
為了節省時間，筆者使用 free5gc-compose 去實作 ULCL，架構上會有 3 個 UPF，分別是：
- Branching UPF
- Anchor UPF - 1
- Anchor UPF - 2

Branching UPF 作為 Uplink Classifier，其餘兩個 UPF 會從 N9 Interface 接收到來自 Branching UPF 的 Uplink Data Flow。
當 Anchor UPF 收到來自 N6 的 Downlink Data 時，會透過 N9 將資料轉發給 Branching UPF，Branching UPF 會負責將這些 Downlink Data 傳送至 RAN。

## References
- [【一望5G】技术专题 | 5G极致业务体验之幕后功臣---UL CL分流方案解读](https://zhuanlan.zhihu.com/p/371312881)