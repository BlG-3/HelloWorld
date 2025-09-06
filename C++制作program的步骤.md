# C++制作program的步骤

## 编译器生成obj文件

编译：ctrl+F7；

头文件交给编译器，编译器会无条件相信你存在这个头文件

函数声明给编译器，编译器也会无条件相信你存在这个函数，尽管声明的函数本身不存在。

也就是说编译器，是我的后宫。

### 编译第一步：

执行预编译指令（pre—processing）

#### 常见的几种预编译指令（预处理）：

##### 1：#include(最常见)

步骤：include"文件"->preprocessor(预处理器)打开指定文件->粘贴进你写include的那个文档

```c++
#include "Embrace.h"
}
```

##### 2：#define

```c++
#define INTEGER int

INTEGER Multiply(int a,int b)
{
	return a*b; 
}
```

##### 3：#if-#endif(根据特定条件包含或剔除代码)

```c++
#if 1
int Multiply(int a,int b)
{
 	int result = a*b;
 	result result;
}
#endif
//代码被包含
//若是#if 0，则中间代码被剔除
```

### 编译第二步：编译生成OBJ文件

OBJ文件是CPU真正执行的文件

<img src="C:\Users\21423\AppData\Roaming\Typora\typora-user-images\image-20250906173053523.png" alt="image-20250906173053523" style="zoom:67%;" />

以上是汇编语言的乘法函数，是CPU可以读懂的语言

可点击项目properties->C/C++->Output Files->Assembler Output->Assembly-Only Listing (/FA).生成asm文件来查看汇编指令

### 编译小插曲：优化（Optimization)



点击项目properties->C/C++->Optimization->Optimization->Maximum Optimization (Favor Speed) (/O2)

更改默认优化点击项目properties->C/C++->Code Generation->Basic Runtime Check->Default

**通过减少汇编语言的指令数来优化代码**

call函数（调用函数），

call	?Log@@YAPEBDPEBD@Z			;

链接器找到函数签名（@@等符号标注），将他们联系起来，另外常数值在运算中直接被计算出来

## 链接器

编译器编译后，之后的工作交给链接器将所有文件（file）链接起来，链接的依据就是编译器对给的函数和头文件的信任。

它不仅链接自己所写的源代码文件，也可以导入其他库（C runtime library，C++ standard library，platform API ）