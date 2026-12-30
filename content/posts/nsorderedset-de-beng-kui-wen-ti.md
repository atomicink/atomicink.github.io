---
date: '2015-03-13T00:00:00+08:00'
title: 'CoreData 中 NSOrderedSet 访问器崩溃的解决办法'
tags:
- iOS
- Objective-C
---

把项目里 CoreData Model 的一个一对多关系改为有序后，对应属性类型从 `NSSet` 变成了 `NSOrderedSet`：

```objc
@property (nonatomic, retain) NSOrderedSet *myFlowDetail;

- (void)addMyFlowDetailObject:(MyFlowDetailEntity *)value;
```

实际使用时，调用自动生成的 `addMyFlowDetailObject:` 向 `NSOrderedSet` 添加对象会直接崩溃。查了一下，这是苹果从 2011 年起一直存在的已知 Bug。

临时解决方法是给该类添加一个 Category，手动覆盖对应的访问器方法：

```objc
- (void)addMyFlowDetailObject:(MyFlowDetailEntity *)value {
    NSMutableOrderedSet *flowDetail = [[NSMutableOrderedSet alloc] initWithOrderedSet:self.myFlowDetail];
    [flowDetail addObject:value];
    self.myFlowDetail = flowDetail;
}
```

参考：[Exception thrown in NSOrderedSet generated accessors](https://stackoverflow.com/questions/7385439/exception-thrown-in-nsorderedset-generated-accessors)
