When reading pcap files every packet starts with a SLL Cooked Header which is in Big Endian.

#### [SLL Cooked Header](http://www.tcpdump.org/linktypes/LINKTYPE_LINUX_SLL.html)
field          | size | description
------------   | ---- | ------------
header_type    |  u32 | 
arphdr_type    |  u16 | 
address_length |  u16 | 
address       |  u8[8] | 
protocol_type  |  u32 | NETLINK_ROUTE .. NETLINK_INET_DIAG

Next comes the nlmsghdr which is Native Endian.

#### [nlmsghdr](http://lxr.free-electrons.com/source/include/net/netlink.h)
field       | size | description
------------| ---- | ------------
nlmsg_len   |  u32 | Length of message including header
nlmsg_type  |  u16 | Message content
nlmsg_flags |  u16 | Additional flags
nlmsg_seq   |  u32 | Sequence number
nlmsg_pid   |  u32 | Sending process port ID
