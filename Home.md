# Part1

## 第一章

### 1.2

命名空间：用于解决不同库，类和变量同名的问题，表明该对象出自何处。本质上是定义了对象的范围，例如：不同文件夹代可以有同名的文件，文件夹作为命名空间将它们区分。
如：std::cin的意思为：从左侧std的命名空间找到右侧的名字。

using声明:如，using std::cin声明后，后面代码中的cin便不用std::了。注意：using声明一般不放在头文件中，否则容易产生冲突。

### 1.5

类的创建初衷：使程序员能够定义和使用像内置类型一样自然的类类型（class type）。

## 第二章：

### 2.1

对象的含义（不是oop的“对象”）：被存储的每一个值都占用了一块内存，而这块内存被称为存储值表示的的对象。

二进制单位：bit（0和1）
可寻址的最小内存块：byte（8bit）
计算机存储基本单元：word（4/8 byte; 32位 64位）

字面值常量（自己的理解）：一种从字面形式就知道（数据类型）的可以用来初始化特定变量的值。

### 2.3

引用：一般指左值引用，因为放到右边意思变成了取地址符。

### 2.4

**顶层const**：表示指针本身是常量，如int *const p = i;定义了一个常量指针,指针本身不能改变，不能指向其他对象，指针指向的对象可以变。
**底层const**：表示指向的对象是一个常量，如const int * p = i;定义了一个指向常量的指针，指针指向的对象不能被改变，指针本身可以改变以指向其他的对象。

常量表达式：编译过程就能知道结果且在程序中不会被改变的表达式。

### 2.6

数据结构：把一组相关的数据组织起来然后操作和使用他们的策略和方法。

预处理器防止重复包含：

```cpp
 #ifndef SALES_DATA_H   //  头文件保护符。当sales_data.h未被包含时，为真,第二次包含时为假，自动跳过						  //  ifndef到endif中的内容
 #define SALES_DATA_H   //  用define指定预处理变量
 struct Sales_data.h{
   xxx
   xxx
 };
 #endif 
```

## 第三章

### 3.2

cin读取string对象时，从第一个非空字符读起，直至一个空字符（开）。
如果想读取空字符则使用getline(cin, s);该函数读取单位为一行（遇到\n结束，且'\n'在读取完毕后被从缓冲区清除）。

string.size()返回string对象的长度，注意，其返回的是size_type类型的值，一般为无符号整型。可以用:auto len = line.size();来判断返回值的类型。

string在做+运算时，应该保证+运算的两侧，至少有一个是string类型的对象，即不能把字面值直接相加！

使用循环操作string对象中的字符：

```c++
string s("hello");
for(auto c : s) //类似迭代器的东西
    cout << c << endl;
```

如果想要改变对象中的值，则需使用引用的方式迭代：

```c++
string s("hello");
for(auto &c : s) //类似迭代器的东西
    c = toupper(c);
```

string常用操作：

```c++
#include <iostream>
#include <string>
using namespace std;
int main ( )
{
 string str;  //定义了一个空字符串str
 str = "Hello world";// 给str赋值为"Hello world"
 char cstr[] = "abcde";  //定义了一个C字符串
 string s1(str); //调用复制构造函数生成s1，s1为str的复制品
 cout<<s1<<endl;
 string s2(str,6); //将str内，开始于位置6的部分当作s2的初值
 cout<<s2<<endl;
 string s3(str,6,3);//将str内，开始于6且长度顶多为3的部分作为s3的初值
 cout<<s3<<endl;
 string s4(cstr);//将C字符串作为s4的初值
 cout<<s4<<endl;
 string s5(cstr,3);  //将C字符串前3个字符作为字符串s5的初值。
 cout<<s5<<endl;
 string s6(5,'A');  //生成一个字符串，包含5个'A'字符
 cout<<s6<<endl;
 string s7(str.begin(),str.begin()+5); 
//区间str.begin()和str.begin()+5内的字符作为初值
 cout<<s7<<endl;
 return 0;
}
```

### 3.4

迭代器用法：

```c++
auto b = v.begin(), e = v.end();   
//begin返回的第一个元素的迭代器
//end返回尾元素的下一位置，end返回的迭代器称为尾后迭代器
//如果容器为空，begin和end同时返回尾后迭代器
```

箭头运算符：
例如it->m 等价于(*it).m

！改变迭代器所属容器的元素数量将导致迭代器失效
！迭代器支持-运算，不支持+运算~~~~

## 第四章

### 4.11

显式类型转换：
static_cast:除底层const对象都可以使用,例如

```c++
void *P = &d;
double * dp = static_cast<double*>(p);
```

const_cast:用于去除对象const性质，只用于改变对象的**底层const**，例如

```c++
const char *p;
char *cp = const_cast<char*>(cp);
```

## 第五章

### 5.6 try语句块和异常处理

三种异常处理：
1.throw + 表达式
如：

```c++
if(..) throw runtime_error("xxx"); //抛出异常终止当前函数，控制权交给异常处理代码
```

2.try + catch

```c++
try{
    //可能出现异常的代码块
    //用throw抛出异常
}catch{
    //异常处理代码
}
```

3.标准异常
头文件<stdexcept>

## 第六章-函数

### 6.2函数参数传递

引用形参是c++区别于c的特性，c没有引用传递。
引用传值意义：
1.避免数组，字符串等的大量拷贝
2.隐式的返回除返回值外的其他值（改变调用该函数的函数的参数）

const形参：因为实参初始化形参时，会自动忽略顶层const，所以传入顶层const参数时，形参也应该带const。

