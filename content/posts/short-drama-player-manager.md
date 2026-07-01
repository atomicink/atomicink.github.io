---
date: '2025-05-30T16:38:50+08:00'
title: 短剧列表播放器的设计与实现 (ShortDramaPlayManager)
tags:
- iOS
- AVFoundation
- 性能优化
- 架构设计
---

在实现类似抖音短视频或短剧类列表滑动播放的功能时，开发者常犯的错误是在每一个列表 Cell（或者每个 PlayerView）中都创建一个独立的 `AVPlayer` 实例，并在 `UIScrollView` 的 Delegate 滚动回调里硬编码各种判断。

这种设计存在两个致命缺点：
1. **资源开销巨大**：创建多个 `AVPlayer` 实例会导致 CPU、内存以及解码器资源的极大浪费，容易引发滑动卡顿。
2. **代码高耦合、低复用**：播放逻辑与 ViewController 深度绑定，当其它页面（如推荐页、个人作品页）也需要类似功能时，代码难以迁移。

本文将介绍一种更优雅的架构设计 —— 引入一个全局集中的 **短剧播放管理器（`ShortDramaPlayManager`）**。该方案核心思想是**共享单个 `AVPlayer` 实例**与**滚动监听解耦**，并在此基础上处理复杂的可见性计算与生命周期管理。

---

## 1. 核心设计原则

一个健壮的短剧播放管理器应当遵循以下原则：

*   **共享单例（Singleton & Facade）**：全局使用唯一的播放管理器和 `AVPlayer` 实例，通过 `replaceCurrentItemWithPlayerItem:` 切换视频流。同时将其动态绑定至当前可见 Cell 的 `AVPlayerLayer` 上。
*   **单一职责原则（SRP）**：ViewController 仅负责视图展示和交互，Cell 负责 UI 数据绑定，而播放决策、资源预加载、播放状态管理全部内聚于 `ShortDramaPlayManager`。
*   **非侵入性滚动监听**：不通过 `UIScrollViewDelegate` 侵入 ViewController 逻辑，而是让 Manager 通过 KVO 监听 `UIScrollView` 的 `contentOffset` 变化，从而完全独立于控制器。
*   **最少知识原则（迪米特法则）**：Cell 和 ViewController 仅与 Manager 交互，不关心 `AVPlayer` 及底层的通知等细节。

---

## 2. 系统核心架构与实现步骤

### 2.1 播放器单例与视图绑定

```objc
// ShortDramaPlayManager.h
@interface ShortDramaPlayManager : NSObject

+ (instancetype)sharedManager;

// 注册监听的 ScrollView
- (void)registerScrollView:(UIScrollView *)scrollView;
// 解除注册
- (void)unregisterScrollView:(UIScrollView *)scrollView;

// 预加载/注册播放容器
- (void)preparePlayerView:(UIView *)playerView withURL:(NSURL *)url;
// 清理播放容器（在 Cell 复用 prepareForReuse 时调用）
- (void)cleanupPlayerView:(UIView *)playerView;

@end
```

在具体实现中，Manager 内部持有唯一一个 `AVPlayer`。当决定播放某一个 `playerView` 时，将该播放器的 `AVPlayerLayer` 动态 add/embed 到该 `playerView` 上：

```objc
// Manager 内部切换播放视图的示意
- (void)attachPlayerToView:(UIView *)playerView withItem:(AVPlayerItem *)item {
    [self.player replaceCurrentItemWithPlayerItem:item];
    
    // 将唯一的 AVPlayerLayer 移到目标 View 的 layer 上
    [self.playerLayer removeFromSuperlayer];
    self.playerLayer.player = self.player;
    self.playerLayer.frame = playerView.bounds;
    [playerView.layer addSublayer:self.playerLayer];
    
    [self.player play];
}
```

### 2.2 非侵入式 KVO 监听滚动

Manager 在注册 ScrollView 时，使用 KVO 观察它的 `contentOffset`。这样即使外部 ViewController 替换了 Delegate，也不会影响滚动监听：

