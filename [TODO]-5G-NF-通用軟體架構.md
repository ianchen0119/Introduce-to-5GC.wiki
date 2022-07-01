本篇文章以 free5GC v3.2.0 介紹 Network Functions 的通用軟體架構。
除了 UPF 以外，所有的 Network Function 的資料夾結構都是一致的，這句話的意思是：如果想要快速找到任意一個 Network Function 的 Context、SBI 實現邏輯，那麼你可以參考這篇文章！
> 注意！本篇文章指的架構為“free5GC NF 的軟體架構”而非”NF 的邏輯架構“！

## 軟體架構
<img width=500 src="https://user-images.githubusercontent.com/42661015/176926177-9cb9f810-89bd-42f2-a037-5f91a08230c8.png"/>

