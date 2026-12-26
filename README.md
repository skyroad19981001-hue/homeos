# homeos
HomeOS N150 适配版(自用)
HomeLab OS N150 适配版
基于 imetn/homelab-os 修改，适配以下拓扑：
N150 迷你主机，iStoreOS 25.12.7
WAN: eth1，DHCP（上级主路由分配，非 PPPoE 拨号）
LAN: br-lan 192.168.100.1，eth0 有线口 + 本机 5G WiFi（phy0-ap0）
代理: OpenClash（mihomo alpha-smart），非 Nikki
入口: Cloudflare Tunnel 指 127.0.0.1:4180，不用 Caddy
WAN 识别 eth1/DHCP，私网 WAN IP 正常显示
本机 WiFi 终端识别（iw station dump），不再全显示有线
OpenClash API 读取，密钥从数据目录 agent.env 读
流量地区归属读 OpenClash 的 GeoIP.dat
CF 隧道访问放行（本机转发），控制台密码保护不变
测速错误透传、超时放宽、失败换服务器
安装
试运行模式：二进制放数据目录，不下发设备管控、不开救援页，只读监控。
mkdir -p /ext_overlay/apps/hl-home
tar xzf homelab-os-n150-final.tar.gz -C /ext_overlay/apps
cp /ext_overlay/apps/hl-home/homelab-agent.init /etc/init.d/homelab-agent
chmod +x /ext_overlay/apps/hl-home/homelab-agent /etc/init.d/homelab-agent
/etc/init.d/homelab-agent enable
/etc/init.d/homelab-agent start
首次需设置控制台密码、site.json（域名/LAN 网段）和 agent.env（MIHOMO_SECRET）。
说明
风扇无转速传感器，页面转速为温度推算
