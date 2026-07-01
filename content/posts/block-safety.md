---
date: '2026-07-01T14:32:15+08:00'
draft: false
title: 'Objective-C Block 安全使用指南'
tags:
- iOS
- Objective-C
- 内存管理
- 安全防护
---
在 Objective-C 编程中，**调用未初始化或已被释放的 Block（即指针为 `nil` 的 Block）会导致应用程序直接崩溃**。这是一条至关重要的开发红线。

本指南将深入探讨 Block 崩溃的底层原理、开发中的防错规范以及最佳实践。

---

## 核心原则

> **⚠️ 重要：** 在 Objective-C 中，任何 Block 在被调用前，必须且强制进行非空（`nil`）校验。

---

## 1. 为什么调用 `nil` Block 会崩溃？

在 LLVM 编译器底层，Block 实际上被编译为一个 C 语言结构体（其对应的底层结构为 `Block_layout`）。

### Block 底层内存布局 (64位系统)
```c
struct Block_layout {
    void *isa;                         // 偏移量 0 ~ 8 字节，指向 Block 的类对象 (如 _NSConcreteStackBlock)
    volatile int32_t flags;            // 偏移量 8 ~ 12 字节，标识位
    int32_t reserved;                  // 偏移量 12 ~ 16 字节，保留字段
    void (*invoke)(void *, ...);       // 偏移量 16 字节 (即 0x10)，指向 Block 内部代码执行的函数指针
    struct Block_descriptor_1 *descriptor; // 偏移量 24 字节
    // ... 后续为捕获的外部变量
};
```

### 崩溃执行逻辑
当你在代码中直接执行调用时：
```objc
myBlock(arg1, arg2);
```

编译器在编译后，会将其转化为 C 语言风格的结构体成员函数指针调用：
```c
myBlock->invoke(myBlock, arg1, arg2);
```

1. 如果此时 `myBlock` 指针为 `nil`（即 `0x0`）。
2. CPU 会尝试访问结构体中 `invoke` 的地址。由于 `invoke` 位于偏移量 `16`（十六进制 `0x10`）处，CPU 实际上在解引用 `0x0 + 0x10 = 0x10` 的内存地址。
3. 地址 `0x10` 位于系统保留的虚拟内存保护页中。任何对该地址的读写操作都会触发系统的 CPU 保护机制，产生页面失效（Page Fault），并引发 `EXC_BAD_ACCESS (code=1, address=0x10)` 信号，导致 App 闪退。

---

## 2. 安全调用 Block 的三种正确姿势

### 姿势一：常规的非空校验（单线程/局部变量推荐）
如果 Block 是方法的局部变量或者确保不会在多线程中被动态修改，直接进行空值判断：
```objc
if (handler) {
    handler(response, nil);
}
```

---

### 姿势二：多线程安全的本地局部拷贝（属性/成员变量推荐）
如果 Block 是类的一个属性（例如 `self.completionBlock`），并且可能在多线程中被修改或在执行期间被其他线程置空：

> **⚠️ 注意（多线程安全隐患）：** 仅使用 `if (self.completionBlock)` 进行校验是不安全的。在多线程环境下，可能在 `if` 校验通过后，其他线程立即执行了 `self.completionBlock = nil`，此时再调用依然会崩溃。

**推荐的线程安全写法：**
```objc
// 1. 将 Block 赋给一个局部变量（这会在栈上持有该 Block，保证其生命周期）
MyCallbackBlock localBlock = self.completionBlock;

// 2. 对局部变量进行非空校验并执行
if (localBlock) {
    localBlock(data);
}
```

---

### 姿势三：使用防御性宏定义（工程提效推荐）
在大型项目工程中，为了避免开发者由于遗忘导致疏漏，可以全局定义一个防御性宏：
```objc
/**
 安全地调用 Block
 */
#define BLOCK_SAFE_RUN(block, ...) \
    do { \
        __typeof__(block) localBlock = (block); \
        if (localBlock) { \
            localBlock(__VA_ARGS__); \
        } \
    } while (0)
```
或者一个简单直观的常用形式（但注意此形式在多线程环境下可能由于多次评估属性而存在被其他线程置空的安全隐患）：
```objc
#define CT_BLOCK_EXEC(block, ...) if (block) { block(__VA_ARGS__); }
```

---

## 3. Block 的声明与内存管理规范

### 声明属性必须使用 `copy`
Block 创建时默认在栈上，为了在作用域外使用，需要将其拷贝到堆上。
```objc
// 错误示范：使用 strong 可能导致栈上 Block 因作用域结束而被提前销毁，变成野指针
@property (nonatomic, strong) MyBlock completionBlock; 

// 正确示范
@property (nonatomic, copy) MyBlock completionBlock;
```
*注：在 ARC 环境下，虽然很多情况下编译器会自动帮我们把 Block 从栈 copy 到堆，但声明属性时依然规范要求显式使用 `copy`。*

### 避免强引用循环 (Retain Cycle)
如果 Block 内部持有了当前控制器 `self`，而控制器又持有了 Block 属性，就会导致内存泄漏。
```objc
__weak typeof(self) weakSelf = self;
self.completionBlock = ^{
    __strong typeof(weakSelf) strongSelf = weakSelf;
    if (!strongSelf) return; // 确保 self 没有被提前释放
    
    [strongSelf doSomething];
};
```

---

## 总结防错清单 (Checklist)

- [ ] 只要有 Block 调用，前面是否加了 `if (handler)` 或 `if (block)` 判断？
- [ ] 属性声明的 Block 是否使用的是 `copy` 修饰符？
- [ ] 异步/延迟回调 of Block 内部是否使用了 `weakSelf` 弱引用，并加了 `strongSelf` 保护？
- [ ] 多线程并发调用类属性的 Block 时，是否将其先赋值给了局部变量（`localBlock = self.myBlock`）再做非空校验与调用？
