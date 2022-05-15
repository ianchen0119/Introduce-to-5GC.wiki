5GMM (5GS mobility management) 為 UE 與 AMF 之間的狀態管理，任何 5GMM 的 Procedure 在執行之前都需要先建立 NAS Signaling connection。

## 流程種類
5GMM 相關流程可以分成三大類：
1. Common procedure
2. Specific procedure
3. Connection management procedure

上面的每一項又可以再細分出多個流程：

### 1. Common procedure

1\. NAS transport
- 用於 Uplink / Downlink Data 的傳輸。
- 能被 UE 以及核網發起。

2\. Primary authentication and key agreement procedure
- 相關文件可以參考 3GPP TS 33.501。
- 包含 Authentication (Request / Response / Reject / Failure / Result)。
- 能被核網發起。

3\. Security mode control
- 相關文件可以參考 3GPP TS 24.501（討論 NAS Security）。
- 包含 Security Mode (Command / Complete / Reject)。
- 能被核網發起，一般情況下會由 AMF 向 UE 發送 Security Mode Command。

4\. Generic UE configuration update
- 相關文件可以參考 3GPP TS 23.502。
- 包含 Configuration Update (Command / Complete)。
- 能被核網發起，一般情況下會由 AMF 向 UE 發送 UE Configuration Update Command，讓 UE 更新一個或多個 UE Parameter。
  - UE Parameters: Configuration Update Indication, 5G-GUTI, TAI List, Allowed NSSAI, Mapping Of Allowed NSSAI, Configured NSSAI for the Serving PLMN, Mapping Of Configured NSSAI, [NSSRG Information], rejected S-NSSAIs, NITZ, Mobility Restrictions, LADN Information, MICO, Operator-defined access category definitions, SMS Subscribed Indication, [PLMN-assigned UE Radio Capability ID], [PLMN-assigned UE Radio Capability ID deletion indication], ["List of PLMN(s) to be used in Disaster Condition"], [Disaster Roaming wait range information], [Disaster Return wait range information], [MPS priority]

5\. identification
- 能被核網發起。
6\. 5GMM Status
- 能被 UE 以及核網發起。

### 2. Specific procedure
1. Registration
> 能被 UE 發起。
2. De-registration
> 能被 UE 以及核網發起。
3. Ecall inactivity procedure
> 能被 UE 發起。

### 3. Connection management procedure
1. Service request
> 能被 UE 發起。
2. Paging
> 能被核網發起。
3. Notification
> 能被核網發起。