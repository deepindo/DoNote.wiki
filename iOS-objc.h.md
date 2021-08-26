## 序言

objc属于Objective-C这门语言中的一个重要文件，接下来，我们将逐步解开objc的神秘面纱。

### 准备工作
在xcode中打开一个任意一个objc项目，按下<kbd>shift</kbd> + <kbd>command</kbd> + <kbd>O</kbd>组合快捷键，

在"open quickly"搜索框中，输入`objc.h`, 敲下enter键，即可看到objc.h头文件的内容如下图：
![](https://github.com/deepindo/DoNote/blob/main/objc.jpg)

### 关联信息
我们在顶部路径区域，操作，点击usr/include可以看到对应iOS结构如下图:
![](https://github.com/deepindo/DoNote/blob/main/usrinclude.jpg)


我们可以看到主结构如下:
* Simulator - iOS 14.5
  - Frameworks
  - DeveloperFrameworks
  - usr/include

而objc目录属于usr/include目录中的其中一项，其他挑选一些常见的列举如下:

* usr/include
  - 目录
    - architecture
    - arm
    - arm64
    - CommonCrypto
    - device
    - dispatch
    - i386
    - mach
    - mach_debug
    - mach-o
    - machine
    - malloc
    - os
    - pthread
    - secure
    - sys
    - unicode
    - uuid
    - voucher
  - 独立.h文件
    - assert.h
    - Block.h
    - cache.h
    - math.h
    - pthread.h
    - regex.h
    - stdio.h
    - sqlite3.h

等耳熟能祥的名字. 若是需要研究其他类，可以参考路径来查找对应的文件。

### objc目录

objc目录结构如下:
* objc
  - message.h
  - module.modulemap
  - NSObjCRuntime.h
  - NSObject.h
  - objc-api.h
  - objc-auto.h
  - objc-exception.h
  - objc-sync.h
  - objc.h
  - ObjectiveC.apinotes
  - runtime.h

其中`message.h`、`NSObject.h`、`objc.h`、`runtime.h`等文件是最最常见的。

接下来我们先来看`objc.h`有什么信息:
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

切换到"runtime.h"中, 看到信息如下:
```Objective-C
/// An opaque type that represents a method in a class definition.
typedef struct objc_method *Method;

/// An opaque type that represents an instance variable.
typedef struct objc_ivar *Ivar;

/// An opaque type that represents a category.
typedef struct objc_category *Category;

/// An opaque type that represents an Objective-C declared property.
typedef struct objc_property *objc_property_t;

struct objc_class {
    Class _Nonnull isa  OBJC_ISA_AVAILABILITY;

#if !__OBJC2__
    Class _Nullable super_class                              OBJC2_UNAVAILABLE;
    const char * _Nonnull name                               OBJC2_UNAVAILABLE;
    long version                                             OBJC2_UNAVAILABLE;
    long info                                                OBJC2_UNAVAILABLE;
    long instance_size                                       OBJC2_UNAVAILABLE;
    struct objc_ivar_list * _Nullable ivars                  OBJC2_UNAVAILABLE;
    struct objc_method_list * _Nullable * _Nullable methodLists                    OBJC2_UNAVAILABLE;
    struct objc_cache * _Nonnull cache                       OBJC2_UNAVAILABLE;
    struct objc_protocol_list * _Nullable protocols          OBJC2_UNAVAILABLE;
#endif

} OBJC2_UNAVAILABLE;
/* Use `Class` instead of `struct objc_class *` */

#endif

#ifdef __OBJC__
@class Protocol;
#else
typedef struct objc_object Protocol;
#endif

/// Defines a method
struct objc_method_description {
    SEL _Nullable name;               /**< The name of the method */
    char * _Nullable types;           /**< The types of the method arguments */
};

/// Defines a property attribute
typedef struct {
    const char * _Nonnull name;           /**< The name of the attribute */
    const char * _Nonnull value;          /**< The value of the attribute (usually empty) */
} objc_property_attribute_t;

```

可以看出上面的`objc.h`中常用的`Class`是`objc_class`类型的结构体指针，整理几者如下:
```Objective-C
typedef struct objc_class *Class;
typedef struct objc_object *id;
typedef struct objc_selector *SEL;
```
`runtime.h`中
```Objective-C
typedef struct objc_method *Method;
typedef struct objc_ivar *Ivar;
typedef struct objc_category *Category;
typedef struct objc_property *objc_property_t;
typedef struct objc_object Protocol;
```

可以看到`Class`、`id`、`SEL`、`Method`、`Ivar`、`Category`、`objc_property_t`、`Protocol`等分别对应的结构体指针， 其中objc_object里面内嵌的是`Class _Nonnull isa`, 也就是我们还是得看`objc_class`, struct嵌套之多，随处可见; 嵌套之深，复杂异常。




以上都是objc.h头文件对外公开的信息, 我们需要查看`objc_class`内部信息以及其他更多的信息，就需要查看源码了: [objc4](https://opensource.apple.com/source/objc4/objc4-706/runtime/NSObject.mm)

打开下载后objc4代码，可以找到结构如下:

* objc
  - Public Headers
    - NSObjCRuntime.h
    - NSObject.h
    - message.h
    - objc-api.h
    - objc-auto.h
    - objc-exception.h
    - objc-sync.h
    - objc.h
    - runtime.h
  - Private Headers
    - objc-internal.h
    - objc-abi.h
    - maptable.h
    - objc-gdb.h
  - Project Headers
    - objc-config.h
    - objc-file.h
    - objc-file-old.h
    - objc-initialize.h
    - objc-loadmethod.h
    - objc-os.h
    - objc-private.h
    - objc-references.h
    - objc-runtime-new.h
    - objc-runtime-old.h
    - objc-sel-set.h
    - objc-weak.h
  - Obsolete Headers - 废弃的就不列了
  - Obsolete Source - 废弃的就不列了
  - Source - 只挑部分列出来
    - hashtable2.mm
    - maptable.mm
    - NSObject.mm
    - Protocol.mm
    - objc-accessors.mm
    - objc-auto.mm
    - objc-block-trampolines.mm
    - objc-cache.mm
    - objc-cache-old.mm
    - objc-class-old.mm
    - objc-class.mm
    - objc-errors.mm
    - objc-exception.mm
    - objc-file.mm
    - objc-file-old.mm
    - objc-initialize.mm
    - objc-layout.mm
    - objc-load.mm
    - objc-loadmethod.mm
    - objc-lockdebug.mm
    - objc-opt.mm
    - objc-os.mm
    - objc-references.mm
    - objc-runtime-new.mm
    - objc-runtime-old.mm
    - objc-runtime.mm
    - objc-sel-set.mm
    - objc-sel-table.s
    - objc-sel.mm
    - objc-sel-old.mm
    - objc-sync.mm
    - objc-typeencoding.mm
    - 剩下一些*.s & *.d文件不列


可以看到，`Public Headers`里面正好是我们之前苹果公开的头文化，`Private Headers`以及`Project Headers`也是头文件只是没有公开，`Obsolete Headers`与`Obsolete Source`已经废弃，就不看到，主要看`Source`里面，其中message.mm、NSObject.mm、objc.mm、runtime.mm等文件是最最常见的.

全局搜索`objc_class`, 可以看到对应源代码是在

```Objective-C
struct objc_class {
    Class isa  OBJC_ISA_AVAILABILITY;

#if !__OBJC2__
    Class super_class                                        OBJC2_UNAVAILABLE;
    const char *name                                         OBJC2_UNAVAILABLE;
    long version                                             OBJC2_UNAVAILABLE;
    long info                                                OBJC2_UNAVAILABLE;
    long instance_size                                       OBJC2_UNAVAILABLE;
    struct objc_ivar_list *ivars                             OBJC2_UNAVAILABLE;
    struct objc_method_list **methodLists                    OBJC2_UNAVAILABLE;
    struct objc_cache *cache                                 OBJC2_UNAVAILABLE;
    struct objc_protocol_list *protocols                     OBJC2_UNAVAILABLE;
#endif

} OBJC2_UNAVAILABLE;
/* Use `Class` instead of `struct objc_class *` */
```

可以看到内部还内嵌有其他如objc_ivar_list等结构体，我们先往下深入一下


```Objective-C
/// Defines a property attribute
typedef struct {
    const char *name;           /**< The name of the attribute */
    const char *value;          /**< The value of the attribute (usually empty) */
} objc_property_attribute_t;
```

## 参考链接

https://www.jianshu.com/p/ead476cdb828
https://www.jianshu.com/p/41735c66dccb

https://juejin.cn/post/6844903639094394893
https://blog.csdn.net/u014773226/article/details/54617716
https://www.jianshu.com/p/62913d6cbc40
https://juejin.cn/post/6844903633113317390
https://juejin.cn/post/6844903600968171533

https://www.jianshu.com/p/f1b2085c4179
https://www.jianshu.com/p/15071d70034e
https://www.cnblogs.com/-boy/p/4065783.html
https://www.baidu.com/s?wd=oc%20struct%E5%B5%8C%E5%A5%97&rsv_spt=1&rsv_iqid=0xdea253aa0000b849&issp=1&f=8&rsv_bp=1&rsv_idx=2&ie=utf-8&tn=baiduhome_pg&rsv_enter=1&rsv_dl=tb&rsv_sug3=24&rsv_sug1=14&rsv_sug7=100&rsv_sug2=0&rsv_btype=i&inputT=8957&rsv_sug4=8957


https://www.baidu.com/s?wd=ios%20property%20syn&rsv_spt=1&rsv_iqid=0x8d5cff410001515e&issp=1&f=8&rsv_bp=1&rsv_idx=2&ie=utf-8&tn=baiduhome_pg&rsv_enter=1&rsv_dl=tb&rsv_sug3=23&rsv_sug1=16&rsv_sug7=100&rsv_sug2=0&rsv_btype=i&inputT=12149&rsv_sug4=12149
https://www.jianshu.com/p/50e290f21ff4



https://www.baidu.com/s?wd=%E5%87%BD%E6%95%B0%E6%8C%87%E9%92%88%E4%B8%8E%E6%8C%87%E9%92%88%E5%87%BD%E6%95%B0%E7%9A%84%E5%8C%BA%E5%88%AB&rsv_spt=1&rsv_iqid=0x8a559e2000075e08&issp=1&f=3&rsv_bp=1&rsv_idx=2&ie=utf-8&rqlang=cn&tn=baiduhome_pg&rsv_enter=1&rsv_dl=ts_3&oq=%25E5%2587%25BD%25E6%2595%25B0%25E6%258C%2587%25E9%2592%2588&rsv_btype=t&rsv_t=2f46DaodzOoTSftFjxbBKQarQQUjNJ64Tkjukn4PR7P8GtPOg%2FTs3C%2Bed%2Fq4LiKykzXv&rsv_sug3=12&rsv_sug1=9&rsv_sug7=100&rsv_pq=d98cb0f10006ae22&rsv_sug2=1&prefixsug=%25E5%2587%25BD%25E6%2595%25B0%25E6%258C%2587%25E9%2592%2588&rsp=3&rsv_sug4=1882
http://c.biancheng.net/view/228.html
https://zhidao.baidu.com/question/488037128770875652.html


https://www.baidu.com/s?wd=c%E4%B8%AD%E7%9A%84*%E4%B8%8E%26&rsv_spt=1&rsv_iqid=0xdd35cac500018998&issp=1&f=8&rsv_bp=1&rsv_idx=2&ie=utf-8&tn=baiduhome_pg&rsv_enter=1&rsv_dl=tb&rsv_sug3=9&rsv_sug1=3&rsv_sug7=100&rsv_sug2=0&rsv_btype=i&inputT=8759&rsv_sug4=8759
https://zhidao.baidu.com/question/1372805343211755539.html


