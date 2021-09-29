

- 内存知识
  - 堆
  - 栈
  - BSS段
  - 代码段
  - 常量区
- 内存管理分类
  - 修饰符
  - 内存泄漏
  - 内存溢出
  - 内存对齐
- 管理内存
  - @autoreleasepool
  - 

https://www.jianshu.com/p/f01c5c2457e5

https://segmentfault.com/q/1010000000520778

https://blog.sunnyxx.com/2014/10/15/behind-autorelease/

https://zhuanlan.zhihu.com/p/338988149


## 内存对齐

https://baijiahao.baidu.com/s?id=1642400273667910278&wfr=spider&for=pc

https://blog.csdn.net/welbell_uplooking/article/details/83416697

https://zhuanlan.zhihu.com/p/49930990

https://juejin.cn/post/6971659950741258254

https://juejin.cn/post/6970173271455039502

https://juejin.cn/post/6971718042560495629

http://c.biancheng.net/c/140/

http://c.biancheng.net/view/2031.html



```Objective-C
   Person *p1 = [Person alloc];
   NSObject *p2 = [p1 init];
   NSObject *p3 = [p2 init];

   NSLog(@"%@ - %p - %p", p1, p1, &p1);
   NSLog(@"%@ - %p - %p", p2, p2, &p2);
   NSLog(@"%@ - %p - %p", p3, p3, &p3);
```

Q: 为什么会用相同的输出，&p1，&p2, &p3的值又各不相同呢？<br/>
A: p1，p2，p3 为同一个对象, 即 p1，p2，p3 指向同一块内存区域，%p 打印的是 p1，p2，p3的对象内存地址， &p1表示，存放p1 指针的内存地址。
综上所述，`前两个都是打印的 存放对象的地址值，&p1打印的是 存放指针的地址值。`

既然是类，我们就可以实例化一个对象
NSString *s = [NSString new];
1）分配空间  2）初始化   3）返回地址

alloc是申请内存空间， init是指针指向，都是通过第一次alloc申请的内存地址，在堆区，所以相同，而init对应指针是不同的，存在栈区的不同位置，所以才会出现上面的现象。


