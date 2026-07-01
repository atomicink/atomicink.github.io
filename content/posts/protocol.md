---
date: '2025-04-02T16:45:42+08:00'
title: iOS 架构设计：面向接口 (Protocol) 的开发思维养成
tags:
- iOS
- Objective-C
- 架构设计
- 设计模式
---

在 iOS 开发中，许多开发者都会遇到一种奇怪的现象：明明熟悉 `Protocol`（协议）的语法，甚至能熟练背诵“代理模式”，但在实际编写业务代码时，第一反应往往是写出一堆 `if-else` 或 `isKindOfClass:`，很难自发地想到用 `Protocol` 来进行抽象解耦。

这种“知道却想不起来用”的现象，本质上是**具体实现思维**与**面向接口设计思维**之间的断层。本文将分析这其中的思维误区，并探讨如何建立起自然的 `Protocol` 行为抽象直觉。

---

## 1. 为什么我们想不起使用 Protocol？

### 1.1 惯性思维与过度关注细节
在面临紧急的业务迭代时，大脑倾向于调用最直接、最不需要额外设计的调用链。例如：
*   **直觉思维**：“我需要在这个方法里判断不同的控制器类型，然后执行对应的分享次数增加。” -> “用 `isKindOfClass:` 判断类型吧，直接写 `if-else` 最快。”
*   这种路径虽然简单，却忽略了对共同行为的抽象，属于典型的**面向实现编程**。

### 1.2 缺乏对设计原则的敏感度
`Protocol` 的本质是**行为约定**。如果不理解设计模式中的解耦价值，就会把 `Protocol` 矮化为“仅仅是声明方法的列表”，在需要跨模块通信、消除组件耦合时，自然无法主动想到利用它作为架构设计的工具。

---

## 2. 如何培养「用 Protocol」的抽象直觉？

要将 `Protocol` 融入日常编码的肌肉记忆中，可以强制自己建立以下几个“条件反射”：

### 2.1 警惕 `isKindOfClass:` 和 `respondsToSelector:`
如果在业务代码中，频繁出现针对不同类的类型判断或选择器响应探测，这就说明代码已经存在了高耦合的隐患。

*   **重构前（面向具体类）**：
    ```objc
    // Helper 内部需要引入具体控制器的头文件，违反了开闭原则（OCP）
    if ([viewController isKindOfClass:[NewsDetailViewController class]]) {
        [(NewsDetailViewController *)viewController incrementShareCount];
    } else if ([viewController isKindOfClass:[DramaPlayerViewController class]]) {
        [(DramaPlayerViewController *)viewController incrementShareCount];
    }
    ```

*   **重构后（面向协议）**：
    定义一个表达“可增加分享计数行为”的协议：
    ```objc
    @protocol ShareCountIncrementable <NSObject>
    - (void)incrementShareCount;
    @end
    ```
    让所有需要该功能的控制器都遵守该协议，Helper 的代码即可瞬间简化为一行，并且未来新增类型时 Helper 完全不需要改动：
    ```objc
    if ([viewController conformsToProtocol:@protocol(ShareCountIncrementable)]) {
        [(id<ShareCountIncrementable>)viewController incrementShareCount];
    }
    ```

### 2.2 遵循 SOLID 中的依赖倒置原则 (DIP)
*   **原则**：高层模块不应该依赖低层模块，二者都应该依赖其抽象；抽象不应该依赖细节，细节应该依赖抽象。
*   每次在定义方法参数时，如果发现参数是具体的类（例如 `- (void)shareMenuHelper:(NewsDetailViewController *)vc`），应反思：**我真的需要了解这个控制器的全部细节吗？还是我其实只需要它提供某一项服务？** 
*   如果只是需要某项服务，应将参数类型改为 `id<SomeProtocol>`。

### 2.3 区分「是什么」与「能做什么」
在面向对象设计中，继承（Inheritance）用于描述对象**“是什么”**（Is-A），而协议/接口（Interface/Protocol）用于描述对象**“能做什么”**（Can-Do）。
*   两个完全不相关的类（比如一个 `UIViewController` 和一个自定义的 `UIView`），如果它们都能播放视频，它们不应该强行继承自同一个基类，而应该共同遵守 `VideoPlayable` 协议。

---

## 3. Protocol 进阶实践技巧

### 3.1 结合 Objective-C 多态进行容器管理
利用泛型协议容器，可以极大地精简批量操作代码：
```objc
// 统一管理所有可以刷新的组件，无需关心它们的具体类型
NSArray<id<Refreshable>> *refreshables = @[self.headerView, self.listView, self.footerView];
for (id<Refreshable> item in refreshables) {
    [item triggerRefresh];
}
```

### 3.2 模拟默认实现 (Default Implementation)
在 Objective-C 中，虽然没有 Swift 那么强大的协议扩展（Protocol Extension），但我们可以利用 `Category` 为 `NSObject` 或基础类提供协议的默认实现，以防止未实现时发生崩溃：

```objc
// NSObject+ShareCountDefault.m
@implementation NSObject (ShareCountDefault)

- (void)incrementShareCount {
    // 默认行为：仅输出日志或执行基类兜底逻辑
    NSLog(@"[Default] incrementShareCount invoked on %@", NSStringFromClass([self class]));
}

@end
```

这样，即使某些遵守了协议的类由于疏漏没有手动实现该方法，也不会引发 `unrecognized selector` 崩溃。

---

## 总结

培养面向接口的设计思维并非一蹴而就。记住以下口诀：
> **“类型判断协议化，重复方法抽象化，跨模块调用依赖于接口。”**

在下一次写下 `isKindOfClass:` 之前，不妨暂停三秒钟，尝试为这些目标类提取一个统一的行为 `Protocol`。坚持这种练习，代码的扩展性与可维护性将会得到显著的提升。