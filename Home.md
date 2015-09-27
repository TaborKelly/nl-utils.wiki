#### [nlmsghdr](http://lxr.free-electrons.com/source/include/net/netlink.h)
field       | size | description
------------| ---- | ------------
nlmsg_len   |  u32 | Length of message including header
nlmsg_type  |  u16 | Message content
nlmsg_flags |  u16 | Additional flags
nlmsg_seq   |  u32 | Sequence number
nlmsg_pid   |  u32 | Sending process port ID
