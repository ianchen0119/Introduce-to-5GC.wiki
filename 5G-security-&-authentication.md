就跟其他網際網路服務一樣，只要有封包的傳遞就會有被竊聽的風險，為了避免資料被有心人士竄改或是非法使用，5G 通訊網路提供了 Security 方面的功能預防未經授權的存取。

## Scope and Concept of 5G Security
1\. 5G Authentication

實施 UE 與網路之間的交互驗證

2\. NAS Security

用於處理 UE 以及 AMF 之間的 NAS signaling 的加密（ciphering）以及完整性保護（integrity potection）。
performs integrity protection/verification and ciphering (encryption/decryption) of 
NAS signaling between a UE and an MME.

3\. AS Security

用於處理 UE 以及 RAN 之間的 RRC signaling 的加密（ciphering）以及完整性保護（integrity potection）。

AFM收到注册请求，如果AMF不存在UE安全上下文，则发起验证流程
AMF向AUSF发起Nausf_UEAuthentications流程，包括SUCI/SUPI或者服务网络名
根据服务网络名，AUSF决定是否AMF有权发送此消息
AUSF调用Nudm_UEAuthentication_Get，向UDM发送请求，携带SUPI/SUCI
UDM计算5G HE AV，UDM使用Milenage算法推导 MAC，XRES，CK，IK以及AK


AUSF向SEAF發送「認證響應」消息，消息中包含KSEAF金鑰、AUTH令牌、RAND和HXRES。請注意，在此「認證響應」消息中，未將SUPI發送到SEAF，僅在UE 身分認證成功後才將其發送到SEAF。

## 名詞解釋
### AUTN (Authentication Token)
AUTN 供 UE 用於網絡授權驗證，跟 JWT 或是 OAuth 的觀念有點像。
### AV (Authentication Vector)
鑑權向量包含了 4 個參數:
- RAND (隨機數)
- AUTN
- HXRES (Hash eXpected RESponse)
XRES 是在 UE 端用來校驗用的，下文會提到。
- KSEAF
KSEAF 是根據 CK/IK 以及 SEAF 的 PLMNID 推演得到的一個密鑰。

https://nccnews.com.tw/202010/ch4.html
https://blog.csdn.net/u010178611/article/details/82013156
https://blog.csdn.net/zhonglinzhang/article/details/108636015