```objc
- (void)registerScrollView:(UIScrollView *)scrollView {
    if (!scrollView) return;
    [scrollView addObserver:self 
                 forKeyPath:@"contentOffset" 
                    options:NSKeyValueObservingOptionNew 
                    context:nil];
    // 存入弱引用集合或映射表中，以便后续跟踪
}

- (void)observeValueForKeyPath:(NSString *)keyPath 
                      ofObject:(id)object 
                        change:(NSDictionary<NSKeyValueChangeKey,id> *)change 
                       context:(void *)context {
    if ([keyPath isEqualToString:@"contentOffset"]) {
        [self handleScrollViewDidScroll:(UIScrollView *)object];
    }
}
```

### 2.3 坐标转换与可见性决策

当列表停止滚动后，需要找到在屏幕上“位置最合适”（比如最接近屏幕物理中心）的 Cell 启动播放。这依赖于 **UIView 坐标转换**：

```objc
// 寻找当前最适合播放的视图
- (UIView *)findOptimalPlayerViewInScrollView:(UIScrollView *)scrollView {
    UIView *optimalView = nil;
    CGFloat minDistanceToCenter = CGFLOAT_MAX;
    CGPoint containerCenter = CGPointMake(CGRectGetMidX(scrollView.bounds), CGRectGetMidY(scrollView.bounds));

    for (UIView *playerView in self.registeredPlayerViews) {
        // 判断当前视图是否在当前 ScrollView 内
        if (![playerView isDescendantOfView:scrollView]) continue;
        
        // 转换坐标系到 ScrollView 的坐标空间中
        CGRect rectInScrollView = [playerView convertRect:playerView.bounds toView:scrollView];
        
        // 判断是否在屏幕可视区域内
        if (!CGRectIntersectsRect(scrollView.bounds, rectInScrollView)) continue;
        
        // 计算中点距离
        CGPoint viewCenter = CGPointMake(CGRectGetMidX(rectInScrollView), CGRectGetMidY(rectInScrollView));
        CGFloat distance = fabs(viewCenter.y - containerCenter.y);
        
        if (distance < minDistanceToCenter) {
            minDistanceToCenter = distance;
            optimalView = playerView;
        }
    }
    return optimalView;
}
```

### 2.4 定时器机制与滚动防抖

为了防止用户在快速划过列表时不断触发起播导致界面卡顿，需要引入防抖机制。
*   使用 `scrollDetectionTimer` 定时检查 `contentOffset` 变化，确认滚动是否完全停止。
*   滚动停止后，开启 `playDelayTimer` 进行短时间延迟（例如 0.3 秒）。在延迟结束前如果没有新的滚动，再调用起播方法。

---

## 3. 内存管理与资源池优化（避免内存泄漏）

短剧列表播放器涉及大量的后台预加载、通知和观察者。在生命周期管理上需要非常谨慎：

1.  **防止通知/KVO 泄漏**：在 Manager 销毁或 ScrollView 注销时，必须注销其对应的 `contentOffset` KVO 观察者；监听 `AVPlayerItemDidPlayToEndTimeNotification` 等通知的闭包或观察者也必须在合适的时机被 `removeObserver:`。
2.  **Cell 复用防野指针**：在 `UITableViewCell` 或 `UICollectionViewCell` 触发 `prepareForReuse` 时，必须同步调用 Manager 的 `cleanupPlayerView:`。这可以防止已经被放进复用池的旧 Cell 依然持有播放资源的绑定，避免造成画面闪烁、重音或者野指针崩溃。
3.  **App 生命周期的感知**：监听 `UIApplicationDidEnterBackgroundNotification` 和 `UIApplicationWillEnterForegroundNotification`，在切后台时暂停播放以节省电量及网络流量，切回前台时恢复播放状态。

---

## 总结

短剧列表播放的优化是一个系统工程。通过构建一个独立的 `ShortDramaPlayManager`：

*   **性能上**：实现了播放器实例在多 Cell 间的完美复用，大幅度减少内存占用与解码器开销，滑动更加顺滑。
*   **架构上**：逻辑完全内聚，解耦了控制器与滚动视图，能够实现极高复用性的“一行代码注册列表播放”。
*   **体验上**：通过可见性算法及防抖延迟，消除了快速滑动过程中的高频加载及杂音，给用户带来更丝滑的视觉体验。
