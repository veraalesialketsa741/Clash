# Clash 模块

Stash 覆写转换来的 Surge 模块 (`.sgmodule`), 供 Clash 系客户端导入。

## 模块

| 模块 | 说明 | 导入链接 |
| --- | --- | --- |
| YouTube 去广告增强版 | YouTube 去广告与增强, 12 项原生参数 | [YouTube-ADBlock-Enhanced.sgmodule](https://raw.githubusercontent.com/veraalesialketsa741/Clash/main/YouTube-ADBlock-Enhanced.sgmodule) |

来源: [your98k/Rule-Hub](https://github.com/your98k/Rule-Hub) 的 Stash 覆写
`YouTube-ADBlock-Enhanced.stoverride` v1.3.4, 5 个脚本逻辑原样拆出,
仅把默认参数写进各脚本顶部的 `__CLASH_DEFAULT_ARGS` (与原覆写默认值一致)。

## 能用在哪

- **Clash (iOS 版)**: 模块页 → 添加模块 → 粘贴上面 Raw 链接, 它认 `.sgmodule` 格式。
- **FlClash (Concord 内核) / Surge / Shadowrocket**: 同样直接导入 `.sgmodule`。
- **不适用**: 纯 Mihomo 内核的客户端 (Clash Verge / Clash Meta for Android /
  OpenClash 等) —— Mihomo 内核本身没有 MITM 解密和改响应体的能力, 这个模块跑不起来。

## 使用前

1. 在客户端里安装并信任 CA 证书 (iOS: 设置 → 通用 → 关于本机 → 证书信任设置里打开完全信任)。
2. 打开 MITM、Rewrite、Scripting 三个总开关。
3. 导入模块并启用, 彻底退出 YouTube App 再重开。

## 默认参数 (与原覆写一致)

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| homeFeedPatch | 开 | 首页信息流补强, 清理 Sponsored 广告 |
| captionLang | 简体中文 | 字幕翻译语言 |
| lyricLang | 关闭 | YouTube Music 歌词翻译 |
| autoHd / blockAi / blockGames / blockShorts / blockStore / blockUpload / blockVerticalLive / jumpAhead / onTheGo | 全部关闭 | 自动最高画质、隐藏智能助手/游戏/短片按钮/商品橱窗/上传按钮/竖屏直播、精彩跳转、通勤模式 |

改默认开关: 编辑 `scripts/` 下对应脚本顶部的 `__CLASH_DEFAULT_ARGS` 即可,
不用动模块文件。

## 转换细节

- `[MITM]`: 原覆写 `rr*.googlevideo.com` 改成 `*.googlevideo.com` (Surge/Clash 的通配写法),
  其余三个域名不变。
- `[Rule]`: 原覆写 `AND,((DOMAIN,youtubei.googleapis.com),(PROTOCOL,QUIC)),REJECT` 原样保留,
  用于逼 QUIC 流量走 TCP; 个别客户端若报该规则不支持会被跳过, 不影响主功能。
- `[URL Rewrite]`: 原覆写 mock 的两条广告统计地址改成 `- reject-404`。
- `[Script]`: 5 条脚本, `requires-body=1, binary-body-mode=1, max-size=0`,
  脚本地址用 jsDelivr 按 commit 锁死 (`@f71a298`), 避免 `@main` 漂移。
- 未在真机上验证过 Clash 端的实际去广告效果, 以装上后的实测为准。
