在核心網路中的所有訊息都可以被分成兩大類：
- Data plane
- Control plane

Control plane 的部分就像是之前介紹的那樣，有各式各樣的網路協定（NAS、NGAP、PFCP、GTP-C）會在核網中被用到。
而 Data plane 不像前者有這麼多協議（只使用 GTP-U），當我們撇開那些控制訊號不看，整個核心網路其實就是一個巨大的 gateway（將通訊網路與外部網路相連），所以接觸核心網路時我們總是可以看到很多處理網路封包的相關技術，對於像筆者這樣的小白來說真的是非常頭痛。

經過了一段時間的磨練後，筆者也漸漸搞懂了一些技術與觀念，為了造福大家（避免自己忘記），本篇文章會講解一些 Linux 中常見的網路觀念或是技術：
- nic
- xdp (ebpf)
- device driver 
- networking subsystem (tc, netfilter, etc)
- kernel module
- socket

## 進入正題

![linux_net](https://user-images.githubusercontent.com/42661015/188310599-fdf9d733-4829-4dd6-87f1-3ed2bb5bce0b.png)


