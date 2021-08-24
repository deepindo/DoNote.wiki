## 一、Block概述

> block是带有自动变量的匿名函数。**匿名函数**: 没有函数名的函数，一对{}包裹的内容是匿名函数的作用域。**自动变量**：栈上声明的一个变量不是静态变量和全局变量，是不可以在这个栈内声明的匿名函数中使用的，但在Block中却可以。虽然使用block不用声明类，但是block提供了类似Objective-C的类一样可以通过成员变量来保存作用域外变量值的方法，那些在block的一对{}里使用到但却是在{}作用域以外声明的变量，就是block捕获的自动变量。

根据作用域不同，block分为如下三类:
  - _NSConcreteGlobalBlock - 全局的静态block,不会访问任何外部变量
  - _NSConcreteStackBlock - 保存在栈中的block，当函数返回时会被销毁
  - _NSConcreteMallocBlock - 保存在堆中的block, 当引用计数为0时会被销毁

！！！默认block是`_NSConcreteStackBlock`类型，**为何要用`copy`修饰block**呢？这样可以让block从栈中复制到堆中,变为`_NSConcreteMallocBlock`，程序员自己管理，同时也可以实现{ }结束时，不会被销毁的目的。


## 二、Block的使用

### 1. block的语法

> block表达式语法
`^ 返回值类型 (参数列表) {表达式}`

> block变量语法
`返回值类型 (^变量名)(参数列表) = Block表达式`


### 2. block的声明

自定义了一个继承至NSObject的block研究类BlockResearch, 在里面编写了block的各种情况

```Objective-C
typedef void(^Success)(NSData *response);
typedef void(^Failure)(NSString *message, int code);

@interface BlockResearch : NSObject

@property (nonatomic, copy) void(^show)(); /// 无返回值，无参（参数没有写void），会有警告信息`This block declaration is not a prototype`
@property (nonatomic, copy) void(^animation)(void); /// 无返回值，无参（参数有写void），不会有警告信息
@property (nonatomic, copy) void(^completion)(BOOL finished); /// 无返回值，有一个参数
@property (nonatomic, copy) Success success; /// 使用typedef别名定义的block，无返回值， 有一个参数;
@property (nonatomic, copy) Failure failure; /// 使用typedef别名定义的block，无返回值， 有两个参数;

@property (nonatomic, copy) BOOL(^addition)(int a, int b); /// 有返回值，有两个参数

@end

```

### 3. block的使用

在比如ViewController.m中#import BlockResearch.h之后，开始编写具体使用的代码

```Objective-C
- (void)testBlock {
    
    BlockResearch *br = [[BlockResearch alloc]init];
    
    // MARK: - 1. 无返回值，无参（参数没有写void），会有警告信息
    /// 调用
    br.show = ^{
        NSLog(@"show");
    };
    /// 回调执行
    br.show(); 
    
    // MARK: - 2. 无返回值，无参（参数没有写void），会有警告信息
    /// 调用
    br.animation = ^{
        NSLog(@"hide");
    };
    /// 回调执行
    br.animation();

    // MARK: - 3. 无返回值，有一个参数
    /// 调用
    br.completion = ^(BOOL finished) {
        NSString *result = finished == YES ? @"is finished" : @"not finished";
        NSLog(@"animation %@", result);
    };
    /// 回调执行
    br.completion(YES);
    
    // MARK: - 4. 使用typedef别名定义的block，无返回值， 有一个参数;
    /// 调用
    br.success = ^(NSData *response) {
        NSLog(@"the response data is: %@",response);
    };
    /// 回调执行
    br.success([NSData data]);
    
    // MARK: - 5. 使用typedef别名定义的block，无返回值， 有两个参数;
    /// 调用
    br.failure = ^(NSString *message, int code) {
        NSString *result = code == 200 ? @"success" : @"failure";
        NSLog(@"the %@ request code is: %@", result, message);
    };
    /// 回调执行
    br.failure(@"bad gateway", 400);
    
    // MARK: - 6. 有返回值，有两个参数
    /// 对于block有返回值这种，有后面会介绍一种方法，模仿swift高级函数如map， filter等, 优点会体现的很明显，当然日常也可以使用
    /// 调用
    br.addition = ^BOOL(int a, int b) {
        NSLog(@"addition result is %d", a+b);
        return YES;
    };
    /// 回调执行
    br.addition(1, 2);
}
```

