---
date: '2024-06-04T16:37:02+08:00'
title: ijkplayer iOS设置代理
tags:
- iOS
---
```
    IJKFFOptions *op = [IJKFFOptions optionsByDefault];
    [op setFormatOptionValue:@"http://127.0.0.1:80" forKey:@"http_proxy"];
```
