## 1、nullable、nonnull

> 在 Swift 中，我们会使用 ? 和 ! 去显式声明一个对象或者方法的参数是 optional 还是 non-optional ，而在 Objective-C 中则没有这一区分，这样就会带来一个问题：在 Swift 与Objective-C 混编时，Swift 编译器并不知道一个 Objective-C 对象或者一个方法的参数到底是 optional 还是 non-optional ，因此这种情况下编译器会隐式地都当成是 non-optional 来处理，这显然是不太好的。

为了解决这个问题，苹果在 Xcode 6.3 引入了一个 Objective-C 的新特性： Nullability Annotations ，这一新特性的核心是两个新的类型修饰： __nullable 和 __nonnull 。从字面上我们可知， __nullable 表示对象可以是 NULL 或 nil，而 __nonnull 表示对象不应该为空。当我们不遵循这一规则时，编译器就会给出警告。在 Xcode 7 中，为了避免与第三方库潜在的冲突，苹果把 __nonnull/__nullable改成 _Nonnull/_Nullable 。再加上苹果同样支持了没有下划线的写法 nonnull/nullable ，于是就造成现在有三种写法这样混乱的局面。但是这三种写法本质上都是互通的，只是放的位置不同，举例如下：

nullable & _Nullable & _ _nullable

nonnull & _Nonnull & _ _nonnull


### 1.1 声明属性修饰符

```Objective-C
@property (nullable, nonatomic, copy) NSString *string01;
@property (nonatomic, copy) NSString * _Nullable string02;
@property (nonatomic, copy) NSString * __nullable string03;

@property (nonnull, nonatomic, copy) NSString *string001;
@property (nonatomic, copy) NSString * _Nonnull string002;
@property (nonatomic, copy) NSString * __nonnull string003;

//@property(nullable, nonatomic, strong, readonly) UIView *titleView;
//@property(nullable, nonatomic, strong) UIView *emptyView;
//@property(nonatomic, assign, readonly, getter = isEmptyViewShowing) BOOL emptyViewShowing;
```

### 1.2. 方法返回值修饰符

```Objective-C
- (nullable NSString *)function01;
- (NSString * _Nullable)function02;
- (NSString * __nullable)function03;

- (nonnull NSString *)function001;
- (NSString * _Nonnull)function002;
- (NSString * __nonnull)function003;

//- (nullable instancetype)initWithCoder:(NSCoder *)aDecoder NS_DESIGNATED_INITIALIZER;
```

### 1.3. 方法参数修饰符

```Objective-C
- (void)addTitle:(nullable NSString *)title image:(NSString * _Nullable)img content:(NSString *__nullable)content;
- (void)addNonTitle:(nonnull NSString *)title image:(NSString * _Nonnull)img content:(NSString *__nonnull)content;

//- (void)showEmptyViewWithText:(nullable NSString *)text
//                   detailText:(nullable NSString *)detailText
//                  buttonTitle:(nullable NSString *)buttonTitle
//                 buttonAction:(nullable SEL)action;
```

事实上你可以在任何可以使用C语言关键字const的地方使用_Nullable和_Nonnull
当然 _Nullable和_Nonnull 一般用于指针类型，在一般情况下，有一个更好的方法去实现这种标记的功能
。即在方法申明的时候可以使用non-underscored形式，nullable 和nonnull，直接写在类型前面(类型必须是一个对象或者block指针)。

- (nullable AAPLListItem *)itemWithName:(nonnull NSString *)name;
- (NSInteger)indexOfItem:(nonnull AAPLListItem *)item;

在属性中，同样可以使用non-underscored形式将这样的关键字放到属性列表中


non-underscored方式比underscored方式有很明显的优势，但是即便如此，你仍然需要将它们写在每一种类型中去
为了更加高效的工作和代码的简洁，我们需要用到一种苹果称之为audited regions的方法


安全起见，这种方式会有一些异常

1.typedef类型不会被当做nonnull处理，即使在audited regions内
2.很多复杂的指针，譬如id *必须明确标注，例如要制定一个非空的指针可以被空对象引用，要这样写_Nullable id * _Nonnull
3.特定类型 NSError ** 经常通过方法的参数返回错误以致它总是被假定为一个可以被空指针引用的空指针

## 2、__kindof



iOS9新特性之_ _kindof
* __kindof:一般用在方法返回值的前面修饰，表示返回值可以是当前类或者它子类，用在其他地方也同理。
* __kindof书写格式: 放在类型前面,表示修饰这个类型(__kindof Person *),表示可以是Person类或者它的子类
* 在定义初始化类方法返回值类型的时候，最早使用id作为返回值类型，后来使用instancetype，现在可以使用__kindof加类名

