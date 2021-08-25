
在xcode中打开一个任意一个objc项目，按下<kbd>shift</kbd> + <kbd>command</kbd> + <kbd>O</kbd>组合快捷键，

在"open quickly"搜索框中，输入`objc.h`, 敲下enter键，即可看到objc.h头文件的内容如下图：
![](https://github.com/deepindo/DoNote/blob/main/objc.jpg)

我们在顶部路径区域，操作，点击usr/include可以看到对应iOS结构如下图:
![](https://github.com/deepindo/DoNote/blob/main/usrinclude.jpg)

Simulator - iSO 14.5
Frameworks
DeveloperFrameworks
usr/include

而objc.h属于usr/include目录中的其中一项，其他还有诸如:
目录
architecture
arm
arm64
CommonCrypto
device
dispatch
i386
mach
mach_debug
mach-o
machine
malloc
os
pthread
secure
sys
unicode
uuid
voucher

独立.h文件
_stdio.h
_regex.h


等耳熟能祥的名字.

接下来我们先来看看今天的主角:objc.h



源码可以查看: [objc4](https://opensource.apple.com/source/objc4/objc4-706/runtime/NSObject.mm)