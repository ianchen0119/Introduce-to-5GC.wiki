如果讀者有使用過像是 Docker 之類的 Container Engine，可能會知道 Docker 在 Linux 上實作 Docker Network 使用了 Network namespace 的技巧。
然而，本篇文章之所以會談 Network nameapce 並不是要介紹容器化技術，而是向大家分享 free5GC 是如何利用這項技術做出一些 procedural testing 的！

## 名詞解說

### 什麼是 namespace？
許多程式語言、開發工具都有提供 namespace 的功能，像是：
- Kubernetes 提供 Namespace 區隔不同的資源
- C++ 提供 Namespace 避免變數、函數名稱的重複以及混淆

Linux 同樣提供 Network namespace 讓開發者將網路環境獨立出來以便測試，本章會以 free5GC 的測試腳本示範 Network namespace 的威力！
### 什麼是 bridge？
Linux bridge 可以讓兩個不相同的網段相連，當兩個分開的網段使用橋接器相連後，彼此之間就能夠互相溝通了！
其工作原理是利用 Data link layer 的封包轉發，當電腦收到資料時，會根據它的 MAC 訊息進行轉發、廣播或是丟棄。

### 什麼是 veth？

veth（Virtual Ethernet）是 Linux kernel 提供的虛擬網路裝置，它的兩端可以在不同的 Network namespace 上面工作。利用這個特性，我們可以使主機與容器端之間的網路相通。

## 進入正題
本篇文章會以 free5GC v3.1.1 的 [test_multiUPF 腳本](https://github.com/free5gc/free5gc/blob/main/test_multiUPF.sh)做介紹，帶大家理解 free5GC 如何利用 network ns 在一台 Host 上面啟動多個 UPF：

```shell
# Setup bridge
sudo ip link add veth0 type veth peer name br-veth0
sudo ip link set veth0 up
# sudo ip addr add 10.60.0.1 dev lo
sudo ip addr add 10.200.200.1/24 dev veth0
sudo ip addr add 10.200.200.2/24 dev veth0

sudo ip link add free5gc-br type bridge
sudo ip link set free5gc-br up
sudo ip link set br-veth0 up
sudo ip link set br-veth0 master free5gc-br

sudo iptables -I FORWARD 1 -j ACCEPT
```

```shell
# Setup network namespace
for i in $(seq -f "%02g" 1 $UPF_NUM); do
    sudo ip netns add "${UPFNS}${i}"

    sudo ip link add "veth${i}" type veth peer name "br-veth${i}"
    sudo ip link set "br-veth${i}" up
    sudo ip link set "veth${i}" netns "${UPFNS}${i}"

    sudo ip netns exec "${UPFNS}${i}" ip link set lo up
    sudo ip netns exec "${UPFNS}${i}" ip link set "veth${i}" up
#    sudo ip netns exec "${UPFNS}${i}" ip addr add "10.60.0.1${i}" dev lo
    sudo ip netns exec "${UPFNS}${i}" ip addr add "10.200.200.1${i}/24" dev "veth${i}"

    sudo ip link set "br-veth${i}" master free5gc-br

    if [ ${DUMP_NS} ]; then
        sudo ip netns exec "${UPFNS}${i}" tcpdump -i any -w "${UPFNS}${i}.pcap" &
        sleep 1
        TCPDUMP_PID_[${i}]=$(sudo ip netns pids "${UPFNS}${i}")
    fi

    cd NFs/upf/build && sudo -E ip netns exec "${UPFNS}${i}" ./bin/free5gc-upfd -c "${CONF_DIR}/multiUPF/upfcfg${i}.yaml" &
    sleep 1
done
```