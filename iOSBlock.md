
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

## block的探索

- **_NSConcreteStackBlock** - 栈中
- **_NSConcreteGlobalBlock** - 数据区域中
- **_NSConcreteMallocBlock** - 堆中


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

