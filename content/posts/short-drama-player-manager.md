---
date: '2025-05-30T16:38:50+08:00'
title: '短剧列表播放器的设计与实现'
tags:
- iOS
- 音视频
- 架构与设计
toc: true
---

做类似短视频或短剧列表滑动播放时，常见踩坑是在每个 Cell（或 PlayerView）里单独创建 `AVPlayer`，并在 `UIScrollViewDelegate` 里硬编码各种滚动判断。

这种写法有两个明显问题：
1. **资源开销大**：多个 `AVPlayer` 实例会占用大量内存和解码器资源，滑动容易卡顿。
2. **耦合重、难复用**：播放逻辑和 ViewController 绑死，换个页面就得重写一遍。

更稳妥的做法是引入一个集中的**短剧播放管理器（`ShortDramaPlayManager`）**：全局复用单个 `AVPlayer` 实例，解耦滚动监听，再统一处理可见性计算和生命周期。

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

通过独立的 `ShortDramaPlayManager` 收口播放管理，核心收益有三点：

* **性能**：播放器实例在多个 Cell 间复用，显著降低内存与解码器开销。
* **解耦**：业务页面只需注册 `UIScrollView` 和播放容器，无需关心底层 `AVPlayer` 细节。
* **体验**：配合中心可见性计算与防抖延迟，避免快速滑动时的无效起播和杂音。
