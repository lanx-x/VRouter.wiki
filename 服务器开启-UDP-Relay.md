如果你需要使用"转发 DNS 查询"以及"转发 UDP 流量"的功能, 请先确认你的 ss-server 开启了 UDP Relay, 以 [shadowsocks-libev](https://github.com/shadowsocks/shadowsocks-libev/blob/master/doc/shadowsocks-libev.asciidoc) 为例

- 方法1: 在命令行启动时加上 `-u` 参数
- 方法2: 在配置文件中添加`"mode": "tcp_and_udp"`
- 验证:
```bash
➜  ~ netstat -nl

udp        0      0 0.0.0.0:8989           0.0.0.0:*
```

并确保防火墙放行了 ss-server 端口的 UDP 数据, 以 iptables 为例:
```bash
iptables -A INPUT -p udp --dport 8989 -j ACCEPT
```
