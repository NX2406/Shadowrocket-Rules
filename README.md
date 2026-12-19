# Shadowrocket 分流配置

[下载 Shadowrocket.conf](https://raw.githubusercontent.com/NX2406/Shadowrocket-Rules/main/Shadowrocket.conf) · [查看更新记录](https://github.com/NX2406/Shadowrocket-Rules/commits/main/Shadowrocket.conf)

## 在 iPhone 上使用

1. 在小火箭的「配置」页保留原配置。已有下方远程地址时，更新对应的 `Shadowrocket.conf` 即可。首次使用时，添加下方地址或扫描二维码。
2. 下载后选中 `Shadowrocket.conf`，选择「使用配置」。首页「全局路由」设为「配置」，选择可用节点并重新连接。
3. 在日志里检查实际命中的规则和出口。若有异常，切回之前保留的配置并重连。

```text
https://raw.githubusercontent.com/NX2406/Shadowrocket-Rules/main/Shadowrocket.conf
```

<img src="./Shadowrocket-URL.png" width="228" alt="Shadowrocket.conf 远程配置地址二维码">

此文件只提供分流规则和基础网络设置。使用前需要已有可用节点。`PROXY` 跟随当前选择的节点，不指定出口地区。远程地址指向 `main` 分支，更新时获取该分支上的版本。

## 匹配顺序

规则从上到下匹配，首条命中即生效。先匹配 Apple 推送域名后缀和 IP 网段，再匹配完整主机和其余域名后缀。具体后缀优先于上级后缀。

| 目标 | 策略 |
| --- | --- |
| Apple 推送通知服务（APNs）的 `push.apple.com` 及其子域名、3 个推送别名和 9 个 IP 网段 | `PROXY` 代理 |
| 已列出的中国内地服务、其他 Apple 基础服务及局域网 | `DIRECT` 直连 |
| 已列出的海外服务和港澳金融、支付及通信服务专属域名 | `PROXY` 代理 |
| 未分类目标 | `GEOIP,CN,DIRECT` 按目标 IP 判断，中国内地直连，其余 `FINAL,PROXY` |

多个 App 共用 iOS 系统推送连接。节点不稳定时，其他 App 的通知也可能延迟。

共 21,763 条规则，含 2,390 个完整主机、19,336 个域名后缀、35 个 IP 网段及 2 条兜底规则。保留系统 DNS 和 IPv6。节点不支持 UDP 时，需走代理的 UDP 流量会被拒绝，可能影响语音和视频。

同一主机供多个 App 共用时，规则无法区分发起方。开发者网站、公开域名清单和应用声明无法涵盖所有请求，CDN、DNS 与 GeoIP 数据也会影响实际结果。

## 版本与来源

| 版本 | 变更 |
| --- | --- |
| 1.1 | Apple 推送改走当前代理节点。新增 1 个域名后缀及 9 个 IP 网段，调整 3 个推送别名。其他分流规则和基础设置不变。 |
| 1.0 | 首次在本仓库发布，包含国内外服务规则、港澳服务单独匹配和按 IP 归属地兜底。 |

规则来源包括 [V2Fly domain-list-community 固定版本](https://github.com/v2fly/domain-list-community/tree/eed93f0164d3309ec4e987dbac484223820e1b14/data)、[Apple 网络端点](https://support.apple.com/zh-cn/101555)、[Apple 推送网段](https://support.apple.com/zh-cn/102266)、[Apple 公开榜单](https://rss.marketingtools.apple.com/)中的应用资料和 [Telegram 公布的网段](https://core.telegram.org/resources/cidr.txt)。V2Fly 的 MIT 许可及版权声明保留在配置内。

`Shadowrocket.conf` 的 SHA-256 校验值为 `cd04f0ca26b8c14b0885cc078f3d446142235afef1d9a7f8d47a0a9405773384`。
