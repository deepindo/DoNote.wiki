## block总述

Block：带有自动变量的匿名函数。
匿名函数：没有函数名的函数，一对{}包裹的内容是匿名函数的作用域。
自动变量：栈上声明的一个变量不是静态变量和全局变量，是不可以在这个栈内声明的匿名函数中使用的，但在Block中却可以。
虽然使用Block不用声明类，但是Block提供了类似Objective-C的类一样可以通过成员变量来保存作用域外变量值的方法，那些在Block的一对{}里使用到但却是在{}作用域以外声明的变量，就是Block截获的自动变量。

- **_NSConcreteStackBlock** - 栈中
- **_NSConcreteGlobalBlock** - 数据区域中
- **_NSConcreteMallocBlock** - 堆中



## block的使用

block的声明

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

block的使用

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

block当参数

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
## 常见问题

### block的循环引用

### block的捕获

### 变量复制

对于 block 外的变量引用，block 默认是将其复制到其数据结构中来实现访问的，如下图所示

![](https://github.com/deepindo/DoNote/blob/main/block-capture-1.jpg)

对于用 __block 修饰的外部变量引用，block 是复制其引用地址来实现访问的，如下图所示

![](https://github.com/deepindo/DoNote/blob/main/block-capture-2.jpg)

## block的探索

创建一个demo， oc或者c的皆可。这里以oc创建的demo为例;

### 1. 普通block

1. 在main.m文件的main函数中，编写一个block如下:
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

2. 在命令行cd到main.m所在的目录
3. 使用clang工具，在命令行中执行其命令：`xcrun -sdk iphoneos clang -arch arm64 -rewrite-objc main.m`
4. 使用命令`ls`，在当前目录中可以查看到多了一个文件：`main.cpp`
5. 执行命令`open main.cpp`，就可以打开该文件
6. 该文件中内容很多，可以从上往下过一遍，也可以通过关键字"StackBlock"搜索，快速定位到`__main_block_impl_0 `就是对应block的结构体代码了，如下:
```C
struct __main_block_impl_0 {
  struct __block_impl impl;
  struct __main_block_desc_0* Desc;
  __main_block_impl_0(void *fp, struct __main_block_desc_0 *desc, int flags=0) {
    impl.isa = &_NSConcreteStackBlock;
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


```C
int main(int argc, char * argv[]) {
    NSString * appDelegateClassName;
    @autoreleasepool {
        // Setup code that might create autoreleased objects goes here.
        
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


### 3. 使用外部变量的block


## block拓展

模仿swift高级函数


## block参考资料
[iOS开发-由浅至深学习block](https://www.jianshu.com/p/29d70274374b)
<br/>
[iOS Block用法和实现原理](https://blog.csdn.net/jeffasd/article/details/83212825)
<br/>
[小码哥iOS学习笔记第八天: block的底层结构](https://juejin.cn/post/6844903792119382023)
<br/>
[iOS探索 全方位解读Block](https://juejin.cn/post/6844904181778612231)
<br/>
[一道Block面试题的深入挖掘](https://juejin.cn/post/6844904145283973127)

