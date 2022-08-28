筆者在最近幾個月陸續看了一些與設計模式、軟體重構有關的書籍：
- 設計重構
- [The Uber Go Style Guide](https://github.com/uber-go/guide)
- [Hey! Go Design Patterns 系列文](https://ithelp.ithome.com.tw/users/20122925/ironman/4685)

> 補充：
> **設計重構**這本書主要是在談軟體開發的技術債、介紹常見的軟體設計臭味與可能的解決辦法，雖然它介紹的臭味比較容易出現在物件導向的程式語言身上，不過我們還是可以吸收其中的精華並且應用到日常的實戰中。

## 進入正題

上面提到的書籍有些談論軟體臭味、有些談論如何在一開始就給出更好的設計或是使用更好的方法進行抽象，但這些文獻想要表達的重點不外乎就是：
- 避免多餘、不必要的抽象
- 避免不充分的抽象
- 物件（模組）之間的依賴問題
- 繼承關係出現混亂（不必要的繼承、繼承產生的循環）

而學習設計模式可以幫助我們一定程度上的避免寫出有問題的程式碼，不管是多執行緒程式的設計或是模組之間的依賴關係，我們幾乎都能以自己的情境去找到最合適的設計模式。

### 案例一：避免頻繁地使用 Lock

如果學過作業系統或是並行程式設計，你也許會知道當使用 mutex lock 時，其實會導致沒有取得 lock 資源的 process/thread 進入休眠，如果要開發一個高效能的網路程式，我們需要避免在程式會頻繁經過的 critical section 使用 lock，舉例來說：
```go
package main

import (
	"fmt"
	"sync"
)

const (
	MSG_A = iota + 1
	MSG_B
	MSG_C
)

var MLock sync.Mutex

type Msg struct {
	Type int
}

func MsgDispatcher(msg *Msg) {
	switch msg.Type {
	case MSG_A:
		go HandleMsgA(msg)
	case MSG_B:
		go HandleMsgB(msg)
	case MSG_C:
		go HandleMsgC(msg)
	default:
		fmt.Println("Unknown msg type")
	}
}

func HandleMsgA(msg *Msg) {
	MLock.Lock()
	NewTransaction()
	fmt.Println("Handle MSG A")
	MLock.Unlock()
}

func HandleMsgB(msg *Msg) {
	MLock.Lock()
	NewTransaction()
	fmt.Println("Handle MSG B")
	MLock.Unlock()
}

func HandleMsgC(msg *Msg) {
	MLock.Lock()
	NewTransaction()
	fmt.Println("Handle MSG C")
	MLock.Unlock()
}

func NewTransaction() {
	// ...
}
```

上面的程式（不充分的）實作了一個 msg server，它包含了 msg dispatcher 以及不同類型訊息的 handler：
- 為了能夠更快的應付並發的用戶請求，`MsgDispatcher()` 收到請求後會將訊息交給 goroutine 去處理。
- 不同類別的訊息會在接收到該訊息時先幫它建立一個 transaction，用來記錄訊息發送與回覆的情況，但因為 server 使用了 goroutine 去處理並發的請求，所以在新增 Transaction 時就有可能會發生 race condition。
- 為了避免 race condition，所有 Handler 都會使用 mutex lock 保護 critical section（這裡指 `NewTransaction()`）

以上面的程式來看，如果有 1000 個客戶在一秒內對這個 server 發出服務請求，等於會有數百個 goroutine 在爭搶同一塊資源，這樣一來就會拖累系統效能。
這邊會有幾個解法：

#### 1. 繼續使用 mutex lock，但是設計一個 worker pool 去限制 goroutine 的數量

![image](https://user-images.githubusercontent.com/42661015/187082469-2e20d94b-6369-42c8-9875-89863182db15.png)
> - [圖片來源](https://www.vivasoftltd.com/worker-pool-in-golang)

#### 2. 不要使用 goroutine，把新增這個 transaction 交給一個 goroutine 來執行

<img width="861" alt="image" src="https://user-images.githubusercontent.com/42661015/187082672-7bb930f3-0de3-483a-a13b-acf84c10dd9e.png">


### 案例二：套件過於龐大，將它拆分後產生模組之間的循環依賴


#### 解法：使用 interface 抽象多個 API

```go
package main

import "fmt"

type Server interface {
	Handler
	Sender
}

type Handler interface {
	HandleMsg() error
}

type Sender interface {
	SendMsg() error
}

type pfcpServer struct {
}

var _ Server = (*pfcpServer)(nil)

func NewPfcpServer() *pfcpServer {
	return &pfcpServer{}
}

func (s *pfcpServer) HandleMsg() error {
	fmt.Println("Handling msg...")
	return nil
}

func (s *pfcpServer) SendMsg() error {
	fmt.Println("Sending msg...")
	return nil
}

func main() {
	server := NewPfcpServer()
	server.SendMsg()
	server.HandleMsg()
}

```