# Chennai Anywhere 模块仓库

由 Chennai 代为打理的 Anywhere 远程模块，订阅刷新即同步更新。仅含域名规则与脚本，不含节点与订阅信息。

## 模块订阅

| 模块 | 作用 | 订阅地址 |
| --- | --- | --- |
| Chennai 分流规则 | 由 Shadowrocket v30 转换的 11 个分流集（AI/身份/影音/社交/直连/拒绝等） | https://raw.githubusercontent.com/hdjdjhsj/anywhere-rules/main/chennai.amod |
| Chennai 去广告 | 广告 SDK 域名拒绝 + 各 App 开屏/弹窗 MITM 拦截 | https://raw.githubusercontent.com/hdjdjhsj/anywhere-rules/main/adblock.amod |
| Chennai 内容净化 | 21 个 App 信息流净化（带货/引流/广告卡片） | https://raw.githubusercontent.com/hdjdjhsj/anywhere-rules/main/purify.amod |
| Chennai 节点巡检 | 东京/纽约/香港三地出口探针集 | https://raw.githubusercontent.com/hdjdjhsj/anywhere-rules/main/health.amod |

## 一键添加（深链）

- 分流：`anywhere://add-module?link=https://raw.githubusercontent.com/hdjdjhsj/anywhere-rules/main/chennai.amod`
- 去广告：`anywhere://add-module?link=https://raw.githubusercontent.com/hdjdjhsj/anywhere-rules/main/adblock.amod`
- 净化：`anywhere://add-module?link=https://raw.githubusercontent.com/hdjdjhsj/anywhere-rules/main/purify.amod`
- 巡检：`anywhere://add-module?link=https://raw.githubusercontent.com/hdjdjhsj/anywhere-rules/main/health.amod`

## 维护原则

- MITM 白名单与拒绝名单永不重叠（Anywhere 对 MITM 域名豁免路由拒绝）。
- 每 App 独立规则集与开关，失败开放（广告回来、App 不坏）。
- 更新后在 Anywhere 内刷新对应模块即可；删掉重加可能需要重新选节点。
