---
date: '2015-12-15T00:00:00+08:00'
title: UITextView限制字数
tags:
- iOS
- UIKit
- 文本输入
- 安全防护
---

一开始认为 `UITextView` 限制字数很简单，在 delegate 里处理一下 `shouldChangeTextInRange` 就行了：

```objc
// const NSInteger kMaxLength = 100;
- (BOOL)textView:(UITextView *)textView shouldChangeTextInRange:(NSRange)range replacementText:(NSString *)text {
    return textView.text.length + text.length - range.length <= kMaxLength;
}
```

没想到在使用拼音输入法的联想或中文输入时，输入法高亮拼音并不触发这个方法。于是，许多开发者选择在 `textViewDidChange:` 里强行限制：

```objc
// 🚫 存在 Bug 的实现方式
- (void)textViewDidChange:(UITextView *)textView {
    if (textView.text.length > kMaxLength) {
        textView.text = [textView.text substringToIndex:kMaxLength];
    }
}
```

### ⚠️ 潜在的 Bug：中文拼音输入的崩溃与截断问题

上述在 `textViewDidChange:` 中的强行截断，在中文拼音输入法下存在严重的缺陷：
当用户正在打字输入拼音（尚未选定最终汉字，此时文本框中的拼音处于高亮选中的 **markedText** 状态）时，拼音字符也是计入 `textView.text.length` 的。

如果此时字数刚好接近上限，而用户继续输入拼音：
1. `textView.text` 会包含正在输入的英文字母（高亮状态）。
2. 当长度超过 `kMaxLength` 时，执行 `substringToIndex:` 强行截断，会把输入法的高亮标记范围破坏。
3. 这会导致输入法的高亮拼音状态丢失，打字中断，甚至在一些极端情况下引起系统输入法或 App 直接崩溃。

---

### ✅ 完美的解决方案：规避 MarkedText 状态

正确的姿势是：**在检查和截断字数前，先判断当前是否有正在输入的高亮拼音（markedTextRange）**。如果存在高亮拼音，则不执行截断，直到用户选中汉字、高亮消失后，再进行判断。

完美实现代码如下：

```objc
- (void)textViewDidChange:(UITextView *)textView {
    // 1. 获取当前是否有高亮输入的字符（如中文拼音输入法未确认高亮状态下的拼音）
    UITextRange *selectedRange = [textView markedTextRange];
    UITextPosition *position = [textView positionFromPosition:selectedRange.start offset:0];
    
    // 如果存在高亮输入字符，则暂不进行字数统计和截断处理
    if (selectedRange && position) {
        return;
    }
    
    // 2. 无高亮字符时（即最终输入完成状态），进行常规的字数检查与截断
    const NSInteger kMaxLength = 100;
    if (textView.text.length > kMaxLength) {
        // 使用适当的截断方式，避免因表情符号（Emoji）等导致的半字符乱码，通常建议使用 subStringWithRange
        NSRange rangeIndex = [textView.text rangeOfComposedCharacterSequenceAtIndex:kMaxLength];
        if (rangeIndex.length == 1) {
            textView.text = [textView.text substringToIndex:kMaxLength];
        } else {
            // 如果第 kMaxLength 个字符刚好是 Emoji 的一部分，则进行安全截取
            NSRange safeRange = [textView.text rangeOfComposedCharacterSequencesForRange:NSMakeRange(0, kMaxLength)];
            textView.text = [textView.text substringWithRange:safeRange];
        }
    }
}
```

#### 关键优化点：
1. **`markedTextRange` 校验**：通过过滤未选定的高亮拼音状态，保证了输入法的顺畅打字体验，消除了输入崩溃隐患。
2. **`rangeOfComposedCharacterSequenceAtIndex:` 规避 Emoji 截断**：由于许多 Emoji 表情符号是由多个 Unicode 字符组成的（长度可能为 2 甚至更大），普通的 `substringToIndex:` 可能会把 Emoji 截成一半从而产生乱码问号。通过组合字符序列 API 保证截断时的安全性。