![](https://github.com/deepindo/DoNote/blob/main/resources/memory.jpg)

<pre class="prettyprint"><code class=" hljs cpp"><span class="hljs-number">1</span>、栈创建&#xff0c;只要栈的剩余空间大于<span class="hljs-built_in">stack</span> 对象申请创建的空间&#xff0c;操作系统就会为程序提供这段内存空间&#xff0c;否则将报异常提示栈溢出。
<span class="hljs-number">2</span>、堆创建&#xff0c;操作系统对于内存堆(heap) 段是采用链表进行管理的。操作系统有一个记录空闲内存地址的链表&#xff0c;当收到程序的申请时&#xff0c;会遍历链表&#xff0c;寻找第一个空间大于所申请的heap 节点&#xff0c;然后将该节点从空闲节点链表中删除&#xff0c;并将该节点的空间分配给程序。
<span class="hljs-number">3.</span>例子:NSString(NSArray) 的对象就是<span class="hljs-built_in">stack</span> 中的对象&#xff0c;NSMutableString (NSMutableArray)的对象就是heap 中的对象。前者创建时分配的内存长度固定且不可修改&#xff1b;后者是分配内存长度是可变的&#xff0c;可有多个owner, 适用于计数管理内存管理模式。
<span class="hljs-number">4</span>、区别&#96;堆&#xff08;heap&#xff09;和栈&#xff08;<span class="hljs-built_in">stack</span>&#xff09;区别

(<span class="hljs-number">1</span>).申请方式和回收方式

栈区&#xff08;<span class="hljs-built_in">stack</span>&#xff09; &#xff1a;由编译器自动分配并释放
堆区&#xff08;heap&#xff09;&#xff1a;由程序员分配和释放

(<span class="hljs-number">2</span>).申请后系统的响应
栈区&#xff08;<span class="hljs-built_in">stack</span>&#xff09;&#xff1a;存储每一个函数在执行的时候都会向操作系统索要资源&#xff0c;栈区就是函数运行时的内存&#xff0c;栈区中的变量由编译器负责分配和释放&#xff0c;内存随着函数的运行分配&#xff0c;随着函数的结束而释放&#xff0c;由系统自动完成。只要栈的剩余空间大于所申请空间&#xff0c;系统将为程序提供内存&#xff0c;否则将报异常提示栈溢出。
堆区&#xff08;heap&#xff09;&#xff1a;操作系统有一个记录空闲内存地址的链表&#xff0c;当系统收到程序的申请时&#xff0c;会遍历该链表&#xff0c;寻找第一个空间大于所申请空间的堆结点&#xff0c;然后将该结点从空闲结点链表中删除&#xff0c;并将该结点的空间分配给程序&#xff0c;另外&#xff0c;对于大多数系统&#xff0c;会在这块内存空间中的首地址处记录本次分配的大小&#xff0c;这样&#xff0c;代码中的<span class="hljs-keyword">delete</span>语句才能正确的释放本内存空间。另外&#xff0c;由于找到的堆结点的大小不一定正好等于申请的大小&#xff0c;系统会自动的将多余的那部分重新放入空闲链表中。

(<span class="hljs-number">3</span>).申请大小的限制
栈区&#xff08;<span class="hljs-built_in">stack</span>&#xff09;&#xff1a;栈是向低地址扩展的数据结构&#xff0c;是一块连续的内存的区域,能从栈获得的空间较小(<span class="hljs-number">2</span>M)。
堆区&#xff08;<span class="hljs-built_in">stack</span>&#xff09;&#xff1a;堆是向高地址扩展的数据结构&#xff0c;是不连续的内存区域。这是由于系统是用链表来存储的空闲内存地址的&#xff0c;自然是不连续的&#xff0c;而链表的遍历方向是由低地址向高地址。堆的大小受限于计算机系统中有效的虚拟内存&#xff0c;空间比较大

(<span class="hljs-number">4</span>).申请效率的比较
栈区&#xff08;<span class="hljs-built_in">stack</span>&#xff09;&#xff1a;由系统自动分配&#xff0c;速度较快。但程序员是无法控制的。
堆区&#xff08;<span class="hljs-built_in">stack</span>&#xff09;&#xff1a;是由alloc分配的内存&#xff0c;一般速度比较慢&#xff0c;而且容易产生内存碎片,不过用起来最方便.

(<span class="hljs-number">5</span>).分配方式的比较
栈区&#xff08;<span class="hljs-built_in">stack</span>&#xff09;&#xff1a;有<span class="hljs-number">2</span>种分配方式&#xff1a;静态分配和动态分配。静态分配是编译器完成的&#xff0c;比如局部变量的分配。动态分配由alloc函数进行分配&#xff0c;但是栈的动态分配和堆是不同的&#xff0c;他的动态分配是由编译器进行释放&#xff0c;无需我们手工实现。
堆区&#xff08;<span class="hljs-built_in">stack</span>&#xff09;&#xff1a;堆都是动态分配的&#xff0c;没有静态分配的堆。
(<span class="hljs-number">6</span>).分配效率的比较
栈区&#xff08;<span class="hljs-built_in">stack</span>&#xff09;&#xff1a;栈是操作系统提供的数据结构&#xff0c;计算机会在底层对栈提供支持&#xff1a;分配专门的寄存器存放栈的地址&#xff0c;压栈出栈都有专门的指令执行&#xff0c;这就决定了栈的效率比较高。
堆区&#xff08;<span class="hljs-built_in">stack</span>&#xff09;&#xff1a;堆则是C/C&#43;&#43;函数库提供的&#xff0c;它的机制是很复杂的&#xff0c;例如为了分配一块内存&#xff0c;库函数会按照一定的算法&#xff08;具体的算法可以参考数据结构/操作系统&#xff09;在堆内存中搜索可用的足够大小的空间&#xff0c;如果没有足够大小的空间&#xff08;可能是由于内存碎片太多&#xff09;&#xff0c;就有可能调用系统功能去增加程序数据段的内存空间&#xff0c;这样就有机会分到足够大小的内存&#xff0c;然后进行返回。显然&#xff0c;堆的效率比栈要低得多。&#96;</code></pre> 



## 参考链接
[1. iOS中引用计数相关问题](https://www.jianshu.com/p/13c9199350de/)<br/>
[2. iOS中类、元类、isa详解](http://www.cocoachina.com/articles/21805)<br/>
[3. SideTable](https://github.com/deepindo/DoNote/wiki/%E5%86%85%E5%AD%98%E7%AE%A1%E7%90%86-SideTable)<br/>
[4. 堆、栈、程序区、静态数据区、字符常量区的介绍与区别](https://blog.csdn.net/RazilFelix/article/details/53609571)<br/>
[5. 管理对象内存的数据结构以及操作算法--SideTables、RefcountMap、weak_table_t](http://www.cocoachina.com/articles/19030)<br/>