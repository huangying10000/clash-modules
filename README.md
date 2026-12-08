# clash-modules

Simmons 的 Clash 模块仓库，专门存放 Clash（clash.md 那个 App，iOS 1.0.13 / macOS 1.0.15 起支持模块）可直接导入的模块文件。

模块对所有配置生效。需要改写 HTTPS 内容的模块，要先在模块页安装并信任证书、打开「HTTPS 解密」才会生效。

## 模块列表

| 模块 | 说明 | 安装 |
| --- | --- | --- |
| YouTube 去广告 | 屏蔽视频 / 瀑布流 / 搜索 / 播放页 / 短视频及贴片广告，附带自动 PiP、后台播放、自动翻译。不适用于 YouTube Premium | [在 Clash 中添加](clash://install-module?url=https%3A%2F%2Fraw.githubusercontent.com%2Fhuangying10000%2Fclash-modules%2Fmain%2Fmodules%2FYouTubeAds.txt) 或复制模块链接手动添加 |

模块链接：

```
https://raw.githubusercontent.com/huangying10000/clash-modules/main/modules/YouTubeAds.txt
```

## YouTube 去广告

- 来源：[ddgksf2013/Rewrite](https://github.com/ddgksf2013/Rewrite) 的 `AdBlock/YoutubeAds.conf`（Quantumult X 格式，更新时间 2025-03-09）
- 原作者：@DivineEngine、@app2smile、@Maasea、@VirgilClyne
- 响应脚本：仍引用 Maasea 原版 `youtube.response.js`，未改动、未自托管

转写时做的格式对应：

| 原 QX 写法 | Clash 模块写法 |
| --- | --- |
| `url 302 $1$2$3` | `[URL Rewrite]` 里 `正则 $1$2$3 302` |
| `url reject-200` | `[Map Local]` 里 `data-type=text data="" status-code=200`（不发请求，直接回空 200，语义等价） |
| `url script-response-body <脚本>` | `[Script]` 里 `type=http-response, pattern=…, requires-body=true, script-path=<脚本>` |
| `hostname = …` | `[MITM]` 里 `hostname = %APPEND% …`（不写 `%APPEND%` 会覆盖其他模块的解密范围） |
| `udp_drop_list=443` 的提醒 | `[Rule]` 里两条逻辑规则，只拦 `googlevideo.com` 与 `youtubei.googleapis.com` 的 UDP，避免 QUIC 绕过解密；若在模块详情进了「已跳过」，删掉这两行即可，其余照常生效 |
