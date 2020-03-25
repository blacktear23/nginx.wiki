# 新增的 nginx 变量：

http 模块：

* $tcp_cong: TCP 拥塞算法
* $tcpinfo_total_retrans: TCP 重传数量
* $tcpinfo_c_rtt: 发送响应前，TCP 的 SRTT
* $tcpinfo_c_rtt_var: 发送响应前，TCP 的 RTT 变化量
* $tcpinfo_c_total_retrans: 发送响应前，TCP 的重传数量

stream 模块：

* $tcpinfo_rtt: TCP 的 SRTT
* $tcpinfo_rtt_var: TCP 的 RTT 变化量
* $tcpinfo_total_retrans: TCP 重传数量
* $tcpinfo_snd_cwnd: TCP 发送窗口大小
* $tcpinfo_rcv_space: TCP 接收缓冲大小
* $tcpinfo_c_rtt: 建立连接后，TCP 的 SRTT
* $tcpinfo_c_rtt_var: 建立连接后，TCP 的 RTT 变化量
* $tcpinfo_c_total_retrans: 建立连接后，TCP 的重传数量
* $tcpinfo_up_rtt: upstream 的 TCP 连接 SRTT
* $tcpinfo_up_rttvar: upstream 的 TCP 连接的 SRTT 变化量
* $tcpinfo_up_snd_cwnd: upstream 的 TCP 发送窗口大小
* $tcpinfo_up_rcv_space: upstream 的 TCP 接收缓冲大小
* $tcpinfo_up_total_retrans: upstream 的 TCP 重传数量

# 新增的 Nginx Directive

```
tcp_cong_select on|off;  
功能：启用或关闭智能 TCP 拥塞算法选择。
默认：off
上下文：http, server, location
```
