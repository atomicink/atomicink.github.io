---
date: '2015-12-15T00:00:00+08:00'
title: UITextView 限制字数
tags:
- iOS
- UIKit
---

一开始以为 `UITextView` 限制字数很简单，在 delegate 里拦一下 `shouldChangeTextInRange:` 就行：

```objc
// const NSInteger kMaxLength = 100;
- (BOOL)textView:(UITextView *)textView shouldChangeTextInRange:(NSRange)range replacementText:(NSString *)text {
    return textView.text.length + text.length - range.length <= kMaxLength;
}
```

实际用中文拼音输入法（尤其是联想词）时，高亮拼音阶段并不一定会触发这个回调。于是不少人改成在 `textViewDidChange:` 里直接截断：

```objc
// 存在 Bug 的写法
- (void)textViewDidChange:(UITextView *)textView {
    if (textView.text.length > kMaxLength) {
        textView.text = [textView.text substringToIndex:kMaxLength];
    }
}
```

## 问题：中文拼音高亮状态下的截断异常

在 `textViewDidChange:` 里无条件截断，对中文拼音输入法有明显缺陷：用户正在打拼音、尚未确认上屏时，输入框里处于高亮选中（`markedText`）状态的拼音字母同样计入 `textView.text.length`。

当字数接近上限时继续打拼音：
1. `textView.text` 会包含未确认的高亮拼音；
2. 总长度超过 `kMaxLength` 后执行 `substringToIndex:`，会直接破坏输入法的 `markedText` 范围；
3. 轻则打字中断、拼音状态丢失，极端情况下会导致输入法或 App 崩溃。

## 解决方案：跳过 MarkedText 并安全截断 Emoji

正确做法是在检查和截断前，先判断是否存在正在输入的高亮文本（`markedTextRange`）。存在时跳过处理，等用户选词上屏后再做字数截断：

```objc
- (void)textViewDidChange:(UITextView *)textView {
    // 1. 判断是否存在未确认的高亮输入（如中文拼音输入法的预选拼音）
    UITextRange *selectedRange = [textView markedTextRange];
    UITextPosition *position = [textView positionFromPosition:selectedRange.start offset:0];
    if (selectedRange && position) {
        return;
    }

    // 2. 无高亮字符时，再执行字数检查与截断
    const NSInteger kMaxLength = 100;
    if (textView.text.length > kMaxLength) {
        // 按组合字符序列边界截断，避免把 Emoji 等多字节字符截成半个乱码
        NSRange rangeIndex = [textView.text rangeOfComposedCharacterSequenceAtIndex:kMaxLength];
        if (rangeIndex.length == 1) {
            textView.text = [textView.text substringToIndex:kMaxLength];
        } else {
            // 如果 kMaxLength 落在 Emoji 中间，回退到该组合字符起始位置，确保截断后不超过上限
            textView.text = [textView.text substringToIndex:rangeIndex.location];
        }
    }
}
```

### 要点

1. **`markedTextRange` 校验**：避开拼音未上屏阶段，防止破坏输入法状态或引发崩溃。
2. **`rangeOfComposedCharacterSequenceAtIndex:` 安全截断**：Emoji 等字符由多个 UTF-16 码元组成，直接 `substringToIndex:` 可能截断到字符中间产生乱码；回退到 `rangeIndex.location` 可同时保证不乱码且长度不超过 `kMaxLength`。
