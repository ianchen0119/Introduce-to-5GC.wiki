在 free5GC 的[官方教學](https://www.free5gc.org/installations/stage-3-free5gc-install-tw/)中有一個很重要的部分：
```
sudo sysctl -w net.ipv4.ip_forward=1
sudo iptables -t nat -A POSTROUTING -o enp0s3 -j MASQUERADE
sudo systemctl stop ufw
```
透過上面所列出的命令將運行核心網路的機器變成一台 Linux router，這樣核心網路才有能力轉送來自 UE 的 uplink data。

## 進入正題

### 複習：IP 與 netmask
IP 位址是由 Internet Assigned Numbers Authority（IANA）分配各個國家與單位，在台灣是由 TWNIC 進行 IP 的管理。
一般來說，IP 可以分成三大類：
#### Class A（255.0.0.0）
範圍從 0.0.0.0 到 127.255.255.255，第一個位元組由 IANA 分配，後面的三個位元組可以自行管理。
假設某單位分配到 Class A IP 為 56.x.x.x，那麼它們一共有 256 x 256 x 256 數量的 IP 可以使用。
#### Class B（255.255.0.0）
#### Class C（255.255.255.0）

### 觀察路由表
在 Linux 作業系統上，我們可以使用以下命令去觀察系統的 kernel routing table：
```
route -n
```

如果要新增一個路由表，可以使用 `route`：
```
sudo route add -net 0.0.0.0 gw 192.168.0.33 netmask 128.0.0.0 dev enp01
```

```
sudo route del -net 0.0.0.0 gw 192.168.0.33 netmask 128.0.0.0 dev enp01
```
