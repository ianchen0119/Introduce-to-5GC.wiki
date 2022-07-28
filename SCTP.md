SCTP（Stream Control Transmission Protocol）相關的定義可以在 RFC4960 找到，SCTP 對比 TCP 協定有以下特點：
- 初始化採用 4-way handshake
- 結束時採用 3-way handshake
- 使用 chunck 傳遞資料
- Multi-homing
- Multi-streaming
- SACK（selective acknowledgement）機制
- Path MTU Discovery
- Ordered/Unordered 傳輸機制
- SCTP API

本篇文章會依據上面列出的特點一一做介紹。

## 進入正題

### SCTP association & termination

<img width="261" alt="image" src="https://user-images.githubusercontent.com/42661015/181483779-30607018-c713-436c-ab74-cb09c6103999.png">

參考上圖，SCTP 的初始化採用四向交握的設計，如此一來可以避免 TCP 容易受到服務阻斷攻擊的弱點。再來是 SCTP 使用三向交握的方式結束連線，這樣可以避免 TCP 的半關閉狀態（意即有一方已關閉連線，但是另一方仍繼續傳送資料）。

### SCTP Headers

![image](https://user-images.githubusercontent.com/42661015/181485040-5ff44b9f-1087-4a02-94d7-2ec7cebc7d19.png)

### Multi-homing

Multi-homing 的特性允許端點與端點之間的連線透過多個網路裝置進行傳遞，當一個 SCTP 連線具有多路徑時（應在 init ack 訊息中表示），SCTP 會選擇其中一個路徑做為資料傳輸的 primary path，其它的路徑作為 backup path。
SCTP 利用 heartbeat 定期檢測各個線路是否存活，當 primary path 中斷或是發生故障時，backup path 便能夠頂替上來加速故障轉移。

<img width="881" alt="image" src="https://user-images.githubusercontent.com/42661015/181486409-6d826309-f19d-4939-8faf-cec070ff9440.png">

上圖為 SCTP init ack 的訊息內容，注意紅匡處的部分，我們可以發現在訊息中帶有多個 ip 位址。

### Multi-streaming

![image](https://user-images.githubusercontent.com/42661015/181487007-b75bd2d8-76f6-406a-a4fb-076eba2d4366.png)

SCTP multi-streaming 的特性可以大大的提高傳輸速率，在端點之間建立連線時，必須先協調好串流數量，將不同類型的資料分開使用不同的串流進行傳輸。
如果有某一個資料流發生阻塞，其他的資料流也不會受到任何影像，在每一個資料流中的 data chunk 都有各自的 stream sequence number，所以每一個資料流可以分開來管理封包的重送機制。想像一下，如果 http 協定可以基於 SCTP 重新設計，那麼瀏覽網站之前瀏覽器可以讓不同的檔案透過個別的資料流傳輸，大大的降低傳輸時間。

### SACK（selective acknowledgement）機制

- 接收端會發送 sack 訊息給發送端，sack 訊息會乘載所有已經收到的 Transmission Sequence Number（TSN）。
- Cumulative TSN ack 欄位表示所有資料已經正確的在接收端重組。
- Gap block 用於表示哪些 data chunk 已經送達、哪些 data chunk 遺失了。

![image](https://user-images.githubusercontent.com/42661015/181501673-2f3b6ed6-565d-4551-a83f-7730d26a4436.png)

以上圖為例：
- TSN Ack = 29 表示截至 29 為止的 data chunk 都已經正確的被接收。
- block 1 的 start 以及 end 分別是 3 和 4，表示接收端有收到 TSN 為 32（29+3）與 33（29+4）的 data chunk。
- block 2  的 start 以及 end 都是 6，表示接收端有收到 TSN 為 35（29+6）的 data chunk。

### Path MTU Discovery

### Ordered/Unordered 傳輸機制

## References
- [SCTP 通訊協定簡介](https://applezulab.netdpi.net/network/sctp_introduction)
- [Using wireshark in LTE, and 5G networks](https://www.youtube.com/watch?v=uNmcGNzJ2xc)