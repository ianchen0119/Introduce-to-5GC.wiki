 ![](https://i.imgur.com/Z7thjTe.png)

UDR 是實際儲存 5G Policies 的 Network Function，本篇文章會大致講解 Policy Data 的種類、以及這些資料都被哪些 NF 存取。

## Policy Data

<img width="790" alt="image" src="https://user-images.githubusercontent.com/42661015/170217278-47d081a1-b6a2-4b18-a33f-f9a4edf579af.png">

Policy Data 涵蓋了三種子類別，分別是：

### 1. AM Policy Data
Access and the Mobility-related Policies (AM Policy) 用於提供 UE 與 AMF 之間的 Registration，AMF 會透過與 PCF（AM-PCF）溝通取得這些資訊。
- Service Area
- Restrictions
- [RFSP (RAT/FrequencySelection Priority) Index](https://www.eda365.com/thread-426822-1-1.html)
### 2. UE Policy Data
UE Policy Data 是所有透過 N1/N2 送往至 UE 的資訊集合，而這些資訊同樣也是在 Registration 時由 AMF 向 PCF（UE-PCF） 索取。
- [URSP (UE Route Selection Policy)](https://zhuanlan.zhihu.com/p/265146451)

  URSP 幫助核心網路理解 Application 與網路切片的關聯性，透過 URSP，終端設備可以為不同的應用選擇不同的網路切片，滿足每個可能的應用場景。
- ANDSP

### 3. SM Policy Data
SM Policy Data 存放與 PDU Session 相關的資料（QoS、計費資訊...等等），包含：
- PCC Rules
- QoS Policy
- Charging Policy

這些資訊同樣會由 SMF 在處理相關流程時向 PCF（SM-PCF）索取。

## Subscription Data

### 1. AM Subscription Data
- Subscribed Slice Info
- Access & Mobility Policies
  - Service Area Restrictions
  - RFSP Index
  - UE-AMBR
### 2. SM Subscription Data
- Allowed PDU Session Types
- default 5QI & ARP
- Session-AMBR