为什么普通引用不能绑定const对象或者字面值：
因为如果引用和实际对象的类型不同，编译器会先生成一个与引用类型相同的对象temp并用实际对象将其初始化，再将引用指向该temp对象，所以引用没有指向实际对象，引用也就失去了意义。

**main函数参数传递：**

```c++
int main(int argc, char *argv[]){}  //*argv[] 等价于 **argv
//命令行参数看做c风格的二维字符数组，第一个形参是实参数组的数量，argv[0]指向文件名
```

数组形参管理的三种方式：
1.使用标记，例如c风格的字符串末尾有'\0'，可用于判断数组结束。
2.传递数组首位指针，使用标准库<iterator>中的begin和end。
3.直接传递数组大小。

### 6.3

decltype(object):返回object的类型。
6.3.3没看明白

### 6.5 特殊函数用途

内联函数：直接将函数调用在编译时转为代码块，解约多次调用函数的开销。

### 6.5.3-6.7 暂时跳过

## 第七章-类

### 7.2 定义ADT

如何将this声明为常量指针：将const置于函数的形参列表之后，块之前。这样的成员函数称之为：常量成员函数。且常量对象只能调用常量成员函数

编译器对于类的处理步骤：
1.首先编译类成员的声明————所以声明可以不用在乎顺序
2.编译成员函数体

p234答疑：istream/ostream是什么？
istream/ostream是两个iostream库中的类，其中cin/cout,cerr分别为istream/ostream的对象，而<</>>分别为左移右移重载为输入输出的操作符。

构造函数的初始化列表忽略了某些数据成员时，这些数据成员将以默认构造函数初始化的方式初始化。

注意：如果构造函数要用到类外的函数，则构造函数要在类外定义。

struct和class的区别：
遇到第一个访问说明符之前，struct默认成员为public，class默认为private。所以当一个类全是private时，用class，全为public时，用struct。

### 7.3 类的其他属性

函数前和函数后const的区别：
函数前const表示该函数的返回值为const，函数后const表this指针为const。

什么时候可以声明类指针，什么时候可以声明类对象？
当类声明（不需要完成定义）就可以声明该类的指针，但声明类对象必须在该类定义完成之后，因为编译器需要知道该类对象的大小。

### 7.4 类的作用域

当定义在类外的函数返回类内定义的类型时，需要在函数定义前声明该返回类型来自该类。因为函数返回类型在class::fun()之前，编译器并不知道该类型来自于class。

### 7.5 构造函数再探

*构造函数初始化和赋值的区别：*

​		初始化列表直接对数据成员进行初始化，效率较高。如果以函数体中赋值的操作来初始化，则需要先进行默认初始化操作。而像引用、const和未提供默认构造函数的类的对象，无法进行默认初始化，必须以初始化列表的方式来进行初始化。

*构造函数初始化顺序：*

​		初始化顺序与成员在类中出现的顺序一致，而与初始化列表的先后顺序无关。

*委托构造函数的运行顺序：*

​		被委托的构造函数优先运行，委托构造函数再运行。

explicit声明：阻止构造函数进行隐式的类型转换。

# Part2: C++ 标准库

## 第八章-IO 库

### 8.1 IO类

缓冲区刷新原因：
1.main函数到达return
2.显示刷新，如：endl，flush（刷新不作任何操作），ends（加入空字符后刷新）
3.缓冲区满
4.操作符unitbuf（cout << unitbuf; 之后，每个输出都立刻刷新缓冲区，可用nounitbuf解除设定）设置缓冲区清空（cerr默认设置为unitbuf）
5.读写被关联流时，关联到的流的缓冲区被刷新，例如：cin，cerr都关联到cout，因此读cin或写cerr都会导致cout的缓冲区被刷新。

设置关联流：
x.tie(&o); //将流x关联到o
注意：每个流只能关联一个流，而一个流可以被多个流关联

相对路径表示方法：

./    表示当前路径，相当于E:\test\file

../  表示当前路径的上一级路径，相当于E:\test

../../  表示当前路径上上一级路径，相当于E:

更多指向上级路径的表示以此类推。

*奇怪现象：*

```c++
//该代码在window终端下vector为空，linux终端却运行有效
#include <fstream>
#include <vector>
#include <string>
#include <iostream>
using std::cout;
using std::vector;
using std::string;
using std::istream;
using std::ifstream;
using std::getline;
using std::endl;

void read(const string &, vector<string> &);
int main()
{
    vector<string> s;
    read("./hello.txt", s);
    for(auto i : s)
        cout << i << endl;

    return 0;
}

void read(const string &file, vector<string> &s)
{
    ifstream in(file);
    if(in)
    {
        string temp;
        while(getline(in, temp))
            s.push_back(temp);
    }
}
```

### 8.2 文件IO

#### 8.2.2 文件模式（file model）

- in/out: 以 读/写 方式打开
- app: 写操作前定位到文件末尾（可以不用先out，前提是前面不能被trunc）
- ate: 打开文件立马定位到末尾
- trunc: 舍尾（只有当out模式时才可使用）
- binary: 二进制方式打开

**注意：**以out模式打开的文件会丢失文件内容，直接在开始处out，后面的都断尾了。

解决方法：指定app模式

```c++
ofstream out("file1", ofstream::app);	//	ofstream对象隐式设置了out模式
ofstream out("file2", ofstream::out | ofstream::app);	//等价于上方
```

### 8.3 string流

头文件：sstream

**stringstream特有操作：**

- sstream strm(s): 	strm保存string s的一个拷贝，此构造函数为explicit
- strm.str():     返回strm保存到string拷贝
- strm.str(s):    将string s拷贝到strm中，返回void

------

edited 2020.11.4