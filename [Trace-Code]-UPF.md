UPF、AMF、SMF 是整個核心網路最為重要的 NFs，UPF 負責了所有 UE 的 Uplink & Downlink Data Packet，除了 5G 基地台傳輸效能外，UPF 的吞吐量也會影響這個 5G 網路的傳輸效率。

![image](https://user-images.githubusercontent.com/42661015/162606177-26060d87-f022-4fe6-92a1-db21135b45dc.png)

UPF 一共有 N3、N4、N6、N9 四個 Interface，它們的作用分別是：
- N3 用於建立與 RAN 之間的聯繫，任何上下行封包都會經過 N3 (Based on GTP protocol)。
- N4 用來負責與 SMF 溝通，任何與 PDU Session、QoS 有關的東西都由 SMF 建立 PFCP Procedure 告訴 UPF（N4 is Based on PFCP protocol）。
- N6 用來將封包傳送給 Public Data Network，也就是外部網路。
- N9 用於連結其他 UPF，供 [ULCL](https://www.free5gc.org/installations/stage-3-smf-config/) 的場景使用。
## Packet processing flow

任何從 UE 送來、或是要送給 UE 的資料流都會經過下面的 Packet Processing flow：

![](https://i.imgur.com/XU0jUwI.png)


- MAR: Multi-Access Rule
- FAR: Forwarding Action Rule
- PDR: Packet Detection Rule
- PDI: Packet Detection Information
- QER: QoS Enforcement Rule
- URR: Usage Reporting Rules
- SEID: Session Endpoint Identifier 
- F-SEID: Fully Qualified SEID
The SEID uniquely identifies a PFCP session at an IP address of a PFCP entity. The F-SEID is the Fully Qualified SEID and it contains the SEID and IP address.
- F-TEID: Fully Qualified TEID

簡單來說，當一個資料流進到 UPF 時，會先使用 PDR 檢查封包到底屬於哪一個 PDU Session，這時：
- 如果檢測不到，UPF 會丟棄該封包
- 如果 PDR matching 成功，這個封包會繼續被套用到 MAR、FAR（要轉發到哪裡？或是要先 Buffer 起來？）、QER（這個 Session 的 ＱoS 如何？）...

至於為什麼要有 QoS 這樣的東西出現，道理也非常簡單：就是為了**流量控制**，像是現在台灣最低的 4G 吃到飽方案已經下探到 200 左右，電信商不可能提供給 299、499 甚至是 999 月租費的用戶一樣的網路品質，這時候他們就可以透過 OAM 去設定像是 AMBR、MBR、GBR 等參數去限制每一個用戶能獲得什麼樣的連線品質囉。

## PFCP
![](https://i.imgur.com/7KDO0gC.png)

PFCP 是以 TLV 進行編碼的，主要被 5GC 以及 EPC 用來傳送 Control Plane 的訊息，相關的資訊可以在 3GPP TS 29.244 查看。
> 使用 TLV 對訊息大小的壓縮很有幫助，只要將 Protocol 定義好，我們就不需要用額外的 message 來描述資料。

![](https://i.imgur.com/Ohm9GpC.png)


- Bit 0: SEID flag
>  - if S = 0, SEID field is not present, k = 0, m = 0 and n = 5
>  - if S = 1, SEID field is present, k = 1, m = 5 and n = 13.

- Bit 1: MP (message priority)
- Bit 2 - 4: Spare part
- Bit 5 - 7: Version 

PFCP message 由一個 message header + 0 或是多個 Information Element 組合而成。
> 至於一個 PFCP message 到底會帶有多少個 IE 則取決於該訊息的用途，像是:
> - PFCP Heartbeat Request/Response
> - PFCP Association Setup Request/Response
> - PFCP Session Establishment Request/Response
> - ...
> PFCP message 有 50 多種，不同 message 需要的 IE 都寫在 Spec 上了，自己去挖寶吧!

### PFCP message 的種類
主要可分為:

1\. Node related PFCP message

![](https://i.imgur.com/qi9NX3w.png)

2\. Session related PFCP message

![](https://i.imgur.com/Co783Mu.png)

如果 MP = 1，第 16 段的 Bit 4 - 7 就會用來表示 Priority。

了解 PFCP message 的主要類別後，便可以進一步的研究所有 PFCP message:

![](https://i.imgur.com/1RgHfA2.png)

### PFCP Association

根據 TS 29.244 的定義，如果 CP Function 與 UP Function 並未建立 Association，則兩方都不應該受理未建立關係的 CP/UP 的請求。
如果要建立 N4 Association，可以由 SMF 發送 N4 Association Setup Request 給 UPF:

![](https://i.imgur.com/ZmhNhHH.png)

在建立 Association 後，N4 Association Release Request 與 N4 Association Update Request 可以由 SMF 或是 UPF 發起。
> 流程圖與相關定義在 TS 23.502 Clause 4.4.3 可以查到。

#### CP Behaviour
> 參考 TS 29.244 Clause 5.8.2。

當 Association 建立後，CP 的行為如下:
- 必須提供 UP function 任何 node related parameters, e.g. PFDs
- 必須提供 UP 一個 CP 支援的功能列表 (e.g. support of load and/or overload control)
- 發起 Heartbeat procedure
- 在 UP function 建立 PFCP sessions。
- 如果 UPF 表示它要關機了，CP 應避免建立任何新的 PFCP Session。
#### UP Behaviour
當 Association 建立後，UP 的行為如下:
- 必須向 CP function 更新其所支援的功能
- 如果 UP 與 CP 支援 load and/or overload control，必須向 CP function 更新其 load and/or overload control information。
- 必須接受來自 CP function 的 PFCP Session related messages。
- 回應 Heartbeat procedure
- 如果 UP 即將 out of service，必須告知 CP。
- 如果 CP function 支援 e UE IP Address Usage Reporting feature 且 UE 的 IP 由 UP 所分配，UP 應該向 CP 回報 t UE IP address usage information。


## 專案架構

UPF 專案主要有三個子項目：

1\. Library 
#### `/utlt`
把一些通用的 Library 存起來，像是 Message Queue 以及 Thread 、 Timer 等等，這些套件會在 UPF 處理 CP 或是 UP 時用到。

#### `/pfcp`
與 PFCP 有關的函式庫：
- convert
- message
PFCP Header，細節定義在 TS 29.244 clause 7.2。
- node
可參考 TS 29.244 Clause 3.1 以及 Clause 6.2 **PFCP Node Related Procedures**。
- path
- types
- xact
PFCP transaction

2\. Control plane `/N4`

定義了 N4 Message 的處理方式，主要包含 TS 29.244 Clause 6.3 **PFCP Session Related Procedures** 提到的 Procedure，以及 Association、HEARTBEAT 等。
以 PFCP Session Establishment Procedure 為例：
#### PFCP Session Establishment Procedure
用於設定 CP Function 與 UP Function 之間的 PFCP session 並設定 UP 的 Rule，讓 UP 知道如何處理 incoming packets。


3\. User plane `/UP`

4\. `/UPDK`
負責處理 User Plane 的 Data，會接收 N4 Handler 設置的一些 Rule (e.g. PDR, FAR) 並儲存起來。
等到 gtp5g kernel module 收到來自 N3、N6、與 N9 的 Packet 時，會協助他將這些 Rule 套用上去。

### 執行流程

UPF 使用了 Producer-Consumer 的設計模式來處理 PFCP 相關的 Control Plane message，在 UPF 啟動時會透過呼叫 `UpfInit()` 初始化：
- BufferBlock Pool
- Thread Pool
- Timer Pool
- Socket Pool
- UPF Context
- Signal Registration
- Config Handle
- Epoll
- Event Queue

我們可以發現像是 Thread、Timer、Socket 這類可重複使用的東西都會在最一開始初始化，使用 Pool 的方式管理有以下好處：
- 可以控制 Resource
- 使用完不需要銷毀，避免重複建立資源浪費效能

### PFCP Handler
當 UPF 收到 PFCP message 後，會將其處理成 event 並放到 Event Queue 上。
至於 Event Queue 的底層則是 Message Queue，以 `EventSend()` 為例：
```c=
Status EventSend(EvtQId eqId, uintptr_t eventType, int argc, ...) {
    EvtQInfo *evtq = (EvtQInfo*) eqId;
    va_list ap;
    Event event;
    uintptr_t *ptr;
    int i;

    UTLT_Assert(evtq, return STATUS_ERROR, "");
    UTLT_Assert(argc <= 8, return STATUS_ERROR, "Number of event parameters should not more than 8");
    event.type = eventType;
    event.argc = argc;

    va_start(ap, argc);
    ptr = &event.arg0;
    for (i = 0; i < argc; i++) {
        *ptr = va_arg(ap, uintptr_t);
        ptr++;
    }
    va_end(ap);

    return MQSend(evtq->mqId, (const char*) &event, sizeof(Event));
}
```
一個 Event 等於 PFCP message + Control message。
上面的動作可以視為 event 的 producer，而 `eventConsumer()` 會交給一個 User-level thread 處理：
```c=
static void eventConsumer() {
    Status status;
    Event event;

    while (1) {
        status = EventRecv(Self()->eventQ, &event);
        if (status != STATUS_OK) {
            if (status == STATUS_EAGAIN) {
                continue;
            } else {
                UTLT_Assert(0, break, "Event receive fail");
            }
        }

        UpfDispatcher(&event);
    }
}
```
將 Event Queue 之中的事件拉出來並交給 `UpfDispatcher()`，後者會為 Event 進行分類：
1. UPF_EVENT_SESSION_REPORT or
2. UPF_EVENT_N4_MESSAGE or
3. UPF_EVENT_N4_T3_RESPONSE or
4. UPF_EVENT_N4_T3_HOLDING

分類後會將 Event 交給不同 Case 的 Handler 做後續的處理。

## References
- [【5G核心网】Packet Forwarding Model 数据包转发模型](https://blog.csdn.net/zhonglinzhang/article/details/107715355)
- [【5G核心网】free5GC UPF源码分析](https://blog.csdn.net/zhonglinzhang/article/details/107554365)
- [【5G核心网】PFCP Message PFCP 消息](https://blog.csdn.net/zhonglinzhang/article/details/107542866)
- 3GPP Spec
    - TS 23.501
    - TS 23.502
    - [TS 29.244 (PFCP)](https://itectec.com/spec/foreword-260/)