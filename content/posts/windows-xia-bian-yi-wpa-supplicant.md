---
date: '2013-06-15T00:00:00+08:00'
title: Windows 下编译 WPA Supplicant
tags:
- Windows
---

## 下载 WinPcap

下载 `WpdPack_4_0_2.zip`，解压到 `C:\dev\WpdPack`。

## 编译 OpenSSL

1. 下载 `openssl-1.0.1e.tar.gz` 并解压。
2. 在 `\include\openssl\x509v3.h` 中添加：

```c
#ifdef OPENSSL_SYS_WIN32
    /* Under Win32 these are defined in wincrypt.h */
#undef X509_NAME
#undef X509_CERT_PAIR
#undef X509_EXTENSIONS
#endif
```

3. 安装 ActivePerl。
4. 打开 VS 命令提示行，进入 OpenSSL 目录，依次执行：

```bat
perl Configure VC-WIN32 no-asm --prefix=C:\dev\OpenSSL
ms\do_ms
nmake -f ms\ntdll.mak
nmake -f ms\ntdll.mak install
```

## 编译 WPA Supplicant

下载 `wpa_supplicant-0.7.3.tar.gz` 并解压，用 VS2008 打开 `vs2005\wpa_supplicant.sln` 编译即可。

## 问题与解决

- OpenSSL 的宏定义与 VS 的 `wincrypt.h` 冲突，需要按上述方式 `#undef`。
- `wpa_supplicant-2.0` 在 Windows 下编译问题较多，改用 `0.7.3` 版本可顺利编译。
- VS2005 编译时会提示「调试信息损坏，请重新编译模块」，经查是 VS2005 自身 Bug，改用 VS2008 即可。
