---
date: '2015-10-31T00:00:00+08:00'
title: 命令行打包ipa
tags:
- iOS
- xcodebuild
- 自动化打包
- CI/CD
---

入职新公司，公司的自动打包环境最近出问题了，只好手动打包，原命令如下：

```bash
# 1. 编译并生成 xcarchive
xcodebuild -scheme <scheme名> -sdk iphoneos -configuration AppStoreDistribution archive -archivePath $PWD/build/<app名>.xcarchive

# 2. 导出 ipa（已过期）
xcodebuild -exportArchive -archivePath $PWD/build/<app名>.xcarchive -exportPath $PWD/build -exportProvisioningProfile "Provisioning名"
```

> **注意：** 以前流行的 `xcrun PackageApplication` 现在已彻底无法使用。

---

### ⚠️ 现代 Xcode (Xcode 9+) 的更新补充

上述第二步中使用 `-exportProvisioningProfile` 参数导出的方式在较新版本的 Xcode 中已被正式废弃。直接运行会报错：
`error: -exportArchive: -exportProvisioningProfile is incompatible with -exportOptionsPlist.`

现代的 `xcodebuild` 导出命令要求必须通过 `-exportOptionsPlist` 传入一个配置 `ExportOptions.plist` 文件。

#### 现代命令行打包流程：

**第一步：生成 xcarchive 归档文件**
```bash
xcodebuild archive \
  -workspace YourProject.xcworkspace \
  -scheme YourScheme \
  -configuration Release \
  -archivePath ./build/YourApp.xcarchive
```
*(如果项目使用的是 Project 而非 Workspace，可将 `-workspace` 替换为 `-project`)*

**第二步：配置 ExportOptions.plist**
在项目目录下创建一个名为 `ExportOptions.plist` 的文件（可以在 Xcode 中通过手动导出一次 ipa 来自动获取最新的 plist，或手动编写），示例如下：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>method</key>
    <string>app-store</string> <!-- 可选值: app-store, ad-hoc, enterprise, development -->
    <key>teamID</key>
    <string>YOUR_TEAM_ID</string>
    <key>compileBitcode</key>
    <false/>
    <key>signingStyle</key>
    <string>manual</string> <!-- manual 手动签名, automatic 自动签名 -->
    <key>provisioningProfiles</key>
    <dict>
        <key>com.yourcompany.app</key>
        <string>Your_AppStore_Provisioning_Profile_Name</string>
    </dict>
</dict>
</dict>
</plist>
```

**第三步：使用 -exportOptionsPlist 导出 ipa**
```bash
xcodebuild -exportArchive \
  -archivePath ./build/YourApp.xcarchive \
  -exportPath ./build/ipa_output \
  -exportOptionsPlist ./ExportOptions.plist
```

通过这种方式，打包脚本能够更加灵活、统一地管理不同渠道（App Store, Ad-Hoc 等）的证书配置和编译选项。
