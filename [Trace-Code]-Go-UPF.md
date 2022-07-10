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


## 原始程式碼解說
<img width="733" alt="image" src="https://user-images.githubusercontent.com/42661015/178142763-609899dc-23b7-45fb-bb79-86c98d4eb131.png">

> 架構圖取自：https://github.com/khirono/aps-upf-doc

透過先前的“5G NF 通用框架”章節的內容，我們可以快速的鎖定 Network Function 中不同功能分別實作在何處，GO-UPF 由 5 個子模組所組成：

1\. forwarder

2\. gtpv1

3\. logger

4\. pfcp

5\. report

## References
- [aps-upf-doc](https://github.com/khirono/aps-upf-doc)
- [【5G核心网】Packet Forwarding Model 数据包转发模型](https://blog.csdn.net/zhonglinzhang/article/details/107715355)
- [【5G核心网】PFCP Message PFCP 消息](https://blog.csdn.net/zhonglinzhang/article/details/107542866)
- 3GPP Spec
    - TS 23.501
    - TS 23.502
    - [TS 29.244 (PFCP)](https://itectec.com/spec/foreword-260/)