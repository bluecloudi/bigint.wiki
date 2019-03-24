# bigint.h
这是一个C++库，里面包含了一个容器bigint（或BigInt），制作这个容器的目的是实现高精度。
### 使用方法：
在C++代码顶部加入一行：
`#include<bigint.h>`
## bigint主要包含以下功能：
### 1.运算符号（+、-、*……）
### 2.数学函数（pow,abs……）
### 3. int转string
### 下面是个例子：
```cpp
#include<bigint.h>
#include<iostream>
using namespace std;
int main()
{
     bigint a,b;
     cin>>a>>b;
     cout<<a+b<<endl;
     return 0;
}
```


