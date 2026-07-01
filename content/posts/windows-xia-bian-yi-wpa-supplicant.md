---
date: '2013-06-15T00:00:00+08:00'
title: Windows下编译WPA Supplicant
tags:
- Windows
- 编译构建
- 网络安全
---
# 下载WinPcap
下载`WpdPack_4_0_2.zip`，解压到`C:\dev\WpdPack`。

# 编译OpenSSL
1. 下载`openssl-1.0.1e.tar.gz`并解压。
2. 在`\include\openssl\x509v3.h`里添加：
```
#ifdef OPENSSL_SYS_WIN32
    /* Under Win32 these are defined in wincrypt.h */  
#undef X509_NAME
#undef X509_CERT_PAIR
#undef X509_EXTENSIONS
#endif
```
3. 安装ActivePerl
4. 打开VS命令提示行，进入OpenSSL路径，依次输入以下命令：
```
perl Configure VC-WIN32 no-asm --prefix= C:\dev\OpenSSL
ms\do_ms
nmake -f ms\ntdll.mak
nmake -f ms\ntdll.mak install
```

# 编译WPA Supplicant
下载`wpa_supplicant-0.7.3.tar.gz`并解压。
用VS2008打开`vs2005\wpa_supplicant.sln`，编译即可。

# 问题与解决
OpenSSL的宏定义和VS的wincrypt.h的宏定义冲突，需要按上述方法取消宏定义。
wpa_supplicant-2.0在Windows下编译有很多问题，用0.7.3版可以编译。
VS2005在编译时会提示“调试信息损坏,请重新编译模块”，经查询是VS2005自身的bug，改用VS2008可编译。