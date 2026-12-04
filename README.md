第一步:花小钱"买周期”。先正常花$2.89订阅一个极其便宜的组合套餐(30GB+Gmail专业版插件)。这一步完全合法，目的是让Google Play系统给当前账号签发一个为期1个月(到2027年1月1日)的有效付费计费周期。
第二步:利用WITHOUT_PRORATION强行替换升级。在Google Play计费接口(Play Billing)中，当用户从低价订阅升级到高价订阅时，系统支持多种“按比例计费/替换模式(Replacement Mode)”。其中有一种模式叫WITHOUT_PRORATION(不按比例收费):
它的规则是:新权益(Google AIUItra 30 TB)立刻生效，当前计费周期的结束日期(2027年1月1日)保持不
变，但今天不补收任何差价，等到下个周期续费时再按新价格($199.99)扣款。第三步:立刻取消续订。升级成功后，权益已经变成了30TBUItra，且因为今天不需要补差价，账单依然停留在最初的$2.89。此时只要手工点击取消续订(即图1中的Canceled状态)，就能白白用完这一个月的UItra 30 TB，且永远不会触发下个月的$199.99扣款。正常情况下，GoogleOne客户端在用户从低价套餐升级到高阶套餐时，前端会强制指定CHARGE PRORATED.PRICE(立即补收差价)或WITH TIME_PRORATION(按剩余价值折算缩短天数，比如$2.89折算成UItra只能用几小时)。但如果后端接口没有严格锁定允许的替换模式，操作者通过客户端Hook或改包，把升级请求里的替换模式强行改成 WITHOUT_PRORATION，把原本的Gmail专业版插件替换成Google AIUItra(30TB)，就能完全绕开“有没有免费试用"的限制--哪怕Google停掉了全球所有的0元试用活动，只要这个“无差价升级"的逻辑漏洞没堵上，就能用几美元的成本卡出一个月的高阶会员。
# Google One 多商品订阅链路 · 复现笔记

> **免责声明**：本项目为技术研究与排错记录，仅适用于你本人拥有的账号与合规支付方式。文中行为都是特定时间点的实测结果，平台策略随时可能变化。不鼓励也不授权任何违反服务条款的使用方式，作者不对使用后果承担责任。不同意请立即停止阅读。

围绕 Google Play 多商品订阅（基础项 + 附加项）的链路研究：
从低价组合起步，通过 item 级换购把计划项换成高阶项，最后移除基础项使权益真正生效。

## 下载

不想 clone 就直接拿发行版：

| 包 | 内容 |
|---|---|
| [g1-tool-v0.1.0.zip](https://github.com/RX-003/g1-multiline-research/releases/download/v0.1.0/g1-tool-v0.1.0.zip) | 控制台工具（Windows）：3 个入口 + 18 个脚本 + 说明 + 状态文件示例 |
| [g1-docs-v0.1.0.zip](https://github.com/RX-003/g1-multiline-research/releases/download/v0.1.0/g1-docs-v0.1.0.zip) | 操作手册 + 踩坑清单，纯文本 |

其他版本见 [Releases](https://github.com/RX-003/g1-multiline-research/releases)。`module_910.apk` 没放进包里，怎么准备写在包内 `modules/HOWTO.txt`。

## 内容

| 文件 | 用途 |
| --- | --- |
| [docs/RUNBOOK.md](docs/RUNBOOK.md) | 操作手册：环境自检 → 资格闸门 → 三阶段下单 → 权益验证 → 故障处理 |
| [docs/PITFALLS.md](docs/PITFALLS.md) | 踩坑清单：现象 / 根因 / 处理 |
| [tool/](tool/) | Windows 控制台工具：菜单 / 单步注入 / 自检 / 状态同步 / 稳定验证 |
| [scripts/selfcheck.sh](scripts/selfcheck.sh) | 环境自检命令集 |

## 怎么用

- 要跑链路：把 `docs/RUNBOOK.md` 从头走一遍，闸门不过就别往下
- 要真操作：`tool/` 双击 `start.cmd`，装法和前提见 [tool/README.md](tool/README.md)
- 自己排错：查 `docs/PITFALLS.md` 的现象对照表

## 三条最重要的结论

1. Play 显示有高阶订阅 **不等于**权益已开通，唯一判据是 Google One 应用首页的「当前方案」
2. 基础项不移除，权益不生效——会员等级按订阅的基础项判定
3. 第三步的顺序是**先在 Play 关掉「自动续费」（取消订阅）再拉起收银台**；顺序反了会 `responseCode 6`、收银台秒退

## License

MIT
