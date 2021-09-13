> 关于Xcode，作为苹果开发者，大家都不陌生，它是苹果公司唯一使用的IDE。

对于Xcode，我们就不得不提一下它的编译器, 它也经历过变迁。

## GCC

## [LLVM](https://baike.baidu.com/item/LLVM/3598690?fr=aladdin)

## 
LLVM/Clang
[LLVM Compiler](https://developer.apple.com/library/archive/documentation/CompilerTools/Conceptual/LLVMCompilerOverview/)

    二进制 -> 汇编 -> C/C++ -> OC

LP64

由于是不同的指令集。汇编当然会不同。只是我们一般的应用不会用到汇编，所以这一项比较少遇到。


从32位到64位的变化

数据类型的变化
      这里主要是语言内置类型所占的字节数以及字节对齐的不同。
在32位的年代，使用的是IPL32的规范，到了64位之后，改成了LP64规范。
      除了这些以外，还有浮点类型
数据类型里面，NSInteger在32位时等同于int，在64位时等同于long，而这个数据结构使用非常广，非常多不规范的时候会直接和int替换使用，在32位是毫无问题，但在64位时。这就是隐患了。CGFloat也有相同的问题，所以代码的检查改动必须细致。

      至于对齐，假设使用了偏移量来訪问struct的项，那么须要认真细致的检查，其余的还算好。当然假设你用了malloc，那么也请检查一下分配的内存大小。建议是多使用sizeof来帮助计算。