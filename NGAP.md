## 進入正題
NGAP (NG Application Protocol over N2 Interface) Protocol 由一些基本流程組成，一個基本流程都是 NG-RAN 與 AMF 之間的溝通流程。
![](http://www.techplayon.com/wp-content/uploads/2021/05/NGAP-1024x412.png)
- NG-C (N2)
NG-C, that use **NGAP protocol**, connects the CU-CP to one or more AMF.
- NG-U (N3)
NG-U, that use **GTP-U protocol**, connects the CU-UP to one or more UPF. 
### N-GAP Protocol Pointer

- NGAP 能夠管理 gNB 和 AMF 之間的程序所需的所有機制。
- NGAP 同樣支援執行於 UE 與 AMF 之間的 NAS procedures 傳輸。
- NGAP 可以向上與向下兼容，版本與版本之間並不會有衝突 (包含 IE Set 以及標準格式編碼的 ID 和 criticality fields)。
- NGAP 能夠讓 3GPP access 與 non-3GPP access 與核心網路互動 (defined in 3GPP TS 38.413 specification)。
- NGAP 依賴可靠的傳輸機制（NGAP 設計在 SCTP 協定上）
- NGAP 與 S1AP 不同，後者並不允許 non-3GPP accesses。
- N2 interface 提供了管理功能，舉例來說：NG Setup、Reset、Error Indication 以及 Load Balancing
- NGAP supports Initial UE Context Setup functionality for establishment of an initial UE context at gNB
- NGAP Provides the UE capability information to the AMF during UE capability exchange
- It also support PDU Session Setup, modification, and release for user plane resources
- Paging over NGAP, providing the functionality to page UE within 5GC
- NGAP allows Trace of active UEs.
- UE location reporting and positioning protocol support.
- NGAP supports Warning message transmission for emergency services

### Types of Services over NGAP
- Non UE-associated Service
這類的 NGAP Services 與 RAN 有關 (NGAP Signaling connection)，負責處理一些超載的狀態以及交換 gNB 與 AMF 的 configuration data。
- UE-associated services
這類的 NGAP Services 與 UE 有關，像是: Registration, PDU Session Establishment, Deregistration etc。

### Types of NGAP Procedures

Elementary Procedure: NGAP consists of Elementary Procedures (EPs). An Elementary Procedure is a unit of
interaction between the NG-RAN node and the AMF. These Elementary Procedures are defined separately and are
intended to be used to build up complete sequences in a flexible manner. If the independence between some EPs is
restricted, it is described under the relevant EP description. Unless otherwise stated by the restrictions, the EPs may be
invoked independently of each other as standalone procedures, which can be active in parallel. The usage of several
NGAP EPs together or together with EPs from other interfaces is specified in stage 2 specifications (e.g., TS 38.401 [2],
TS 38.410 [3] and TS 38.300 [8]). 

根據 3GPP TS 38.413 定義 NGAP Procedures 能夠被分為兩大類：

<img width="481" alt="image" src="https://user-images.githubusercontent.com/42661015/178766015-40998175-17e8-437a-9f69-acbd1acf80d7.png">
<img width="481" alt="image" src="https://user-images.githubusercontent.com/42661015/178766078-64e108cd-ee3d-4f02-86d0-10c01e006a39.png">

兩者最大的差別是前者需要被接收端回覆，而後者不需要。

- Request Response  Procedure
 In this types of procedures, the initiator gets a response from the receiver of the request, indicating whether the request was successfully handled or not or a failure response.
- No Response Procedures
 These elementary procedures without does not expect a response from the receiver. These messages are used, e.g., when AMF wants to only deliver a downlink NAS message. There is no need for gNB to provide a response in that case since error handling is handled on NAS level.

## Reference
- [NGAP – NG Application Protocol over N2 Interface](https://www.techplayon.com/ngap-ng-application-protocol-over-n2-interface/)
