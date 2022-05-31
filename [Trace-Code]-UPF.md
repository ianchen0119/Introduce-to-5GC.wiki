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

## 專案架構

```
upf
├── CMakeLists.txt
├── LICENSE.txt
├── config
│   ├── upfcfg.example.yaml
│   ├── upfcfg.test.example.yaml
│   └── upfcfg.ulcl.example.yaml
├── go.mod
├── go.sum
├── lib
│   ├── pfcp
│   │   ├── CMakeLists.txt
│   │   ├── include
│   │   │   ├── pfcp_convert.h
│   │   │   ├── pfcp_message.h
│   │   │   ├── pfcp_node.h
│   │   │   ├── pfcp_path.h
│   │   │   ├── pfcp_types.h
│   │   │   └── pfcp_xact.h
│   │   ├── src
│   │   │   ├── pfcp_convert.c
│   │   │   ├── pfcp_message.c
│   │   │   ├── pfcp_node.c
│   │   │   ├── pfcp_path.c
│   │   │   ├── pfcp_types.c
│   │   │   └── pfcp_xact.c
│   │   └── test
│   │       ├── CMakeLists.txt
│   │       ├── src
│   │       │   └── testPfcpConvert.c
│   │       └── test.c
│   ├── test # Unit Test
│   │   ├── CMakeLists.txt
│   │   ├── assets
│   │   │   └── testconfig.yaml
│   │   ├── include
│   │   │   └── test_utlt.h
│   │   ├── src
│   │   │   ├── test3gppTypes.c
│   │   │   ├── testBuff.c
│   │   │   ├── testDebug.c
│   │   │   ├── testEvent.c
│   │   │   ├── testHash.c
│   │   │   ├── testIndex.c
│   │   │   ├── testList.c
│   │   │   ├── testMq.c
│   │   │   ├── testNetwork.c
│   │   │   ├── testPool.c
│   │   │   ├── testThread.c
│   │   │   ├── testTime.c
│   │   │   ├── testTimer.c
│   │   │   └── testYaml.c
│   │   └── test.c
│   └── utlt # 通用邏輯，包含： Timer、message queue、pool 等實作。
│       ├── CMakeLists.txt
│       ├── include
│       │   ├── utlt_3gppTypes.h
│       │   ├── utlt_buff.h
│       │   ├── utlt_debug.h
│       │   ├── utlt_event.h
│       │   ├── utlt_hash.h
│       │   ├── utlt_index.h
│       │   ├── utlt_lib.h
│       │   ├── utlt_list.h
│       │   ├── utlt_mq.h
│       │   ├── utlt_netheader.h
│       │   ├── utlt_network.h
│       │   ├── utlt_pool.h
│       │   ├── utlt_test.h
│       │   ├── utlt_thread.h
│       │   ├── utlt_time.h
│       │   ├── utlt_timer.h
│       │   └── utlt_yaml.h
│       ├── logger
│       │   └── logger.go
│       └── src
│           ├── utlt_3gppTypes.c
│           ├── utlt_buff.c
│           ├── utlt_debug.c
│           ├── utlt_epoll.c
│           ├── utlt_event.c
│           ├── utlt_hash.c
│           ├── utlt_lib.c
│           ├── utlt_mq.c
│           ├── utlt_sockAddr.c
│           ├── utlt_socket.c
│           ├── utlt_test.c
│           ├── utlt_thread.c
│           ├── utlt_time.c
│           ├── utlt_timer.c
│           ├── utlt_udp.c
│           ├── utlt_unix_sock.c
│           └── utlt_yaml.c
├── readme.md
├── src
│   ├── CMakeLists.txt
│   ├── n4
│   │   ├── n4_dispatcher.c
│   │   ├── n4_dispatcher.h
│   │   ├── n4_pfcp_build.c # 建構 PFCP 訊息
│   │   ├── n4_pfcp_build.h
│   │   ├── n4_pfcp_handler.c # PFCP request handler
│   │   ├── n4_pfcp_handler.h
│   │   ├── n4_pfcp_path.c # PFCP Server
│   │   └── n4_pfcp_path.h
│   ├── up
│   │   ├── up_match.c # rule node, rule matching
│   │   ├── up_match.h
│   │   ├── up_path.c # gtp msg handler
│   │   └── up_path.h
│   ├── upf.c
│   ├── upf_config.c
│   ├── upf_config.h
│   ├── upf_context.c
│   ├── upf_context.h
│   ├── upf_init.c
│   └── upf_init.h
├── updk # 提供 Data Plane 的 Interface，幫助開發者快速抽換不同的 Data Plane 實作
│   ├── CMakeLists.txt
│   ├── include
│   │   ├── linux
│   │   │   └── list.h
│   │   └── updk
│   │       ├── env.h
│   │       ├── init.h
│   │       ├── rule.h
│   │       ├── rule_far.h
│   │       ├── rule_pdr.h
│   │       └── rule_qer.h
│   └── src
│       ├── env.c
│       ├── kernel
│       │   ├── CMakeLists.txt
│       │   ├── gtp5g_buffer.c
│       │   ├── gtp5g_buffer.h
│       │   ├── gtp5g_context.c
│       │   ├── gtp5g_context.h
│       │   ├── gtpv1
│       │   │   ├── CMakeLists.txt
│       │   │   ├── include
│       │   │   │   ├── gtp_buffer.h
│       │   │   │   ├── gtp_link.h
│       │   │   │   ├── gtp_path.h
│       │   │   │   └── gtp_tunnel.h
│       │   │   └── src
│       │   │       ├── gtp_buffer.c
│       │   │       ├── gtp_link.c
│       │   │       ├── gtp_path.c
│       │   │       └── gtp_tunnel.c
│       │   ├── init.c
│       │   ├── knet
│       │   │   ├── CMakeLists.txt
│       │   │   ├── include
│       │   │   │   └── knet_route.h
│       │   │   ├── src
│       │   │   │   └── route.c
│       │   │   └── test.c
│       │   └── rule # QoS parameters
│       │       ├── far.c
│       │       ├── pdr.c
│       │       ├── qer.c
│       │       └── rule_tools.h
│       └── third_party
│           └── libgtp5gnl # 用來與 gtp5g (Date Plane) 溝通
│               ├── AUTHORS
│               ├── COPYING
│               ├── Make_global.am
│               ├── Makefile.am
│               ├── README.md
│               ├── TODO-RELEASE
│               ├── configure.ac
│               ├── contrib
│               │   └── jenkins.sh
│               ├── debian
│               │   ├── changelog
│               │   ├── compat
│               │   ├── control
│               │   ├── libgtp5gnl-dev.install
│               │   ├── libgtp5gnl0.install
│               │   └── rules
│               ├── git-version-gen
│               ├── include
│               │   ├── Makefile.am
│               │   ├── libgtp5gnl
│               │   │   ├── Makefile.am
│               │   │   ├── gtp5g.h
│               │   │   └── gtp5gnl.h
│               │   └── linux
│               │       ├── Makefile.am
│               │       ├── gtp5g.h
│               │       └── if_link.h
│               ├── libgtp5gnl.pc.in
│               ├── m4
│               │   └── gcc4_visibility.m4
│               ├── run.sh
│               ├── script
│               │   ├── aupf.sh
│               │   ├── cleanup.sh
│               │   ├── config
│               │   ├── docker_ran.sh
│               │   ├── docker_upf.sh
│               │   ├── iupf.sh
│               │   ├── ns_ran1_iupf1_aupf1.sh
│               │   ├── ns_ran_upf.sh
│               │   ├── ns_ran_upf_bridge.sh
│               │   ├── ran.sh
│               │   └── upf.sh
│               ├── src
│               │   ├── Makefile.am
│               │   ├── genl.c
│               │   ├── gtp5g-genl-far.c
│               │   ├── gtp5g-genl-pdr.c
│               │   ├── gtp5g-genl-qer.c
│               │   ├── gtp5g-rtnl.c
│               │   ├── gtp5g.c
│               │   ├── internal.h
│               │   ├── libgtp5gnl.map
│               │   └── tools.h
│               └── tools
│                   ├── Makefile.am
│                   ├── gtp5g-link.c
│                   └── gtp5g-tunnel.c
└── version
    └── version.sh
```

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