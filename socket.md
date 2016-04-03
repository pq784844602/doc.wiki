相关函数：accept, bind, connect, listen

头文件：#include <sys/types.h>   #include <sys/socket.h>

定义函数：int socket(int domain, int type, int protocol);

函数说明：socket()用来建立一个新的socket, 也就是向系统注册, 通知系统建立一通信端口. 参数domain 指定使用何种的地址类型, 完整的定义在/usr/include/bits/socket.h 内, 底下是常见的协议:
   PF_UNIX/PF_LOCAL/AF_UNIX/AF_LOCAL UNIX 进程通信协议
   PF_INET?AF_INET Ipv4 网络协议
   PF_INET6/AF_INET6 Ipv6 网络协议
   PF_IPX/AF_IPX IPX-Novell 协议
   PF_NETLINK/AF_NETLINK 核心用户接口装置
   PF_X25/AF_X25 ITU-T X. 25/ISO-8208 协议
   PF_AX25/AF_AX25 业余无线AX. 25 协议
   PF_ATMPVC/AF_ATMPVC 存取原始 ATM PVCs
   PF_APPLETALK/AF_APPLETALK appletalk (DDP)协议
   PF_PACKET/AF_PACKET 初级封包接口

参数 type 有下列几种数值:
1、SOCK_STREAM 提供双向连续且可信赖的数据流, 即TCP. 支持 OOB 机制, 在所有数据传送前必须使用connect()来建立连线状态.
2、SOCK_DGRAM 使用不连续不可信赖的数据包连接
3、SOCK_SEQPACKET 提供连续可信赖的数据包连接
4、SOCK_RAW 提供原始网络协议存取
5、SOCK_RDM 提供可信赖的数据包连接
6、SOCK_PACKET 提供和网络驱动程序直接通信. protocol 用来指定socket 所使用的传输协议编号, 通常此参考不用管它, 设为0 即可.

返回值：成功则返回socket 处理代码, 失败返回-1.

错误代码：
1、EPROTONOSUPPORT 参数domain 指定的类型不支持参数type 或protocol 指定的协议
2、ENFILE 核心内存不足, 无法建立新的socket 结构
3、EMFILE 进程文件表溢出, 无法再建立新的socket
4、EACCESS 权限不足, 无法建立type 或protocol 指定的协议
5、ENOBUFS/ENOMEM 内存不足
6、EINVAL 参数domain/type/protocol 不合法