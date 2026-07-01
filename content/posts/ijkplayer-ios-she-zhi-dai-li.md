---
date: '2024-06-04T16:37:02+08:00'
title: ijkplayer iOS设置代理
tags:
- iOS
- ijkplayer
- 音视频
- 开发调试
---

在使用 `ijkplayer` 进行 iOS 端视频播放器开发时，我们有时会遇到需要通过代理服务器加载视频流的场景。例如：

1. **开发调试与抓包**：使用 Charles 或 Fiddler 等抓包工具拦截并分析视频流的请求与响应。
2. **网络限制与加速**：在受限的网络环境下，必须通过特定的代理服务器才能访问视频源。

在 `ijkplayer` 中，我们可以通过配置 `IJKFFOptions` 来轻松实现代理的设置。

### 配置方法

在初始化 `IJKFFMoviePlayerController` 之前，通过 `IJKFFOptions` 设置 `format` 选项中的 `http_proxy` 键值：

```objc
// 1. 创建默认性配置对象
IJKFFOptions *options = [IJKFFOptions optionsByDefault];

// 2. 设置 HTTP 代理地址
// 格式通常为 @"http://IP:PORT" 或 @"http://username:password@IP:PORT"
[options setFormatOptionValue:@"http://127.0.0.1:8080" forKey:@"http_proxy"];

// 3. 使用配置好的 options 初始化播放器
self.player = [[IJKFFMoviePlayerController alloc] initWithContentURL:videoURL withOptions:options];
```

### 注意事项

* **本地调试 (Loopback Address)**：如果在模拟器上调试并使用本地抓包工具，可以使用 `http://127.0.0.1:端口号`。
* **真机调试 (LAN IP)**：如果是真机调试，`127.0.0.1` 会指向手机自身，导致代理失效。此时应将代理地址设为电脑在局域网中的真实 IP 地址（例如 `http://192.168.1.100:8888`），并确保手机和电脑处于同一 Wi-Fi 网络下。
* **HTTPS 支持**：如果视频源是 HTTPS 协议，请确认你的代理工具已配置好相应的 SSL 证书信任。
