

## 1. Introduce to device

In the Linux kernel, if we want to access or manipulate the connected devices, we must install the device driver in advance.

![](https://i.imgur.com/tlWvSfe.png)


Refer to the picture above, we can find that Linux divided all the devices into 2 types:
- Block Devices
- Character Devices

## 2. Types of Devices

we have already mentioned above, Linux has two major types of devices: Block Devices and Character Devices.

### 2.1 Block Devices

The difference in data transmission between Block devices and Character devices is that Block devices use the fixed-length data frame for transmission and the latter use the non-fixed length data frame.
As for their operation methods of them, it's the same in the user space.

### 2.2 Character Devices

Character devices could be seen as a stream of bytes, it can be accessed just like a file;
Therefore, the Character device driver needs to be responsible for the following operations at least:

- open
- close
- read
- write

In the special cases, it also needs to provide the operation method for ioctl, for the commonly used cases, it has: Text Console and the Serial Ports, those all belong to the streaming structure.

2.3 Check the sample code!

```c
/* In sample.c */
# include <linux/module.h>
# include <linux/kernel.h>
# include <linux/init.h>

static int __init dev_drv_init(void)
{
    pr_info("Initializing the module.\n");
    return 0;
}

static void __exit dev_drv_exit(void)
{
    pr_info("Unloading the module.\n");
    return;
}

module_init(dev_drv_init);
module_exit(dev_drv_exit);

MODULE_LICENSE("GPL");
MODULE_AUTHOR("Ian Chen");
```
The sample code above is a very simple kernel module.
when this module was loaded, It will print the information Initializing the module.
Upon this module was unloaded, it will print the information Unloading the module.

- `module_init()` is used to register the initializer of the module.
- `module_exit()` will wrap the driver clean-up code with cleanup_module() when used with rmmod when the driver is a module.
- `MODULE_LICENSE()` is a macro that allows loadable kernel modules to declare their license to the world.
- `MODULE_AUTHOR()` declares the module's author.
- `pr_info()` would put the message in the system log, which specific path is `/var/log/messages`.

2.4 Compile the sample code

Let's create the makefile for building your module automatically:
```make
KERNEL_DIR := /lib/modules/$(shell uname -r)/build

MODULE_NAME = sample
obj-m := $(MODULE_NAME).o

all:
        make -C $(KERNEL_DIR) M=$(shell pwd) modules
clean:
        make -C $(KERNEL_DIR) M=$(shell pwd) clean
```
After the Makefile was created successfully, we can use the following command for generating your kernel module file sample.ko:
```shell
$ make all
```
Once you changed the source code of the sample module, please remember to clean the kernel module file before re-compilation:
```shell
$ make clean
```
## 3. Network Device Driver Development

The simplest way for the Network Device Driver development is to allocate the network device by invoking alloc_netdev() or alloc_etherdev and create the structure data net_device_ops for hook functions registration.
Upon the device driver was loaded into the Linux kernel, the kernel can manipulate the network devices by invoking the hook functions, that you have written in the module file.

The fundamental network device operations include:

- `ndo_init()` is called once when a network device is registered.
- `ndo_open()`  is called when a network device transitions to the up state.
- `ndo_validate_addr()` is called for testing if the Media Access Control address is valid for the device.
- `ndo_stop()` is called when a network device transitions to the down state.
- `ndo_start_xmit()` is called when a packet needs to be transmitted.

    - NETDEV_TX_OK
    - NETDEV_TX_BUSY

- `ndo_change_mtu()` is called when a user wants to change the Maximum Transfer Unit of a device.
- `ndo_set_mac_address()` is called when the Media Access Control address needs to be changed.

If this interface is not defined, the MAC address can not be changed.

### 3.1 Dummy module

The Dummy module was built in the Linux kernel by default, dummy interface can be used to create a virtual network environment for an end to end testing.
For example, In the disconnected network environment, It only has a loopback address 127.0.0.1 that can be analyzed correctly, other IP addresses are not useable.
Thus, the dummy interface was born for solving this kind of problem.

3.1.1 Usage

Use the following command to create the dummy interface nodelocaldns:
```shell
# ip link adds: add virtual link DEVICE specifies the physical device to act operate on. 
$ sudo ip link add nodelocaldns type dummy
```
The following commands are used to assign an IP Address to a specific interface nodelocaldns:
```shell
$ sudo ip addr add 168.254.10.10 dev nodelocaldns
$ sudo ip addr add 10.20.0.10 dev nodelocaldns
```
After we create the dummy interface successfully, Let's try to ping the IP address which is assigned to the nodelocaldns:
```shell
ping 10.20.0.10
```
When the dummy interface is no longer needed, we can use the following command to delete it:
```shell
$ sudo ip link delete nodelocaldns
```
### 3.1.2 Code Analysis

The source code of the dummy module can be found in the Linux kernel.

In this chapter, we will go through the source code of the dummy module to understand how to develop a network device driver.
```c
module_init(dummy_init_module);
module_exit(dummy_cleanup_module);
MODULE_LICENSE("GPL");
MODULE_ALIAS_RTNL_LINK(DRV_NAME);

The codes above list the initializer, clean-up function, module license, and module aliases.

Let's get into dummy_init_module() and dummy_cleanup_module():

static struct rtnl_link_ops dummy_link_ops __read_mostly = {
	.kind		= DRV_NAME,
	.setup		= dummy_setup,
	.validate	= dummy_validate,
};

// ...

static int __init dummy_init_module(void)
{
	int i, err = 0;

	down_write(&pernet_ops_rwsem);
	rtnl_lock();
	err = __rtnl_link_register(&dummy_link_ops);
	if (err < 0)
		goto out;

	for (i = 0; i < numdummies && !err; i++) {
		err = dummy_init_one();
		cond_resched();
	}
	if (err < 0)
		__rtnl_link_unregister(&dummy_link_ops);

out:
	rtnl_unlock();
	up_write(&pernet_ops_rwsem);

	return err;
}


static void __exit dummy_cleanup_module(void)
{
	rtnl_link_unregister(&dummy_link_ops);
}
```
- Line 9 & 28: using the semaphore to clear the race condition.
- Line 14 & 27: Netlink mutex lock, which is used to protect the list of network devices.
- Line 15: Register dummy_link_ops into rtnl_link.
    - Rtnetlink allows the kernel's routing tables to be read and altered.
    - Rtnetlink maintains the linked list of link_ops, each node can be identified by kind.
    - netdev is just like a customer, it uses a member rtnl_link_ops to establish an association with dummy_link_ops.
    - If any rtnl_link_ops has been deleted within the linked list, and the Linux kernel needs to process every module associated with this operation.

- Line 19 - 22: Dummy module allows users to create several dummies at once:
```c
/* Number of dummy devices to be set up by this module. */
module_param(numdummies, int, 0);
MODULE_PARM_DESC(numdummies, "Number of dummy pseudo devices");

static int __init dummy_init_one(void)
{
    struct net_device *dev_dummy;
    int err;

    dev_dummy = alloc_netdev(0, "dummy%d", NET_NAME_ENUM, dummy_setup);
    if (!dev_dummy)
        return -ENOMEM;

    dev_dummy->rtnl_link_ops = &dummy_link_ops;
    err = register_netdevice(dev_dummy);
    if (err < 0)
        goto err;
    return 0;

err:
    free_netdev(dev_dummy);
    return err;
}
```
Using `alloc_netdev()` to allocate the resources for a network device.

After Allocation succeeds, `register_netdevice()` will be invoked to register the device to the kernel.

Moreover, it also lets dev_dummy create the association with dummy_link_ops.

While we're at it, we have already understood how to allocate and register a network device into the kernel.
Let's continue to trace the function pointers setup and validate:
```c
static void dummy_setup(struct net_device *dev)
{
	ether_setup(dev);

	/* Initialize the device structure. */
	dev->netdev_ops = &dummy_netdev_ops;
	dev->ethtool_ops = &dummy_ethtool_ops;
	dev->needs_free_netdev = true;

	/* Fill in device structure with ethernet-generic values. */
	dev->flags |= IFF_NOARP;
	dev->flags &= ~IFF_MULTICAST;
	dev->priv_flags |= IFF_LIVE_ADDR_CHANGE | IFF_NO_QUEUE;
	dev->features	|= NETIF_F_SG | NETIF_F_FRAGLIST;
	dev->features	|= NETIF_F_GSO_SOFTWARE;
	dev->features	|= NETIF_F_HW_CSUM | NETIF_F_HIGHDMA | NETIF_F_LLTX;
	dev->features	|= NETIF_F_GSO_ENCAP_ALL;
	dev->hw_features |= dev->features;
	dev->hw_enc_features |= dev->features;
	eth_hw_addr_random(dev);

	dev->min_mtu = 0;
	dev->max_mtu = 0;
}

static int dummy_validate(struct nlattr *tb[], struct nlattr *data[],
			  struct netlink_ext_ack *extack)
{
	if (tb[IFLA_ADDRESS]) {
		if (nla_len(tb[IFLA_ADDRESS]) != ETH_ALEN)
			return -EINVAL;
		if (!is_valid_ether_addr(nla_data(tb[IFLA_ADDRESS])))
			return -EADDRNOTAVAIL;
	}
	return 0;
}

dummy_setup() initialize the netdev_ops, dummy_ethtool_ops, and fill the ethernet-generic values.

eth_hw_addr_random() is used to generate a random Ethernet address (MAC) to be used by a net device and set addr_assign_type so the state can be read by sysfs and be used by userspace.

IFLA_ADDRESS is the interface L2 address.

Besides, In the dummy_setup() function, it register the dummy_netdev_ops as operations of netdevice:

static const struct net_device_ops dummy_netdev_ops = {
	.ndo_init		= dummy_dev_init,
	.ndo_uninit		= dummy_dev_uninit,
	.ndo_start_xmit		= dummy_xmit,
	.ndo_validate_addr	= eth_validate_addr,
	.ndo_set_rx_mode	= set_multicast_list,
	.ndo_set_mac_address	= eth_mac_addr,
	.ndo_get_stats64	= dummy_get_stats64,
	.ndo_change_carrier	= dummy_change_carrier,
};

net_device_ops structure illustrates all the operations that can be used when the network device run, worthy of a special mention is the dummy_xmit:

static netdev_tx_t dummy_xmit(struct sk_buff *skb, struct net_device *dev)
{
	dev_lstats_add(dev, skb->len);

	skb_tx_timestamp(skb);
	dev_kfree_skb(skb);
	return NETDEV_TX_OK;
}
```
- `dev_lstats_add()` is used to update the received packet length.
- `skb_tx_timestamp()` is the driver hook for transmitting timestamping, it should be called before giving the sk_buff to the MAC hardware.
- `dev_kfree_skb()` is used to free sk buffer.

### 3.2 What's sk_buff?

sk_buff is the buffer that is be used to transfer the real data through each network layer.

The associated structure is defined in the `include/linux/sk_buff.h` of the Linux Kernel source.
```c
struct sk_buff {
	union {
		struct {
			/* These two members must be first to match sk_buff_head. */
			struct sk_buff		*next;
			struct sk_buff		*prev;

			union {
				struct net_device	*dev;
				/* Some protocols might use this space to store information,
				 * while device pointer would be NULL.
				 * UDP receive path is one user.
				 */
				unsigned long		dev_scratch;
			};
		};
		struct rb_node		rbnode; /* used in netem, ip4 defrag, and tcp stack */
		struct list_head	list;
		struct llist_node	ll_node;
	};

	union {
		struct sock		*sk;
		int			ip_defrag_offset;
	};

	union {
		ktime_t		tstamp;
		u64		skb_mstamp_ns; /* earliest departure time */
	};
	/*
	 * This is the control buffer. It is free to use for every
	 * layer. Please put your private variables there. If you
	 * want to keep them across layers you have to do a skb_clone()
	 * first. This is owned by whoever has the skb queued ATM.
	 */
	char			cb[48] __aligned(8);

	union {
		struct {
			unsigned long	_skb_refdst;
			void		(*destructor)(struct sk_buff *skb);
		};
		struct list_head	tcp_tsorted_anchor;
#ifdef CONFIG_NET_SOCK_MSG
		unsigned long		_sk_redir;
#endif
	};

#if defined(CONFIG_NF_CONNTRACK) || defined(CONFIG_NF_CONNTRACK_MODULE)
	unsigned long		 _nfct;
#endif
	unsigned int		len,
				data_len;
	__u16			mac_len,
				hdr_len;

	/* Following fields are _not_ copied in __copy_skb_header()
	 * Note that queue_mapping is here mostly to fill a hole.
	 */
	__u16			queue_mapping;

/* if you move cloned around you also must adapt those constants */
#ifdef __BIG_ENDIAN_BITFIELD
#define CLONED_MASK	(1 << 7)
#else
#define CLONED_MASK	1
#endif
#define CLONED_OFFSET		offsetof(struct sk_buff, __cloned_offset)

	/* private: */
	__u8			__cloned_offset[0];
	/* public: */
	__u8			cloned:1,
				nohdr:1,
				fclone:2,
				peeked:1,
				head_frag:1,
				pfmemalloc:1,
				pp_recycle:1; /* page_pool recycle indicator */
#ifdef CONFIG_SKB_EXTENSIONS
	__u8			active_extensions;
#endif

	/* Fields enclosed in headers group are copied
	 * using a single memcpy() in __copy_skb_header()
	 */
	struct_group(headers,

	/* private: */
	__u8			__pkt_type_offset[0];
	/* public: */
	__u8			pkt_type:3; /* see PKT_TYPE_MAX */
	__u8			ignore_df:1;
	__u8			nf_trace:1;
	__u8			ip_summed:2;
	__u8			ooo_okay:1;

	__u8			l4_hash:1;
	__u8			sw_hash:1;
	__u8			wifi_acked_valid:1;
	__u8			wifi_acked:1;
	__u8			no_fcs:1;
	/* Indicates the inner headers are valid in the skbuff. */
	__u8			encapsulation:1;
	__u8			encap_hdr_csum:1;
	__u8			csum_valid:1;

	/* private: */
	__u8			__pkt_vlan_present_offset[0];
	/* public: */
	__u8			vlan_present:1;	/* See PKT_VLAN_PRESENT_BIT */
	__u8			csum_complete_sw:1;
	__u8			csum_level:2;
	__u8			dst_pending_confirm:1;
	__u8			mono_delivery_time:1;	/* See SKB_MONO_DELIVERY_TIME_MASK */
#ifdef CONFIG_NET_CLS_ACT
	__u8			tc_skip_classify:1;
	__u8			tc_at_ingress:1;	/* See TC_AT_INGRESS_MASK */
#endif
#ifdef CONFIG_IPV6_NDISC_NODETYPE
	__u8			ndisc_nodetype:2;
#endif

	__u8			ipvs_property:1;
	__u8			inner_protocol_type:1;
	__u8			remcsum_offload:1;
#ifdef CONFIG_NET_SWITCHDEV
	__u8			offload_fwd_mark:1;
	__u8			offload_l3_fwd_mark:1;
#endif
	__u8			redirected:1;
#ifdef CONFIG_NET_REDIRECT
	__u8			from_ingress:1;
#endif
#ifdef CONFIG_NETFILTER_SKIP_EGRESS
	__u8			nf_skip_egress:1;
#endif
#ifdef CONFIG_TLS_DEVICE
	__u8			decrypted:1;
#endif
	__u8			slow_gro:1;
	__u8			csum_not_inet:1;

#ifdef CONFIG_NET_SCHED
	__u16			tc_index;	/* traffic control index */
#endif

	union {
		__wsum		csum;
		struct {
			__u16	csum_start;
			__u16	csum_offset;
		};
	};
	__u32			priority;
	int			skb_iif;
	__u32			hash;
	__be16			vlan_proto;
	__u16			vlan_tci;
#if defined(CONFIG_NET_RX_BUSY_POLL) || defined(CONFIG_XPS)
	union {
		unsigned int	napi_id;
		unsigned int	sender_cpu;
	};
#endif
#ifdef CONFIG_NETWORK_SECMARK
	__u32		secmark;
#endif

	union {
		__u32		mark;
		__u32		reserved_tailroom;
	};

	union {
		__be16		inner_protocol;
		__u8		inner_ipproto;
	};

	__u16			inner_transport_header;
	__u16			inner_network_header;
	__u16			inner_mac_header;

	__be16			protocol;
	__u16			transport_header;
	__u16			network_header;
	__u16			mac_header;

#ifdef CONFIG_KCOV
	u64			kcov_handle;
#endif

	); /* end headers group */

	/* These elements must be at the end, see alloc_skb() for details.  */
	sk_buff_data_t		tail;
	sk_buff_data_t		end;
	unsigned char		*head,
				*data;
	unsigned int		truesize;
	refcount_t		users;

#ifdef CONFIG_SKB_EXTENSIONS
	/* only useable after checking ->active_extensions != 0 */
	struct skb_ext		*extensions;
#endif
};
```
To briefly introduce the sk_buff structure, it includes the various header and the pointers of sk_buff_data:

- transport_header
- network_header
- mac_header
- tail & end

3.2.1 The buffer pointers: head, data, tail and end

![](https://i.imgur.com/EnD4vRt.png)


Those data pointer is used to record the address of the specific data, for example:

- For the transportation layer, the valid data includes its header and user data.

- For the Network layer, it includes its header, transportation header and user data.

- For the data link layer, it includes all of data in the network layer and its own protocol header.

### 3.3 The differences between alloc_netdev() and alloc_etherdev()

The following codes can be found in /net/ethernet/eth.c:

```c
/**
 * alloc_etherdev_mqs - Allocates and sets up an Ethernet device
 * @sizeof_priv: Size of additional driver-private structure to be allocated
 *	for this Ethernet device
 * @txqs: The number of TX queues this device has.
 * @rxqs: The number of RX queues this device has.
 *
 * Fill in the fields of the device structure with Ethernet-generic
 * values. Basically does everything except registering the device.
 *
 * Constructs a new net device, complete with a private data area of
 * size (sizeof_priv).  A 32-byte (not bit) alignment is enforced for
 * this private data area.
 */

struct net_device *alloc_etherdev_mqs(int sizeof_priv, unsigned int txqs,
				      unsigned int rxqs)
{
	return alloc_netdev_mqs(sizeof_priv, "eth%d", NET_NAME_UNKNOWN,
				ether_setup, txqs, rxqs);
}
EXPORT_SYMBOL(alloc_etherdev_mqs);

// ...

/**
 * ether_setup - setup Ethernet network device
 * @dev: network device
 *
 * Fill in the fields of the device structure with Ethernet-generic values.
 */
void ether_setup(struct net_device *dev)
{
	dev->header_ops		= &eth_header_ops;
	dev->type		= ARPHRD_ETHER;
	dev->hard_header_len 	= ETH_HLEN;
	dev->min_header_len	= ETH_HLEN;
	dev->mtu		= ETH_DATA_LEN;
	dev->min_mtu		= ETH_MIN_MTU;
	dev->max_mtu		= ETH_DATA_LEN;
	dev->addr_len		= ETH_ALEN;
	dev->tx_queue_len	= DEFAULT_TX_QUEUE_LEN;
	dev->flags		= IFF_BROADCAST|IFF_MULTICAST;
	dev->priv_flags		|= IFF_TX_SKB_SHARING;

	eth_broadcast_addr(dev->broadcast);

}
EXPORT_SYMBOL(ether_setup);
```

it looks like `alloc_etherdev()` is the higher-level function. when it is invoked during the eth_net device setup, it will pass the special data, which is only can be used in the eth_net device, into `alloc_netdev_mqs()`.

## References

- [Linux identifier search](http://tomoyo.osdn.jp/cgi-bin/lxr/ident?v=linux-5.17.2&a=m68k&i=)
- [netdevice.h](https://github.com/torvalds/linux/blob/master/include/linux/netdevice.h)
- [The Linux driver implementer’s API guide](https://www.kernel.org/doc/html/v4.14/driver-api/basics.html)
- [Linux Kernel（16.1）- Network Device Driver, simple snull.](https://nano-chicken.blogspot.com/2016/02/linux-kernel161-network-device-driver.html?fbclid=IwAR1u8wCu3H_0Q6MH-hvK6jFX-WIAQRCuW7idCftBW54OYXcAfo0eERirGa4)
- [Modern Maker : 從那些 Maker 的大小事看 Linux 核心](https://ithelp.ithome.com.tw/articles/10243519)
- [使用 nlmon 驅動抓取 netlink 報文的原理](https://iter01.com/536593.html)
- [sk_buff 定義及其操作](https://eeepage.info/sk_buff-packet/)