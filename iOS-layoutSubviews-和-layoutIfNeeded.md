### layoutSubviews

1. init初始化不会触发layoutSubviews， 但是是用initWithFrame 进行初始化时，当rect的值不为CGRectZero时,会触发
2. addSubview会触发layoutSubviews
3. 设置view的Frame会触发layoutSubviews，当然前提是frame的值设置前后发生了变化
4. 滑动UIScrollView的时候。
5. 旋转Screen会触发父UIView上的layoutSubviews事件（这个我验证了一下 确实没有触发layoutSubviews方法，查了很多资料都说会触发，大家自己定夺）。

> `layoutSubviews` 方法只能被系统触发调用，程序员不能手动直接调用该方法。
> 要引起该方法的调用，可以调用 UIView 的setNeedsLayout方法来标记一个 UIView。
> 这样一来，在 UI 线程的下次绘制循环中，系统便会调用该 UIView 的 layoutSubviews 方法。


### layoutIfNeeded

1. `layoutIfNeeded`也就是使用约束的时候，调一下可以立即更新效果
2. `setNeedsLayout`方法并不会立即刷新，立即刷新需要调用`layoutIfNeeded`方法！
3. 与`setNeedsLayout`方法相似的方法是`setNeedsDisplay`方法。该方法在调用时，会自动调用drawRect方法。drawRect方法主要用来画图。所以，当需要刷新布局时，用`setNeedsLayOut`方法；当需要重新绘画时，调用`setNeedsDisplay`方法。


链接：https://www.jianshu.com/p/9664a7c07f36
