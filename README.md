# loon-rules

Loon 自用分流规则，按用途分组。策略在 Loon 配置的「远程规则」里指定：

| 文件 | 策略 | 内容 |
|---|---|---|
| UK.lsr | 英国家宽 | VOXI Wi-Fi Calling、Kraken/Krak |
| Direct.lsr | DIRECT | 豆包、微信/QQ、NGA、Club Sim、Tailscale、甲骨文注册 |
| Fallback.lsr | 兜底后备策略 | dns.google、Emby、Instagram、Facebook 图片 |
| Global.lsr | 全球手动策略 | GitHub、X 图片视频 |
| Finance.lsr | AI专线 | PayPal/Stripe、嘉信、Wise、iFAST、盈透 IBKR |
| AI.lsr | AI专线 | AI 服务、Google/YouTube、X/Meta、IP 检测 |
| Taiwan.lsr | 台湾手动策略 | Bybit、币安、OKX |

顺序要求：Fallback 必须排在 AI 前面（dns.google 要先于 google 匹配）；这些卡片都要排在 adrules 等订阅规则上面。
