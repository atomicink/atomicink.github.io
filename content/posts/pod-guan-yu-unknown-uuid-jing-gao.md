---
date: '2024-03-04T16:39:21+08:00'
title: '解决 CocoaPods 的 unknown UUID 警告'
tags:
- iOS
- 工程效率
---

执行 `pod install` 时遇到如下警告：

```text
[!] `<PBXSourcesBuildPhase UUID=`BC2BAE431A89F1450060D863`>` attempted to initialize an object with an unknown UUID. `38F3FD552A2F25DF00AEAAC4` for attribute: `files`. This can be the result of a merge and the unknown UUID is being discarded.
```

通常是合并 `project.pbxproj` 时产生了残留的无效 UUID。可以通过先清理 CocoaPods 集成痕迹再重新安装来解决：

```bash
pod deintegrate
pod install
```
