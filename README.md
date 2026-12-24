# my-scripts

个人脚本备份仓库，主要放 Egern / Surge / Quantumult X 用的模块和脚本，方便自己导入和换设备时恢复。

## 模块列表

| 名称 | 说明 | Egern 模块 | Surge 模块 |
| --- | --- | --- | --- |
| 夜未央 | script-response-body 脚本 + MITM | [52ywy.yaml](https://raw.githubusercontent.com/qx802312/my-scripts/main/52ywy.yaml) | — |
| 糖心Vlog | 解锁点播、去广告，域名自动更新 | [tx.yaml](https://raw.githubusercontent.com/qx802312/my-scripts/main/tx.yaml) | [tx.sgmodule](https://raw.githubusercontent.com/qx802312/my-scripts/main/tx.sgmodule) |
| 黄豆短剧VIP解锁 | VIP 解锁 + 去广告 + 完整播放 | [huangdou.yaml](https://raw.githubusercontent.com/qx802312/my-scripts/main/huangdou.yaml) | [huangdou.sgmodule](https://raw.githubusercontent.com/qx802312/my-scripts/main/huangdou.sgmodule) |

夜未央脚本本体：[52ywy.js](https://raw.githubusercontent.com/qx802312/my-scripts/main/52ywy.js)（Quantumult X 重写里引用这个链接）。

## 导入方法

### Egern

在 Egern 里添加远程模块，粘贴上表里对应的 `.yaml` 链接；也可以复制下面的一键导入链接到 Safari 打开：

```text
egern:/modules/new?name=夜未央&url=https://raw.githubusercontent.com/qx802312/my-scripts/main/52ywy.yaml
egern:/modules/new?name=糖心Vlog&url=https://raw.githubusercontent.com/qx802312/my-scripts/main/tx.yaml
egern:/modules/new?name=黄豆短剧VIP解锁&url=https://raw.githubusercontent.com/qx802312/my-scripts/main/huangdou.yaml
```

### Surge

添加模块时粘贴上表里对应的 `.sgmodule` 链接。

### Quantumult X（夜未央）

```text
[rewrite_local]
^https:\/\/miniapp2\.52ywy\.com\/(ywyminiappbot\/(getLatest|getLatestAll|getCategoryVideos|getSearch|series|movies|tv|av|getbloger)|player\/getPlayer)(\?|$) url script-response-body https://raw.githubusercontent.com/qx802312/my-scripts/main/52ywy.js

[mitm]
hostname = miniapp2.52ywy.com
```

## 使用前注意

- 这些模块都依赖 MITM 解密：导入后确认模块开关已开启，且客户端的 MITM 证书已安装并信任，否则不会生效。
- 模块里包含各自的 MITM 域名列表，只对这些域名解密，不要把 MITM 范围开得过大。
- 部分脚本/重写仍指向原作者的服务器（如糖心、黄豆的解析站），原站失效时模块也会失效；本仓库只是转存备份。
- 域名经常更换，模块失效时优先检查是不是域名已更新。

## 来源与说明

- 本仓库为个人备份，脚本版权归原作者所有；如有侵权请联系删除。
- 仅供个人学习交流，请勿用于商业用途；使用后果自负。
