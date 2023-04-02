Welcome to the lexpsr wiki!

# lexpsr in cpp 使用手册
## 概述
### 简介

`lexpsr in cpp` （简称 `lexpsr`）是由 `C++` 编写的，并以 C++ 语法为基础的 `DSL`(`Domain Specific Language`) ，可被用作解析“形式语言”的“**元语言**”，同时它也可以被看做一个小巧的 `C++ header-only` 的代码库，提供“丰富的”和“较好一致性的” `APIs`。

在做语言解析工作时，它采用的是“递归下降分析法”，对词法(`lexical analysis`)和语法(`parsing`)同时进行分析，所以它被称作 `lexpsr`。需要注意的是，`lexpsr` 不局限于对上下文无关语言的语法分析。

事实上，虽然它很擅长“形式语言解析领域”，但它的的能力并不局限于此，因为 `lexpsr` 是支持 “[lambda calculus](https://en.wikipedia.org/wiki/Lambda_calculus)”的元语言 —— 遵循 "`everything is parser`"原则。支持变量、函数和递归，以及复杂逻辑的编写，而且它的语言特性还在不断的演进当中。

实现层面上， `lexpsr` 由两层组成：`lexpsr_core` 和 `lexpsr_shell`，后者是前者的封装和扩展。通常来说你不会直接与 `lexpsr_core` 打交道，`lexpsr_core` 仅实现了上下文无关语言的解析能力；`lexpsr` 的主要语言特性都是在 `lexpsr_shell` 层实现的。

### Prerequisites

*  C++ 最低标准要求： `C++ 17`
*  支持的编译器：`g++`/`clang++`/`MSVC`。其中 `Visual Studio` 最低版本要求为   `Visual Studio 2019` 。

## 源码快速上手示例

```cpp
#define LEXPSR_SHORT_KEYWORDS // 启用短关键字: psr & decl_psr
#include "lexpsr.h"

int foo() {
    using namespace lexpsr_shell;

    // 可以处理“非负整数加法表达式”的文法： 比如 1 + 200 = 201
    // <lexpsr 文法定义开始>
    decl_psr(num);
    psr(expr) = (num, "+", num, "=", num);                         // 伪代码： psr expr = num "+" num "=" num;
    psr(num)  = (range('1', '9'), range('0', '9')[any_cnt]) | "0"; // 等价的正则表达式： /[1-9][0-9]*|0/
    // </lexpsr 文法定义结束>

    // num 被识别成功后的回调动作
    num <<= [](const ActionArgs& args) {
        std::cout << args.m_action_material.m_token.to_std_string() << std::endl;
        return true;
    };

    // 可以被识别的语言示例：
    const std::string script = R"(

         23423 + 1032 
      = 24455

    )";

    // 识别参数
    std::size_t offset = 0;
    core::Context ctx;
    std::string err;

    // 设置白字符
    ctx.SetWhiteSpaces(wss); // or `ctx.SetWhiteSpaces(Parser::EatWss);`

    // 识别扫描脚本
    core::ScanState ss = expr.ScanScript(script.data(), script.size(), offset, ctx, err);
    if (ScanState::OK != ss || script.size() != offset) {
        std::cerr << err << std::endl;                              // 错误信息
        std::cerr << ctx.ErrorPrompts(offset, script) << std::endl; // 错误提示详情
    }
    else {
        assert(ScanState::OK == ss && script.size() == offset);
        auto res = InvokeActions(ctx, err);  // 触发被识别成功后的回调动作
        if (!res.first) {
            std::cerr << err << std::endl;
        }
    }
}

```

## LANGUAGE FEATURES

### 写在前面

语言设计受到的制约：因为 `lexpsr in cpp` 是 C++ 层面上的 `DSL`，所以它的语法受到 [`C++ 操作符运算符重载规则（operator overloading）`](https://en.cppreference.com/w/cpp/language/operators) 和 [`C++ 操作符运算符优先级规则（operator precedence）`](https://en.cppreference.com/w/cpp/language/operator_precedence) 的限制约束。

### `parser` 的声明

1. 普通 `parser`

   ```cpp
   psr(parser_name); // 声明一个 Parser， 名称叫做 parser_name，且未绑定任何产生式
   ```

2. 预声明 `parser`

   ```cpp
   decl_psr(parser_name);  // 声明一个 Parser，名称叫做 parser_name，且未绑定任何产生式
   ```

   它通常会被用在“递归结构”、“递归函数”、“函数局部变量”等场景下。

   严格来说，以下场景必须使用 `decl_psr`：

    * 当你在一个产生式中使用一个尚未被绑定的 `parser` 时候；
    * 当你想对一个已经被绑定了的 `parser` 做出任何修改的时候。

   如果你仍然搞不清楚是该使用 `psr(...)` 还是 `decl_psr(...)`，那么在忽略性能的情况下可以都使用 `decl_psr`。

### `parser` 绑定

一个 `parser` 在声明时，通常会直接绑定一个产生式，用符号 `=` 来完成绑定。比如，将一个字符串类型的 `parser "abc"` 绑定到 `parser a` 上： 

   ```cpp
   psr(a) = "abc";
   ```

   或
   ```cpp
   decl_psr(a) = "abc";
   ```

### 产生式

从“形式语言理论”角度来说，`产生式` 是一个 `parser` 的正闭包，即 “ $expr = parser^+$ ” 。

`parser` 通过各种组合（结构组合、函数组合等等）之后也是 `parser`，它构成一个 `parser` 的 `产生式`。

未被绑定任何 `产生式` 的 `parser`，在识别过程中，程序会报告致命错误。

### 字符串字面值 parser

```cpp
psr(s1) = "abc"_psr;  // 字符串字面值 parser 一般写法
psr(s2) = "abc";      // 字符串字面值 parser 简写
```

`parser s1` 与 `parser s2` 是等价的，都是“`终结符`”的一种，都能识别`"abc"` 这样的语言。

大部分情况下 “字符串字面值 `parser`” 可以不用添加 `_psr` 后缀：`lexpsr` 没有歧义的能推导出该字面值是 `parser` 的情况下都可以不用添加 `_psr` 后缀。

必须要添加 `_psr` 的情况（C++ 语法的限制），即从书写的上下文中，字面值无法被推导出 `parser` 的情况举例：

* 全是由字符串字面值组成的`分支`或`序列`： ~`"abc" | "def" | "xyz"`~ 或 ~`("abc", "def", "xyz")`~ 是错误的，`分支`和`序列`在构建时，运算符两边至少有一个字面值能被推导出 `parser` 才可以。可以写成 `"abc"_psr | "def" | "xyz"` 或 `("abc", "def"_psr, "xyz")` 等形式都是可以的。由于 `|` 与 `,`(或`'-'`) 都是“左结合”的运算符，所以只在 `"xyz"` 上加 `_psr` 是不行的： ~`"abc" | "def" | "xyz"_psr`~ 是错误的。
* 字符串字面值 `parser` 的 `循环`： `psr(a) = "a"[{3, 4}];` 是错误的，必须写成 `psr(a) = "a"_psr[{3, 4}];`
* 函数或函数类似物的返回值类型自动推导：`[]() { return "a"; }` 返回值是返回的字符串类型，`[]() { return "a"_psr; }` 返回值类型才是 `parser`。  


**_如果你分不清什么时候必须要加 `_psr` 后缀，什么时候可以不加 `_psr` 后缀，那么统一对字符串字面值都加后缀 `_psr` 就准保正确。_**

### 序列结构

序列结构表示 `parser` 按照书写顺序执行，当序列结构中任意一 `parser` 识别失败（失配或致命错误），那么整个序列结构都将失败（失配或致命错误）。

比如：

```cpp
psr(s1) = "abc";
psr(s2) = "def";
psr(s3) = "ghi";
psr(seq) = (s1, s2, s3); // 顺序结构
```

`s1`、`s2` 与 `s3` 组成一个顺序结构，用 `,` 连接。示例中 `parser seq` 可以识别这样的语言：`"abcdefghi"`。

注意，由于 `C++` 语言的限制，`s1`、`s2`、`s3` 只能用符号连接，不能直接写成 `psr(seq) = s1 s2 s3`，这里在语言设计时，选用了 `,` 作为序列的连接符，但是由于在 C++ 语言中 `,` 的优先级最低，甚至比 `=` 还低，所以**序列结构一定要用一对`(` `)`括起来**，以提高它的优先级。

如果您嫌书写加括号太麻烦，也可以使用 `-` 来做序列连接符：`psr(seq) = s1 - s2 - s3;` 也是可以的，但建议一个项目中的书写风格尽量保持一致，不要混用 `,` 与 `-`。

### 循环结构

```cpp
psr(a) = "a";
psr(loop1) = a[{2, 40}]; // C++23 之下可以直接书写成 psr(loop1) = a[2, 40]; // 量词不必被一对 {} 扩起来
```

量词 `{2, 40}` 表示 `loop1` 是由 `parser a` 循环至少 `2` 次，最多 `40` 次构成的，如果循环条件不满足，则 `loop1` 识别失败（失配）。

#### 循环量词

“循环量词”是修饰循环体的循环次数的标记，即 `[..]` 里面的内容。语言内置了多个便捷量词：

| 便捷量词示例 | 等价量词示例 |
| --- | --- |
| `a[at_least_1]` | `a[at_least(1)]` <br/> 或 `a[loop_cnt(1, ~uint64_t(0))]` <br/> 或 `a[{1, ~uint64_t(0)}]` <br/> 或 C++23 : `a[1, ~uint64_t(0)]`  | 
| `a[at_most_1]`  | `a[at_most(1)]` <br/> 或 `a[loop_cnt(0, 1)]` <br/> 或 `a[{0, 1}]` <br/>或 C++23 : `a[0, 1]` |
| `a[at_least(n)]` n 为大于等于 0 的 C++ 整数变量 | `a[loop_cnt(n, ~uint64_t(0))]` <br/> 或 `a[{n, ~uint64_t(0)}]` <br/>或 C++23 :  `a[n, ~uint64_t(0)]` |
| `a[at_most(n)]` n 为大于等于 0 的 C++ 整数变量 |  `a[loop_cnt(0, n)]` <br/> 或 `a[{0, n}]` <br/>或 C++23 : `a[0, n]` |


#### 循环的局限性

```cpp
psr(x) = ("a"_psr[at_most_1], "b", "c");        // 伪代码：psr x = a? b c;
psr(y) = ("a" | epsilon, "b", "c");             // 伪代码：psr y = (a | '') b c; 
psr(z) = ("a"_psr, "b", "c") | ("b"_psr, "c");  // 伪代码：psr z = (a b c) | (b c);
```

`parser` `x` `y` `z` 三者的是什么关系呢？

1. `x` 等价于 `y`
2. `x` 与 `y` 都不等价于 `z`;

原因是：_待补充~~~~~~~~~~~~~~~~_


### 分支结构
#### 有序分支

有序分支由 `|` 连接而成：

```cpp
psr(a) = "abc";
psr(b) = "xy";
psr(c) = "123";
psr(branch0) = a | b | c;
```
示例中 `parser branch0` 能识别的语言为：{ `"abc"`, `"xy"`, `"123"` }。

`有序分支结构` 之所以被称之为“有序”，是因为它是按照书写的左右顺序进行识别的分支的。

**_当一个分支被识别成功就不再继续识别它右边的分支，并报告此分支结构识别成功；如果所有分支都识别失败则该分支结构也会被识别失败。_**

比如：

```cpp
psr(branch1) = "ab"_psr | "abc";
```

`parser branch1` 可接受的语言为： { `"ab"` }，并能识别 `"abc"`。

原因是 `parser branch1` 是有序分支，当输入 `"abc"` 时，会先尝试识别最左边的分支 `"ab"_psr`，此分支被识别成功，那么就不会继续识别下一个分支 `"abc"_psr`，`branch1` 的识别职责完成；而输入中最后一个字符 `'c'` ，则需交付给其它后继 `parser` 处理。

#### 字符集

字符集也属于分支范畴，一个字符集最多只能识别 1 个 `8 bit` 的字符，其可识别的值域为 `['\x00'-'\xff'] 或 epsilon`，所以字符集也属于`终结符`。_这里的 `epsilon` 就是 `ϵ`，形式语言理论中表示“空字符”_。

##### 正字符集
构建一个正字符集有以下几种方式：

1. `range(...)` 函数

   ```cpp
   psr(a_to_z)  = range('a', 'z');                       // 可识别语言等价于正则表达式：/[a-z]/
   psr(alpha)   = range('a', 'z')('A', 'Z');             // 可识别语言等价于正则表达式：/[a-zA-Z]/
   psr(alnum)   = range('a', 'z')('A', 'Z')('0', '9');   // 可识别语言等价于正则表达式：/[a-zA-Z0-9]/
   psr(anyChar) = range('\x00', '\xff');                // 可识别语言等价于正则表达式：/[\x00-\xff]/
   ```

2. `set(...)` 函数

   ```cpp
   psr(abc) = set("abc"); // 可识别语言等价于正则表达式：/[abc]/
   psr(eps) = set("");    // 可识别语言等价于 epsilon ： 空字符
   ```

3. `set` 与 `range` 连用
   
   ```cpp
   psr(charset0) = set("wsx")('0', '9')('\x00', '\x0a'); // 可识别语言等价于正则表达式： /[wsx0-9\x00-\x0a]/
   ```

##### 负字符集

1. `negative_range()` 函数

   ```cpp
   psr(n_a2c) = negative_range('a', 'c'); // 可识别语言等价于正则表达式：/[^a-c]/ 
   ```

2. `negative_set()` 函数

   ```cpp
   psr(n_abc)   = negative_set("abc"); // 可识别语言等价于正则表达式：/[^abc]/ 
   psr(anyChar) = negative_set("");    // 可识别语言等价于正则表达式：/[^]/ 或 /[\x00-\xff]/ 。 注： 有些正则引擎不支持 [^] 的写法。
   ```

3. 不支持负字符集的连用
4. 负字符集与正字符集连用 

   不推荐使用，因为它并够不直观：
   ```cpp
   psr(chatset1) = negative_set("abcdefghijklmnopqrstuvwxyz")('0', '9')('a', 'b'); 
   ```
   `parser charset1` 等价的正则表达式为 `/[^abcdefghijklmnopqrstuvwxyz]|[0-9a-b]/`，也等价于 `/[^c-z]/`。

### parser 的识别回调


* 可以将一个签名为 "`bool(const ActionArgs&)`" 的可调用物（函数、C++ 仿函数、lambda、C++ 函数包装器等），设置给任意一个 `parser` 实例
* 被设置识别回调的 `parser` 仍然是一个 `parser`。

可调用物的返回值为 `bool`：`true` 表示成功，继续执行下一个识别回调；`false` 表示失败，立刻停止执行后续识别回调，并返回。

```cpp
psr(abc0) = "abc"      <<= [](const ActionArgs&) { return true; };
decl_psr(abc1) = "abc" <<= [](const ActionArgs&) { return true; };

abc1 <<= [](const ActionArgs&) { return true; };

psr(xyz) = "xyz" 
    <<= [](const ActionArgs&) { return true; }
    <<= [](const ActionArgs&) { return true; };
```

`struct ActionArgs` 的定义如下：
```cpp
struct ActionArgs {
    const ActionMaterial& m_action_material;  // 识别节点产生的数据，主要是 token 信息。
    Context&              m_contex;           // 识别上下文
    std::string&          m_error_message;    // 当需要让识别回调返回 false 时，传出的错误信息。
};
```

### 递归结构
#### 递归下降分析法的局限性
### 致命判断
### 逻辑否
### 自定义 parser 函数
### lambda 函数
#### 函数声明
#### 函数应用
#### 科里化
### 递归函数
### 整数与字符串
### 正则表达式



## EXTRA
### Newcomer Examples
### Frequently Asked Questions