### 4. block当参数

```Objective-C
// MARK: - block做为参数
- (void)requestWith:(NSString *)url
            success:(void(^)(id response))success
            failure:(void(^)(NSString *message, int code))failure {

    ///NSURL *ur = [[NSURL alloc]initWithString:url];
    
    /// 其他逻辑
    /// 判断是否成功
    
    /// 以下仅为了代码可以执行，随意写的，不做实际用途
    BOOL isSuccess = [url isEqualToString:@""] ? YES : NO;
    
    if (isSuccess) { /// 如果成功
        id response = (id)@"{data:{}}";
        success(response);
    } else { /// 如果失败
        failure(@"bad gateway",400);
    }
}
```

实际调用
```Objective-C
   [self requestWith:@"https://www.baidu.com"
              success:^(id response) {
        NSLog(@"success %@",response);
    } failure:^(NSString *message, int code) {
        NSLog(@"failure %@-%d",message, code);
    }];
```

## 三、block的特性

### 捕获外部变量

block表达式可以捕获外部自动变量的值，这个是值是瞬间值，所以那怕声明block之后，在block外修改自动变量的值，也不会对block内部捕获的自动变量值产生影响。
```Objective-C
- (void)testCaptureVariable {
    int a = 10;
    void(^block)(void) = ^{
        NSLog(@"within block, a = %d", a);
    };
    a = 20;
    block();
    NSLog(@"a = %d", a);
}
```
输出结果如下:
```
within block, a = 10
a = 20
```

若是我们变量声明前面加上_ _block修饰，
```Objective-C
- (void)testCaptureVariable {
    __block int a = 10;
    void(^block)(void) = ^{
        NSLog(@"within block, a = %d", a);
    };
    a = 20;
    block();
    NSLog(@"a = %d", a);
}
```

输出结果如下:
```
within block, a = 20
a = 20
```

### block变量复制

对于 block 外的变量引用，block 默认是将其复制到其数据结构中来实现访问的，如下图所示

