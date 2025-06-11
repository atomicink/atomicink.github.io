---
date: '2015-10-31T00:00:00+08:00'
title: 命令行打包ipa
tags:
- iOS
---
入职新公司，公司的自动打包环境最近出问题了，只好手动打包，命令如下：
```
xcodebuild -scheme scheme名 -sdk iphoneos -configuration AppStoreDistribution archive -archivePath $PWD/build/app名.xcarchive
xcodebuild -exportArchive -archivePath $PWD/build/app名.xcarchive -exportPath $PWD/build -exportProvisioningProfile "Provisioning名"
```
注意：以前流行的xcrun PackageApplication现在是无法使用的。

