## 序言

objc属于Objective-C这门语言中的一个重要文件，接下来，我们将逐步解开objc的神秘面纱。

### 准备工作
在xcode中打开一个任意一个objc项目，按下<kbd>shift</kbd> + <kbd>command</kbd> + <kbd>O</kbd>组合快捷键，

在"open quickly"搜索框中，输入`objc.h`, 敲下enter键，即可看到objc.h头文件的内容如下图：
![](https://github.com/deepindo/DoNote/blob/main/objc.jpg)

### 关联信息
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
assert.h
Block.h
cache.h
math.h
pthread.h
regex.h
stdio.h
sqlite3.h

等耳熟能祥的名字. 若是需要研究其他类，可以参考路径来查找对应的文件。

### objc目录

objc目录下包含以下文件:
message.h
module.modulemap
NSObjCRuntime.h
NSObject.h
objc-api.h
objc-auto.h
objc-exception.h
objc-sync.h
objc.h
ObjectiveC.apinotes
runtime.h

其中`message.h`、`NSObject.h`、`objc.h`、`runtime.h`等文件是最最常见的，接下来我们先来看看今天的主角:`objc.h`。
```Objective-C
/// An opaque type that represents an Objective-C class.
typedef struct objc_class *Class;

/// Represents an instance of a class.
struct objc_object {
    Class _Nonnull isa  OBJC_ISA_AVAILABILITY;
};

/// A pointer to an instance of a class.
typedef struct objc_object *id;
#endif

/// An opaque type that represents a method selector.
typedef struct objc_selector *SEL;
```

可以看出我们常用的`Class`是`objc_class`类型的结构体指针，整理几者如下:
```Objective-C
typedef struct objc_class *Class;
typedef struct objc_object *id;
typedef struct objc_selector *SEL;
```

`Class`、`id`、`SEL`分别对应三种结构体指针

以上都是objc.h头文件对外公开的信息, 若是还需要更多的信息，我们就需要查看源码了: [objc4](https://opensource.apple.com/source/objc4/objc4-706/runtime/NSObject.mm)

打开下载后objc4代码，可以找到








