 ![](https://i.imgur.com/Z7thjTe.png)

UDR 是實際儲存 5G Policies 的 Network Function，本篇文章會大致講解 Policy Data 的種類、以及這些資料都被哪些 NF 存取。

## Policy Data
Policy Data 涵蓋了三種子類別，分別是：

### 1. AM Policy Data
- Service Area
- Restrictions
- RFSP Index
### 2. UE Policy Data
- [URSP (UE Route Selection Policy)](https://zhuanlan.zhihu.com/p/265146451)

  URSP 幫助核心網路理解 Application 與網路切片的關聯性，透過 URSP，終端設備可以為不同的應用選擇不同的網路切片，滿足每個可能的應用場景。
- ANDSP

### 3. SM Policy Data
SM Policy Data 存放與 PDU Session 相關的資料（QoS、計費資訊...等等），包含：
- PCC Rules
- QoS Policy
- Charging Policy

## Subscription Data

