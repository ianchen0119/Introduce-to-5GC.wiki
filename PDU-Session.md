PDU (Packet Data Unit) Session 是為 UE 與 DN (Data Network) 提供 PDU 連線服務的資料通道。
PDU Session 有以下幾種類型：
- IPv4
- IPv6
- Ethernet
- Unstructured

與 PDU Session 有關的 Procedure 有：

1\. PDU Session Establishment

PDU Session Establishment 在很多情況下都會觸發，像是：
1. 為了建立一個新的 PDU Session
2. 從 4G 網路 Handover 已經存在的 PDU Connection
3. 在 3GPP 與 Non-3GPP 之間的 PDU Session 做切換
4. 為了緊急服務註冊的 PDU Session

2\. PDU Session Release

PDU Session Release 用於釋放與指定 PDU Session 有關的資源，包括：
1. 為了 IP-based PDU Session 分配的 IP Address 或是 Prefix
2. 任何有關該 PDU Session 的 UPF 資源（N3 或是 N9 Interface）

3\. PDU Session Modification

當 UE 與核網之間流通的 QoS parameters 修改時，該流程就會被觸發。
觸發 Modification 的角色可以是 UE 也可以是核網端，核網端會在相關的 Policy 修改時由 PCF 通知 SMF 觸發該流程。
> 作者的話：
> 上面提到的 Policy 修改場景可以想成是使用者向電信業者修改了電話資費，所以新的資費對應到的 QoS 設定會需要套用到核心網路端。

### PDU Session 中的 QoS
QoS Flow 是 PDU Session 裡面的最小單位，一個 Session 可以有很多個 QoS Flow，每一個 QoS Flow 都有不同的上下行流量設定。

![image](https://user-images.githubusercontent.com/42661015/168227788-9dcb3c2c-b16b-4d3a-ab3b-bcbc9b9613ed.png)
> 上圖取自 https://www.5gworldpro.com/5g-knowledge/what-is-pdu-session-in-5g.html。

以上圖為例，UE 一共建立了兩個 PDU Session，一個用於 Internet 連線，一個用於 IMS Voice。
> 作者的話：
> DRB: Data Radio Bearer 是 UE 與基地台之間的乘載，每一個 DRB 都會有基地台為它分配的 DRB ID。

### 與 PDU Session 相關的 IE
1\. S-NSSAI

2\. PDU Session ID

3\. Request Type

4\. DNN

5\. SM container

### 4G 與 5G 系統的差別