![](https://github.com/deepindo/DoNote/blob/main/block-capture-1.jpg)

对于用 _ _block 修饰的外部变量引用，block 是复制其引用地址来实现访问的，如下图所示

![](https://github.com/deepindo/DoNote/blob/main/block-capture-2.jpg)

以上的结论会在block探索章节得到验证

### block的循环引用

如下样例，定义了一个cycleRetainBlock, 然后执行表达式
```Objective-C
@property (nonatomic, copy) void(^cycleRetainBlock)(void);

self.cycleRetainBlock = ^{
   NSLog(@"self %@",self);
};
```

会显示警告信息:`Capturing 'self' strongly in this block is likely to lead to a retain cycle`, 这就是block的循环引用。

self拥有成员变量cycleRetainBlock--->就持有cycleRetainBlock,  在cycleRetainBlock代码块中打印self的信息，就会使cycleRetainBlock---->持有self, 这就导致了两个相互持有，不能在作用域结束后正常释放。

解决原理：打破两个的相互持有，self对cycleRetainBlock的持有不好打破，因为得使用这个block， 那么选择在block内打破持有。

解决方法: 

* 1. 使用__weak typeof(self)
```Objective-C
- (void)testCycleRetainOfBlock {
    
    __weak typeof(self) weakSelf = self;
    self.cycleRetainBlock = ^{
        NSLog(@"self %@",weakSelf);
    };
    self.cycleRetainBlock();
}
```

* 2. Reactive Cocoa中的`@weakify`和`@strongify`
```Objective-C
- (void)testCycleRetainOfBlock {
    @weakify(self);
    self.cycleRetainBlock = ^{
        @strongify(self)
        NSLog(@"self %@",self);
    };
    self.cycleRetainBlock();
}
```

## 四、block的探索

创建一个demo来了解block的内部结构， oc或者c的皆可。这里以oc创建的demo为例;
> 若是使用c的demo，使用LLVM编译器的clang命令可将含有block的Objective-C代码转换成C++的源代码, 命令`clang -rewrite-objc 源码文件名`

### 1. 普通block

1.1 在main.m文件的main函数中，编写一个block如下:
```C
int main(int argc, char * argv[]) {
    NSString * appDelegateClassName;
    @autoreleasepool {

        void(^testBlock)(void) = ^() {
            NSLog(@"test");
        };
        testBlock();
        
        appDelegateClassName = NSStringFromClass([AppDelegate class]);
    }
    return UIApplicationMain(argc, argv, nil, appDelegateClassName);
}
```

1.2. 在命令行cd到main.m所在的目录<br/>
1.3. 使用clang工具，在命令行中执行其命令：`xcrun -sdk iphoneos clang -arch arm64 -rewrite-objc main.m`<br/>
1.4. 使用命令`ls`，在当前目录中可以查看到多了一个文件：`main.cpp`<br/>
1.5. 执行命令`open main.cpp`，就可以打开该文件<br/>
1.6. 该文件中内容很多，可以从上往下过一遍，也可以通过关键字"StackBlock"搜索，快速定位到`__main_block_impl_0 `就是对应block的结构体代码了，如下:
```C
struct __main_block_impl_0 {
  struct __block_impl impl;
  struct __main_block_desc_0* Desc; // 描述block大小、版本等信息
  //构造函数函数
  __main_block_impl_0(void *fp, struct __main_block_desc_0 *desc, int flags=0) {
    impl.isa = &_NSConcreteStackBlock; /// isa指向栈
    impl.Flags = flags;
    impl.FuncPtr = fp;
    Desc = desc;
  }
};
```

我们可以看到__main_block_impl_0结构体，包含了另外两个结构体，`__block_impl`与`__main_block_desc_0`

__block_impl结构体如下:
```C
struct __block_impl {
  void *isa;
  int Flags;
  int Reserved;
  void *FuncPtr;
};
```

__main_block_desc_0结构体如下:

```C
static struct __main_block_desc_0 {
  size_t reserved;
  size_t Block_size;
} __main_block_desc_0_DATA = { 0, sizeof(struct __main_block_impl_0)};
```

还可以看到其他源码
```C
static void __main_block_func_0(struct __main_block_impl_0 *__cself) {
   NSLog((NSString *)&__NSConstantStringImpl__var_folders_zz_jksy2fhn6kv3_yf8_wfwjhqh0000gq_T_main_9d24b6_mi_0);
}

int main(int argc, char * argv[]) {
    NSString * appDelegateClassName;
    /* @autoreleasepool */ { __AtAutoreleasePool __autoreleasepool; 

        void(*testBlock)(void) = ((void (*)())&__main_block_impl_0((void *)__main_block_func_0, &__main_block_desc_0_DATA));
        ((void (*)(__block_impl *))((__block_impl *)testBlock)->FuncPtr)((__block_impl *)testBlock);

        appDelegateClassName = NSStringFromClass(((Class (*)(id, SEL))(void *)objc_msgSend)((id)objc_getClass("AppDelegate"), sel_registerName("class")));
    }
    return UIApplicationMain(argc, argv, __null, appDelegateClassName);
}
```

其中，涉及我们写的block被转成了如下
```C
void(*testBlock)(void) = ((void (*)())&__main_block_impl_0((void *)__main_block_func_0, &__main_block_desc_0_DATA));
        ((void (*)(__block_impl *))((__block_impl *)testBlock)->FuncPtr)((__block_impl *)testBlock);

```

### 2. 使用外部变量的block

接下来，我们在上一节block基础上做一些调整，增加一个外部变量`a`
```C
int main(int argc, char * argv[]) {
    NSString * appDelegateClassName;
    @autoreleasepool {

        int a = 1;
        void(^testBlock)(void) = ^() {
            NSLog(@"test a: %d",a);
        };
        testBlock();
        
        appDelegateClassName = NSStringFromClass([AppDelegate class]);
    }
    return UIApplicationMain(argc, argv, nil, appDelegateClassName);
}
```

再重复操作一遍上面的步骤, 最后得到的`main.cpp`文件，同样的查看方式，发现`__main_block_impl_0`有了变化
```C
struct __main_block_impl_0 {
  struct __block_impl impl;
  struct __main_block_desc_0* Desc;
  int a;
  __main_block_impl_0(void *fp, struct __main_block_desc_0 *desc, int _a, int flags=0) : a(_a) {
    impl.isa = &_NSConcreteStackBlock;
    impl.Flags = flags;
    impl.FuncPtr = fp;
    Desc = desc;
  }
};
```
在`__main_block_impl_0`中多了`int a;`这证明了前面的结论:`对于 block 外的变量引用，block 默认是将其复制到其数据结构中来实现访问的`， 同时也可以证明捕获自动变量如何实现的，因为瞬间将变量捕获，所以不受外部修改的影响。

其他源码中，也可以看到该变量`a`的存在
```C
static void __main_block_func_0(struct __main_block_impl_0 *__cself) {
  int a = __cself->a; // bound by copy

            NSLog((NSString *)&__NSConstantStringImpl__var_folders_zz_jksy2fhn6kv3_yf8_wfwjhqh0000gq_T_main_5879a6_mi_0,a);
        }

static struct __main_block_desc_0 {
  size_t reserved;
  size_t Block_size;
} __main_block_desc_0_DATA = { 0, sizeof(struct __main_block_impl_0)};
int main(int argc, char * argv[]) {
    NSString * appDelegateClassName;
    /* @autoreleasepool */ { __AtAutoreleasePool __autoreleasepool; 


        int a = 1;
        void(*testBlock)(void) = ((void (*)())&__main_block_impl_0((void *)__main_block_func_0, &__main_block_desc_0_DATA, a));
        ((void (*)(__block_impl *))((__block_impl *)testBlock)->FuncPtr)((__block_impl *)testBlock);

        appDelegateClassName = NSStringFromClass(((Class (*)(id, SEL))(void *)objc_msgSend)((id)objc_getClass("AppDelegate"), sel_registerName("class")));
    }
    return UIApplicationMain(argc, argv, __null, appDelegateClassName);
}
```

### 3. 使用_ _block变量的block
这一步，我们以在block中修改外部变量的值为例，来说明 

```C
int main(int argc, char * argv[]) {
    NSString * appDelegateClassName;
    @autoreleasepool {
        
        __block int a = 1;
        void(^testBlock)(void) = ^() {
            a = 10;
            NSLog(@"test a: %d",a);
        };
        testBlock();
        
        appDelegateClassName = NSStringFromClass([AppDelegate class]);
    }
    return UIApplicationMain(argc, argv, nil, appDelegateClassName);
}
```

输入结果`test a: 10`, 说明外部变量已经被修改;

再重复执行前面的步骤，获得新的



## 五、block拓展

[iOS开发-由浅至深学习block](https://www.jianshu.com/p/29d70274374b) - 涉及模仿swift高级函数

## 六、block参考资料
[iOS开发-由浅至深学习block](https://www.jianshu.com/p/29d70274374b)
<br/>
[iOS Block用法和实现原理](https://blog.csdn.net/jeffasd/article/details/83212825)
<br/>
[小码哥iOS学习笔记第八天: block的底层结构](https://juejin.cn/post/6844903792119382023)
<br/>
[iOS探索 全方位解读Block](https://juejin.cn/post/6844904181778612231)
<br/>
[一道Block面试题的深入挖掘](https://juejin.cn/post/6844904145283973127)

