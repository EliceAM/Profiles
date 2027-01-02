# 个人适用的Openwrt MosDNS插件V5版本 自定义配置 

MosDNS 监听端口为6353, 设置上游clash 127.0.0.1:7874 和 国内dns缓存服务器smartdns 
打开MosDNS的DNS转发用来作为Dnsmasq的上游

OpenClash 监听端口为7874

不要使用5353端口！！！会与mDNS冲突

OpenClash 不要开启 DNS 劫持，不要绑定网络接口，不需要流量（域名）探测
建议开启路由本机代理指定LAN接口名称

#PTR、黑名单由mosdns的下游的AGH提供
