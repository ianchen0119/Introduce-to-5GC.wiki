![image](https://user-images.githubusercontent.com/42661015/172035495-4cafdcd2-c92e-4db7-bdd6-e91e45e54628.png)

- 對於 Control Plane，NAS (Non-Access Stratum) 乘載了 control-plane 訊息，讓這些訊息能夠在 UE 與 EPC/5GC 之間流通。

- 而 Data Plane 使用 PDCP (Packet Data Convergence Protocol) 對 packet 進行加密與完整性保護，RLC (Radio Link Control) 提供可靠的資料傳輸、MAC 管理上行與下行的無線資源存取，PHY layer 為無線訊號的處理提供支援。

本篇文章會從上到下依序介紹 PDCP、RLC 以及 MAC 協定。

## PDCP
- PDCP 會將來自上層的資料視為 Service Data Unit，經過該協定處理並封裝後，SDU 會變成 Protocol Data Unit 向下傳遞給 RLC 層。
- PDCP 負責以下內容：
  - 封包標頭的壓縮與解壓縮
  - 資料加解密
  - 完整性保護
- PDCP 將 Protocol Data Unit 分為兩類：
  1. 帶有資料以及序列號碼的 PDCP Data PDU
  2. 帶有 PDCP Status Report 或 Header Compression Control 的 PDCP Control PDU
- 資料完整性保護只使用於 Signaling Radio Bearer (SRB)，也就是只能用於 Signaling message 的傳輸
- 標頭壓縮只適用於 Dedicated Radio Bearer (DRB)，也就是只能用於 Data Packet 的傳輸
- 利用 PDCP Data PDU 的序列號碼，可以在 PDCP 子層將下層送來的資料進行重組以確保上層資料的順序性與完整性不會出錯

## RLC
當 RLC 子層將收到來自上層提供的資料視為 SDU ，並對它進行切割與重組，處理完後會將產生的 PDU 傳遞給 MAC 子層。
- 在獲得 MAC 子層的指示後，RLC 才能將 PDU 傳遞給 MAC 子層
- 否則這些處理好的 PDU 會先存放至 RLC 的 Buffer Area
- 經過 RLC 子層處理後的 PDU 標頭也包含了序列號碼，可以幫助接收端收到資料時對封包進行重組與排序
除此之外，RLC 最重要的工作還有 ARQ (Automatic Repeat Request)。
 
### RLC Mode Types
RLC 一共有三種操作模式：
- Transport Mode
- Acknowledge Mode
- Unacknowledged Mode

> 關於這三種操作模式的細節，可以參考 TS 36.322。

#### Transport Mode
在 Transport Mode 下，RLC 不會對 SDU 進行任何處理直接轉接給 MAC 子層，這個模式是三種模式裡面最高效的做法。

#### Acknowledge Mode

#### Unacknowledged Mode


## References
- https://blog.csdn.net/dxpqxb/article/details/104169572
- https://www.2cm.com.tw/2cm/zh-tw/magazine/-Technology/A64431A9FDDC48F4AFFFC99688A8743D