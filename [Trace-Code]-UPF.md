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

![](https://i.imgur.com/SvA7t14.png)
#### `/pfcp`
與 PFCP 有關的函式庫：

![](https://i.imgur.com/hb07a0Q.png)

- convert
- message
PFCP Header，細節定義在 TS 29.244 clause 7.2。
- node
可參考 TS 29.244 Clause 3.1 以及 Clause 6.2 **PFCP Node Related Procedures**。

![](https://i.imgur.com/WkhYtAG.png)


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

## 執行流程

UPF 啟動時，UPF 會呼叫 `UpfInit()` 與 `eventConsumer()`，他們的功能分別是：
1\. `UpfInit()`
初始化所有 Operation：
```c=
/* src/upf_init.c */
UpfOps UpfOpsList[] = {
    {
        .name = "Library - Bufblk Pool",
        .init = BufblkPoolInit,
        .initData = NULL,
        .term = BufblkPoolFinal,
        .termData = NULL,
    },
    {
        .name = "Library - Thread",
        .init = ThreadInit,
        .initData = NULL,
        .term = ThreadFinal,
        .termData = NULL,
    },
    {
        .name = "Library - Timer Pool",
        .init = TimerPoolInit,
        .initData = NULL,
        .term = TimerFinal,
        .termData = NULL,
    },
    {
        .name = "Library - Socket Pool",
        .init = SockPoolInit,
        .initData = NULL,
        .term = SockPoolFinal,
        .termData = NULL,
    },
    {
        .name = "UPF - Context",
        .init = UpfContextInit,
        .initData = NULL,
        .term = UpfContextTerminate,
        .termData = NULL,
    },
    {
        .name = "UPF - Signal Registration",
        .init = SignalRegister,
        .initData = NULL,
        .term = NULL,
        .termData = NULL,
    },
    {
        .name = "UPF - Config Handle",
        .init = ConfigHandle,
        .initData = &configFilePath,
        .term = NULL,
        .termData = NULL,
    },
    {
        .name = "UPF - Epoll",
        .init = EpollInit,
        .initData = NULL,
        .term = EpollTerm,
        .termData = NULL,
    },
    {
        .name = "UPF - Event Queue",
        .init = EventQueueInit,
        .initData = NULL,
        .term = EventQueueTerm,
        .termData = NULL,
    },
    {
        .name = "UPF - Thread",
        .init = PacketRecvThreadInit,
        .initData = PacketReceiverThread,
        .term = PacketRecvThreadTerm,
        .termData = NULL,
    },
    {
        .name = "UPF - Environment Init",
        .init = Gtpv1Init,
        .initData = NULL,
        .term = Gtpv1Term,
        .termData = NULL,
    },
    {
        .name = "UPF - PFCP",
        .init = PfcpInit,
        .initData = NULL,
        .term = PfcpTerm,
        .termData = NULL,
    },
    // TODO: This part will be abstract as GtpEnvInit
    /*
    {
        .name = "UPF - Routing Setting",
        .init = UpRouteInit,
        .initData = NULL,
        .term = UpRouteTerminate,
        .termData = NULL,
    },
    {
        .name = "UPF - Buffer Server",
        .init = BufferServerInit,
        .initData = NULL,
        .term = BufferServerTerminate,
        .termData = NULL,
    },
    */
};
```

上面初始化了：
- BufferBlock Pool
- Thread Pool
建好一堆 POSIX Thread，之後需要用就從 Pool 拉出來。
- Timer Pool
- Socket Pool
- UPF Context
- Signal Registration
- Config Handle
- Epoll
- Event Queue
UPF 收到 PFCP message 後，會將其處理成 event 並放到 Event Queue 上。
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
:::success
Event = PFCP message + Control message
:::
- UPF Packet Receiver Thread
- GTPv1
用來接收 User Plane 的封包，監聽 `2152` port。

:::success
Port number 定義在 `src/upf_context.c` 之中。
:::
- PFCP
用來處理 Control Plane 的封包，監聽 `8805` port。

2\. `eventConsumer()`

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

將 Event Queue 之中的事件拉出來，並交給 `UpfDispatcher(&event);`

定義在 `src/n4/n4_dispatcher.c` 的 `UpfDispatcher()` 會分辨該 Event 為：
- UPF_EVENT_SESSION_REPORT or
- UPF_EVENT_N4_MESSAGE or
- UPF_EVENT_N4_T3_RESPONSE or
- UPF_EVENT_N4_T3_HOLDING

進一步做轉發。

## PFCP 相關的實作

紀錄一些 PFCP Handler 的實作方式，特別感謝 Leo 以及 Alan 的幫忙 `<(_ _)>`

### 1. PFCP Event

PFCP Message 會轉為 Event 並放入 Event Queue 等待 Consumer 處理。

### 2. PFCP Transaction
PFCP xact 表示一筆 PFCP transaction，一筆 Transaction 對應到一組 Request 以及 Responce。因此 xact 可用來處理收到多個重複的 request。
### 3. Timer
```c= 
/* TimerCreate */
ListInsertSorted(tm, &(tm->timerList->idle), TimerCmpFunc);

/* TimerStart */
ListInsertSorted(tm, &(tm->timerList->active), TimerCmpFunc);

/* TimerStop */
ListInsertSorted(tm, &(tm->timerList->idle), TimerCmpFunc);
```
UPF Context 內維護了兩個 TimerList，分別是 Active 與 Idle List，前者是已啟用的 Timer，後者則放置閒置的 Timer。

```c=
/* lib/pfcp/src/pfcp_xact.c */
PfcpXact *PfcpXactRemoteCreate(PfcpNode *gnode, uint32_t sqn) {
    PfcpXact *xact = NULL;

    UTLT_Assert(gnode, return NULL, "node error");

    IndexAlloc(&pfcpXactPool, xact);
    // TODO: drop transaction allocation failed
    UTLT_Assert(xact, return NULL, "Transaction allocation failed");

    xact->origin = PFCP_REMOTE_ORIGINATOR;
    xact->transactionId = PfcpSqn2TransactionId(sqn);
    xact->gnode = gnode;

    if (globalResponseEvent) {
        xact->timerResponse = EventTimerCreate(
                                globalTimerList, TIMER_TYPE_ONCE,
                                PFCP_T3_RESPONSE_DURATION,
                                globalResponseEvent);
        UTLT_Assert(xact->timerResponse, goto err, "Timer allocation failed");
        TimerSet(PARAM2, xact->timerResponse, xact->index);
        xact->responseReCount = PFCP_T3_RESPONSE_RETRY_COUNT;
    }

    if (globalHoldingEvent) {
        xact->timerHolding = EventTimerCreate(globalTimerList,
                               TIMER_TYPE_ONCE, PFCP_T3_RESPONSE_DURATION,
                               globalHoldingEvent);
        UTLT_Assert(xact->timerHolding, goto err, "Timer allocation failed");
        TimerSet(PARAM2, xact->timerHolding, xact->index);
        xact->holdingReCount = PFCP_T3_DUPLICATED_RETRY_COUNT;
    }

    if (xact->origin == PFCP_LOCAL_ORIGINATOR) {
        ListHeadInit(&xact->gnode->localList);
        ListInsert(xact, &xact->gnode->localList);
    } else {
        ListHeadInit(&xact->gnode->remoteList);
        ListInsert(xact, &xact->gnode->remoteList);
    }

    UTLT_Trace("[%d] %s Create  peer [%s]:%d\n", xact->transactionId,
               xact->origin == PFCP_LOCAL_ORIGINATOR ? "local " : "remote",
            GetIP(&gnode->sock->remoteAddr), GetPort(&gnode->sock->remoteAddr));

    return xact;

err:
    IndexFree(&pfcpXactPool, xact);
    return NULL;
}

```

在 `PfcpXactRemoteCreate()` 便有使用到 `EventTimerCreate()`：
```c=
TimerBlkID EventTimerCreate(TimerList *timerList, int type, uint32_t duration, uintptr_t event) {
    TimerBlkID id;

    id = TimerCreate(timerList, type, duration, EventTimerExpire);
    TimerSet(PARAM1, id, event);

    return id;
}
```
系統在 `EventTimerCreate()` 時便會設置好 Timer 的 duration 以及 handler。當 Timer 到期時，`EventTimerExpire()` 會填充 event 的相關參數並呼叫 `eventSend()` 做到重新傳送等機制:
```c=
Status TimerExpireCheck(TimerList *tmList, uintptr_t data) {
    pthread_mutex_lock(&tmList->lock);
    uint32_t curTime = TimeMsec(TimeNow());
    TimerBlk *tm = ListFirst(&(tmList->active));

    while (tm != (TimerBlk *)&tmList->active) {
        if (tm->expireTime < curTime) {
            tm->expireFunc(data, tm->param);
// ...
```

上面範例中 `TimerExpireCheck()` 呼叫的 `tm->expireFunc(data, tm->param);` 即 `EventTimerExpire()`。
> - `PfcpXactRemoteCreate()` 會在 `PfcpXactReceive()` 被呼叫到 （如果透過 Transaction ID 無法查找到該 Transaction 的前提下）。
> - `TimerExpireCheck()` 只檢查 active timer。
> - `TimerExpireCheck()` 由 `PacketReceiverThread()` 每 10 micro secs 呼叫一次。 

從 Timer 被初始化後到過期觸發重傳，會經過這些流程：

```flow
upfinit=>start: UpfInit()
end=>end: END
threadinit=>operation: 初始化 Thread pool
prt=>operation: 將 PacketReceiverThread() 派發給 User-Level Thread
tmExpireCheck=>operation: 執行 TimerExpireCheck() 檢查 Active Timer list
EventTimerExpire=>operation: 若檢查到過期 Timer，執行 EventTimerExpire() 重新發送 Event
eventConsumer=>operation: eventConsumer() 會接收 Event 並交由 UpfDispatcher()
UpfDispatcher=>operation: UpfDispatcher() 判斷該 Event 與 Timer 過期有關，交由 PfcpXactTimeout() 處理
PfcpXactTimeout=>operation: PfcpXactTimeout() 會判斷 Timer 的類型，決定是否要重新發送 PFCP message，並視情況 reset Timer
print=>operation: fmt.Println("Hello, 世界")
upfinit->threadinit->prt->tmExpireCheck->EventTimerExpire->eventConsumer->UpfDispatcher->PfcpXactTimeout->end
```

### 4. Timer 的種類
Timer 可以分為兩大類：
- globalResponseEvent
對應到 N4 Dispatcher 的 **UPF_EVENT_N4_T3_RESPONSE**。
- globalHoldingEvent
對應到 N4 Dispatcher 的 **UPF_EVENT_N4_T3_HOLDING**。

```c=
/* src/n4/n4_dispatcher.c */
case UPF_EVENT_N4_T3_RESPONSE:
    case UPF_EVENT_N4_T3_HOLDING:
        {
            uint8_t type;
            PfcpXactTimeout((uint32_t) event->arg0,
                            (UpfEvent)event->type, &type);
            break;
        }
```

`PfcpXactTimeout()` 決定封包是否要重新傳送：
- globalResponseEvent
```c=
if (event == globalResponseEvent) {
// globalResponseEvent 代表可以可能會重新傳送
        UTLT_Trace("[%d] %s Response Timeout for step %d type %d peer [%s]:%d\n",
                   xact->transactionId, xact->origin == PFCP_LOCAL_ORIGINATOR ?
                   "local" : "remote", xact->step, xact->seq[xact->step-1].type,
                   GetIP(&xact->gnode->sock->remoteAddr),
                   GetPort(&xact->gnode->sock->remoteAddr));

        if (--xact->responseReCount > 0) {
            // 初始傳送 ＋ 重新傳送 一共是三次，如果還有額度就重新計時 `TimerStart()` 並且重新發送 `PfcpSend()`
            Bufblk *bufBlk = NULL;

            if (xact->timerResponse) {
                TimerStart(xact->timerResponse);
            }

            bufBlk = xact->seq[xact->step-1].bufBlk;
            UTLT_Assert(bufBlk, return STATUS_ERROR, "buff error");

            UTLT_Assert(PfcpSend(xact->gnode, bufBlk) == STATUS_OK, goto out, "PfcpSend error");
        } else {
            // 額度用完了
            UTLT_Warning("[%d] %s No Reponse. Give up! for step %d type %d peer [%s]:%d",
                    xact->transactionId, xact->origin == PFCP_LOCAL_ORIGINATOR ? "local" : "remote",
                    xact->step, xact->seq[xact->step-1].type,
                    GetIP(&xact->gnode->sock->remoteAddr), GetPort(&xact->gnode->sock->remoteAddr));
            // 因為已經重傳多次，UPF 放棄該 Transaction。
            PfcpXactDelete(xact);
            return STATUS_ERROR;            
        }
    }
```

- globalHoldingEvent
基本上與 globalResponseEvent 的處理方式一樣，只差在不會重新傳送。
```c=
else if (event == globalHoldingEvent) {
        UTLT_Trace("[%d] %s Holding Timeout for step %d type %d peer [%s]:%d\n",
                xact->transactionId, xact->origin == PFCP_LOCAL_ORIGINATOR ? "local" : "remote",
                xact->step, xact->seq[xact->step-1].type,
                GetIP(&xact->gnode->sock->remoteAddr), GetPort(&xact->gnode->sock->remoteAddr));

        if (--xact->holdingReCount > 0) {
            if (xact->timerHolding) {
                TimerStart(xact->timerHolding);
            }
        } else {
            UTLT_Trace("[%d] %s Delete Transaction for step %d type %d peer [%s]:%d\n",
                    xact->transactionId, xact->origin == PFCP_LOCAL_ORIGINATOR ? "local" : "remote",
                    xact->step, xact->seq[xact->step-1].type,
                    GetIP(&xact->gnode->sock->remoteAddr), GetPort(&xact->gnode->sock->remoteAddr));
            PfcpXactDelete(xact);
        }
    }
```
### 5. `PfcpXactLocalCreate()` && `PfcpXactRemoteCreate()`
取決於是誰發起該 PFCP Message，舉理來說：
```c=
case UPF_EVENT_SESSION_REPORT: {
        Status status;
        PfcpHeader header;
        Bufblk *bufBlk = NULL;
        PfcpXact *xact = NULL;

        uint64_t seid = (uint64_t)event->arg0;
        uint16_t pdrId = (uint16_t)event->arg1;

        UpfSession *session = UpfSessionFindBySeid(seid);
        UTLT_Assert(session != NULL, return,
                    "Session not find by seid: %d", seid);

        memset(&header, 0, sizeof(PfcpHeader));
        header.type = PFCP_SESSION_REPORT_REQUEST;
        header.seid = seid;

        status = UpfN4BuildSessionReportRequestDownlinkDataReport(&bufBlk,
                                                                  header.type,
                                                                  session,
                                                                  pdrId);
        UTLT_Assert(status == STATUS_OK, return,
                    "Build Session Report Request error");

        xact = PfcpXactLocalCreate(session->pfcpNode, &header, bufBlk);
        UTLT_Assert(xact, BufblkFree(bufBlk); return, "pfcpXactLocalCreate error");

        status = PfcpXactCommit(xact);
        UTLT_Assert(status == STATUS_OK, return, "xact commit error");

        break;
    }
```
UPF_EVENT_SESSION_REPORT 由 UPF 發送給 SMF，所以 `xact->origin = PFCP_LOCAL_ORIGINATOR;`。

反之，其他的 Request 幾乎都是由 SMF 發給 UPF，所以 `xact->origin = PFCP_REMOTE_ORIGINATOR;`。

### 6. PFCP Node

若收到來自 SMF 的 PFCP message, 用 SMF IP addr 查詢是否已經有存在的 Node，如果沒有則新增 Node。
在只有一台SMF的情況, 只會有一個 PfcpNode 對應到那台 SMF。
```c=
static int _pfcpReceiveCB(Sock *sock, void *data) {
    upf = PfcpFindNodeSockAddr(&Self()->upfN4List, &from);
    if (!upf) {
        PfcpAddNodeWithSeid(...)
    // ...
```
## IPC

- UPF 用 netlink 和 gtp5g kernel module 溝通。
- gtp5g 要 dl buffer 也用 netlink 和 UPF 作溝通，請 UPF 發通知給 SMF 請他叫 AMF 進行 paging。

## References

- [【5G核心网】Packet Forwarding Model 数据包转发模型](https://blog.csdn.net/zhonglinzhang/article/details/107715355)
- [【5G核心网】free5GC UPF源码分析](https://blog.csdn.net/zhonglinzhang/article/details/107554365)
- [【5G核心网】PFCP Message PFCP 消息](https://blog.csdn.net/zhonglinzhang/article/details/107542866)
- 3GPP Spec
    - TS 23.501
    - TS 23.502
    - [TS 29.244 (PFCP)](https://itectec.com/spec/foreword-260/)