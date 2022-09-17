## Control Plane

![](https://user-images.githubusercontent.com/42661015/190859073-ae5892f7-ed7b-4375-9179-81363e7456b2.png)

### N2 Interface (AN <-> AMF)

![image](https://user-images.githubusercontent.com/42661015/190858603-a48a557b-c2bb-42d6-8426-8c224115523a.png)

N2 Interface 代表了 5G 系統中的接入層（Access stratum），之所以會叫做接入層是因為基地台與核心網路（AMF）的關係是直接接入的。
參考上圖，接入層的最上層使用 NGAP 協定，該協定是以 SCTP 協定為基礎的，它主要負責基地台與核心網路之間的狀態控制，包含：
- Paging
- Handover
- UE mobility
- 設定 PDU Session 所需要的資源

系列文也會有一篇獨立的文章介紹 NGAP 協定。

### N1 Interface (UE <-> AMF)

![](https://user-images.githubusercontent.com/42661015/190858923-eb119acc-2483-44f5-9317-0c652771d0aa.png)


### N11 Interface (AN <-> SMF)

![image](https://user-images.githubusercontent.com/42661015/190858616-92f1c497-a38f-413b-884f-f87f36855a68.png)

## User Plane

![image](https://user-images.githubusercontent.com/42661015/190858657-b5308fa7-0867-410e-9d7d-a9fb25feefb9.png)


## References
- TS 23.501 - Control and User Plane Protocol Stacks 