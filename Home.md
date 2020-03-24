关于 TCP 拥塞算法的思考

总结一些线上测试数据，结论如下：

* BBR 针对大 RTT 效果更好
* BBR 针对大数据量传输效果更好

也就是说，如果 HTTP 响应的 Content-Length 能在一个 CWND 之内发送的话，可以选用 cubic 拥塞算法。因为 bbr 使用了 pacing rate 方式进行发包限流，所以在 1 个 CWND 之内的数据包会因为 pacing rate 的引入导致发包间隔比较大。而 cubic 则没有类似问题。

另外，测试数据也发现，如果 RTT 比较小的话，cubic 的表现也是优于 BBR。因此有了以下算法：

```
if content_length <= cwnd * 1500 {
    change_tcp_cong_to(cubic)
} else {
    if rtt > 10ms {
        change_tcp_cong_to(bbr)
    } else {
        change_tcp_cong_to(cubic)
    }
}
```
