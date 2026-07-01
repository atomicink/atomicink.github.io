---
date: '2015-03-13T00:00:00+08:00'
title: NSOrderedSet的崩溃问题
tags:
- iOS
- Objective-C
- CoreData
- 安全防护
---
最近把项目里CoreDataModel的一个一对多的关系改为有序的，对象的class因此从NSSet变为NSOrderedSet。

```
@property (nonatomic, retain) NSOrderedSet *myFlowDetail;

- (void)addMyFlowDetailObject:(MyFlowDetailEntity *)value;
```

使用中却发现向NSOrderedSet里添加对象时会崩溃，经查询发现似乎是一个Apple从2011年到现在都没解决的bug。

临时解决方法是给这个类添加一个category覆盖上述方法：
```
- (void)addMyFlowDetailObject:(MyFlowDetailEntity *)value
{
    NSMutableOrderedSet *flowDetail = [[NSMutableOrderedSet alloc] initWithOrderedSet:self.myFlowDetail];
    [flowDetail addObject:value];
    self.myFlowDetail = flowDetail;
}
```
参考：[Exception thrown in NSOrderedSet generated accessors](http://stackoverflow.com/questions/7385439/exception-thrown-in-nsorderedset-generated-accessors)

