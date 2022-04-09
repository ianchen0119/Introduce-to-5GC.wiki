**本文目標**
- 認識 OpenAPI
- 更加深入的認識 SBI

## 進入正題
先前的文章有介紹到 SBI 是採用 HTTP/2 protocol 作為傳輸協定。
與 HTTP/1.1 相比，它支援 [Multiplexing](https://zh.wikipedia.org/wiki/%E5%A4%9A%E8%B7%AF%E5%A4%8D%E7%94%A8) 以及 Header 的壓縮演算法 (HPACK)。並且，HTTP/2 使用 Binary 的方式傳輸，更將節省流量開銷。
不只如此，SBI 更採用了 RESTful API 的設計，讓 NF 與 NF 之間可以使用 HTTP Verb (POST, GET, PUT, DELETE) 溝通，提供了格式統一、簡潔易懂的 URL 操作。

### OpenAPI
> 開放應用程式介面規格 (OAS，OpenAPI Specification) 是讓 Open API 得以被標準化的關鍵，OAS 原先名為 Swagger Specification，由一家名為 SmartBear 的軟體公司所發展，後由開放軟體社群及 Linux 合作贊助推動的 API 技術規格，開發出 OAS 國際標準。
> OAS 定義了一套機器可讀的 API 規範，使其可以做更多元的應用。像是建立起互動式的 API 說明文件、產生靜態文件、產生客戶端／伺服器端程式碼架構等。由於 OAS 主要是以 YAML 或 JSON 格式來呈現，這樣的規格檔較為簡潔、輕便，讓我們在運用 OAS 的方式上，不受限於 top-down 或 bottom-up 的開發模式。
> -- [www.fisc.com.tw](https://www.fisc.com.tw/Upload/8e2b6644-4417-49c8-b109-94fdd2e62aa0/TC/9706.pdf)

3GPP 也採用了 OpenAPI 格式，讓開發者可以利用[轉換工具](https://github.com/OpenAPITools/openapi-generator)產生專案的部分程式碼。
我們可以在 [3GPP 的網站上](https://www.3gpp.org/DynaReport/29-series.htm)找到相關文件與檔案，以 Nsmf_EventExposure 為例，其 OpenAPI 的 Yaml 檔可以在 [TS 29.508](https://www.3gpp.org/DynaReport/29508.htm) 取得。

國外也有開發者針對 3GPP R15 與 R16 整理了 OpenAPI Specification Files，可以參考 [5GC_APIs](https://github.com/jdegre/5GC_APIs/tree/Rel-15)。