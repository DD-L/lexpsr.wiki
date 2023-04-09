Welcome to the lexpsr wiki!

# lexpsr in cpp 使用手册
## 概述
### 简介

`lexpsr in cpp` （简称 `lexpsr`）是由 `C++` 编写的，并以 C++ 语法为基础的 `DSL`(`Domain Specific Language`) ，可被用作解析“形式语言”的“**元语言**”，同时它也可以被看做一个小巧的 `C++ header-only` 的代码库，提供“丰富的”和“较好一致性的” `APIs`。

在做语言解析工作时，它采用的是“递归下降分析法”，对词法(`lexical analysis`)和语法(`parsing`)同时进行分析，所以它被称作 `lexpsr`。需要注意的是，`lexpsr` 不局限于对上下文无关语言的语法分析。

事实上，虽然它很擅长“形式语言解析领域”，但它的的能力并不局限于此，因为 `lexpsr` 是支持 “[`lambda calculus`](https://en.wikipedia.org/wiki/Lambda_calculus)”的元语言 —— 遵循 "`everything is parser`"原则。支持变量、函数和递归，以及复杂逻辑的编写，而且它的语言特性还在不断的演进当中。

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

## LANGUAGE FEATURES & TUTORIALS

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

字符串字面值 `parser` 是通过 `C/C++` 字符串字面值来构造出的一个 `string parser`，而 `string parser` 属于终结符。

```cpp
psr(s1) = "abc"_psr;  // 字符串字面值 parser 一般写法
psr(s2) = "abc";      // 字符串字面值 parser 简写
```

`parser s1` 与 `parser s2` 是等价的，都是“`终结符`”的一种，都能识别 `"abc"` 这样的语言。

大部分情况下 “字符串字面值 `parser`” 可以不用添加 `_psr` 后缀：`lexpsr` 没有歧义的能推导出该字面值是 `parser` 的情况下都可以不用添加 `_psr` 后缀。

必须要添加 `_psr` 的情况（C++ 语法的限制），即从书写的上下文中，字面值无法被推导出 `parser` 的情况举例：

* 全是由字符串字面值组成的`分支`或`序列`： ~`"abc" | "def" | "xyz"`~ 或 ~`("abc", "def", "xyz")`~ 是错误的，`分支`和`序列`在构建时，运算符两边至少有一个字面值能被推导出 `parser` 才可以。可以写成 `"abc"_psr | "def" | "xyz"` 或 `("abc", "def"_psr, "xyz")` 等形式都是可以的。由于 `|` 与 `,`(或`'-'`) 都是“左结合”的运算符，所以只在 `"xyz"` 上加 `_psr` 是不行的： ~`"abc" | "def" | "xyz"_psr`~ 是错误的。
* 字符串字面值 `parser` 的 `循环`： `psr(a) = "a"[{3, 4}];` 是错误的，必须写成 `psr(a) = "a"_psr[{3, 4}];`
* 函数或函数类似物的返回值类型自动推导：`[]() { return "a"; }` 返回值是返回的字符串类型，`[]() { return "a"_psr; }` 返回值类型才是 `parser`。  


**_如果你分不清什么时候必须要加 `_psr` 后缀，什么时候可以不加 `_psr` 后缀，那么统一对字符串字面值都加后缀 `_psr` 就准保正确。_**

### 序列结构

序列结构也叫“顺序结构”，表示 `parser` 按照书写顺序执行，当序列结构中任意一 `parser` 识别失败（失配或致命错误），那么整个序列结构都将失败（失配或致命错误）。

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

`parser branch1` 可接受的语言为： { `"ab"` }，并不能识别 `"abc"`。

原因是 `parser branch1` 是有序分支，当输入 `"abc"` 时，会先尝试识别最左边的分支 `"ab"_psr`，此分支被识别成功，那么就不会继续识别下一个分支 `"abc"_psr`，`branch1` 的识别职责完成；而输入中最后一个字符 `'c'` ，则需交付给其它后继 `parser` 处理。

#### 字符集

字符集也属于分支范畴，一个字符集最多只能识别 1 个 `8 bit` 的字符，其可识别的值域为 `['\x00'-'\xff'] 或 epsilon`，所以字符集也属于`终结符`。_这里的 `epsilon` 就是 `ε`，形式语言理论中表示“空字符”（或叫“空串”）_。

##### 正字符集
构建一个正字符集有以下几种方式：

1. `range(...)` 函数

   ```cpp
   psr(a_to_z)  = range('a', 'z');                       // 可识别语言等价于正则表达式：/[a-z]/
   psr(alpha)   = range('a', 'z')('A', 'Z');             // 可识别语言等价于正则表达式：/[a-zA-Z]/
   psr(alnum)   = range('a', 'z')('A', 'Z')('0', '9');   // 可识别语言等价于正则表达式：/[a-zA-Z0-9]/
   psr(anyChar) = range('\x00', '\xff');                 // 可识别语言等价于正则表达式：/[\x00-\xff]/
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
   psr(charset1) = negative_set("abcdefghijklmnopqrstuvwxyz")('0', '9')('a', 'b'); 
   ```
   `parser charset1` 等价的正则表达式为 `/[^abcdefghijklmnopqrstuvwxyz]|[0-9a-b]/`，也等价于 `/[^c-z]/`。

### parser 的识别回调


* 可以将一个签名为 "`bool(const ActionArgs&)`" 的可调用物（函数、C++ 仿函数、lambda、C++ 函数包装器等），设置给任意一个 `parser` 实例
* 被设置识别回调的 `parser` 仍然是一个 `parser`。

可调用物的返回值为 `bool`：`true` 表示成功，继续执行下一个识别回调；`false` 表示失败，立刻停止执行后续识别回调，并返回。

注册 `parser` 的识别回调，需要用到 `<<=` 运算符，比如：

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

由于递归结构自身的特性，构成递归的 `parser` 必须使用 `decl_psr(...)` 关键字进行声明实例。

```cpp
decl_psr(rec) = ("abc", rec.weak()) | "xyz";
```

示例中的 `parser rec` 能接受的语言为：`{ "abcxyz", "abcabcxyz", "abcabcabcxyz", ... }`。

书写递归结构时，须注意以下三点：
* 注意递归的结束条件，否则会死循环或运行期爆栈；
* 递归 `parser` 必须用 `decl_psr(...)` 关键字进行声明实例；
* 由于 `lexpsr in cpp` 的 `decl_psr(...)` 是使用 `C++` 的 `共享指针`（`std::shared_ptr<Parser>`） 实现的，其引用计数的底层机制，会存在由 _“自指问题”_ 带来的循环引用内存泄露风险。所以在示例中，`rec` 对自身的引用，须使用 `.weak()` 函数传递自身的弱引用，才能保证它不会内存泄漏。

   > 在（形式）逻辑系统中，“自指”通常会引发一些问题，比如世人较为津津乐道的有：罗素的集合悖论、理发师悖论、图灵机的停机不可判定问题等等等等，这一类问题分别由哥德尔和图灵等人，对应的给出极其深刻的解释和证明。一般来说，必须对这套系统加以限制才能避免这类问题，或者需要添加系统之外的机制来打补丁才能避免。

   > 依托 `C++` 语法机制实现的 `lexpsr` 的语言，存在着一些局限性。在 `C++` 语言的这一层次，`lexpsr` 没办法漂亮地解决 `decl_psr(...)` 的自指问题。为了不禁止对“递归”逻辑的表达，且方便实现内存管理，须用 `.weak()` 打补丁方式才能避免内存错误。除非 `lexpsr` 的语法是一套不依赖 `C++` 的语言机制实现的，递归中的自指引发的内存问题，就可以在这套语言的编译期间解决。当然也可以不用 `std::shared_ptr<Parser>`，而选择持有一套内存收集器机制来规避这个问题（ _但是很遗憾，我暂时还没有实现它 :(_ ）。

关于 `.weak()` 的使用技巧：写完文法之后，如果担心遗忘`.weak()`，可以用 `valgrind` 或 `sannitizer` 跑以下程序，如果报告内存泄漏，则对由`decl_psr(...)` 关键字进行声明的 `parser` 实例添加 `.weak()` 即可。

#### `左递归` 和 `右递归`

递归结构中的递归构型：`左递归` 和 `右递归`（包括 `最右递归`）。

`左递归`和`右递归`是指在产生式中，如果一个非终结符的某个产生式的第一个符号是它本身，那么这个产生式就是左递归的。如果一个非终结符的某个产生式的第一个符号不是它本身，那么这个产生式就是右递归的。 

举个例子，对于下面这个文法： 

```
A -> Aα | β
```

如果 `α` 以 `A` 开头，那么这个文法就是左递归的。如果 `α` 不以 `A` 开头，那么这个文法就是右递归的。

#### 最右递归

下面的 `parser rec_psr0` 示例就属于 “`最右递归`” 构型，所有的“`最右递归`”都可以转换为循环的形式：

```cpp
decl_psr(rec_psr0) = ("abc", rec_psr0.weak()) | "xyz";
psr(loop_psr0)     = ("abc"_psr[any_cnt], "xyz");
```

`rec_psr0` 与 `loop_psr0` 是两个等价的 `parser` 实例，它们接受的语言相同，都是 `{ "(abc)*xyz" }`。

_`*` 就是 `（一个语言的克林）闭包`，这里 `(abc)*` 表示 `abc` 0 次或多次重复。_

> 在形式语言理论中，闭包运算符 `*` 用于表示一个语言的[克林闭包](https://zh.wikipedia.org/wiki/%E5%85%8B%E8%8E%B1%E5%B0%BC%E6%98%9F%E5%8F%B7)。对于一个语言 `L`，它的克林闭包 `L*` 定义为：
>
> ```
> L* = { w1 w2 ... wn | n >= 0 and wi ∈ L for all i }
> ```
> 
> 也就是说，`L*` 包含了所有由 `L` 中的字符串连接而成的字符串，包括空字符串。注意，当 `n = 0` 时，连接得到的字符串是空字符串。
> 在正则表达式中，闭包运算符 `*` 也有类似的含义。它表示一个字符或字符集可以出现零次或多次。例如，正则表达式 `a*` 可以匹配空字符串、`a`、`aa`、`aaa` 等。


伪代码可以更直观一些：
```
A = aA | b;  // 最右递归

等价的（递归下降分析法的）伪代码：
fn A = () {
   if (eat('a')) {
        return A();   // tail rec call 
   }
   else {
        return eat('b');
   }
}

进而等价伪代码：

fn A = regex(/a*b/);
```


#### 右递归

```cpp
decl_psr(rec_psr1) = ("a", rec_psr1.weak(), "b") | "c";
```

它能接受的语言为 ： `{ "abc", "aabbc", "aaabbbc", "aaaabbbbc", ... }`。

#### 左递归

下面文法属于 `左递归` 构型：

```cpp
decl_psr(rec_psr2) = (rec_psr2.weak(), "abc") | "xyz";
```

_**注意：`左递归` 会造成无限循环问题**_

#### 语法分析算法介绍

> “`递归下降分析法`” 是一种自顶向下的语法分析方法，它是通过递归调用函数来实现的。在递归下降分析法中，每个非终结符都对应一个函数，该函数的主体部分就是该非终结符的产生式右部。当分析器遇到一个非终结符时，它会调用该非终结符对应的函数，然后递归地调用该函数中的其他非终结符，直到所有的非终结符都被处理完毕。

语法分析算法除了 `lexpsr` 采用的“递归下降分析法”，还有：

> “自顶向下的预测分析法”（Top-down predictive parsing）：该方法根据产生式的右部首符号集合构造预测分析表，然后从输入串的左端开始，依次进行推导和匹配操作，直到推出整个句子或者无法匹配。

> “自底向上的移进-归约分析法”（Shift-reduce parsing）：该方法从输入串的左端开始，通过移进动作将输入符号压入栈中，然后不断尝试进行归约操作，直到将整个句子规约为起始符号。

> “LR(k)分析法”：该方法是自底向上的一种分析方法，它使用一个由状态、符号和动作组成的LR分析表来分析输入串，并且允许最大向前看k个输入符号。在这种方法中，文法必须满足SLR、LR(1)等性质。

> “LL(k)分析法”：该方法是自顶向下的一种分析方法，它使用一个由状态、符号和动作组成的LL分析表来分析输入串，并且允许最大向前看k个输入符号。在这种方法中，文法必须满足LL(1)等性质。

> 等等

左递归的无限循环问题不仅仅出现在“递归下降分析法”中，也可能出现在其他语法分析算法中。例如，对于LR(k)语法分析器，如果存在左递归，则可能会导致LR项集无限增长，进而导致算法无法终止。

因此，在设计语法规则时需要尽可能避免使用`左递归`，或者进行`左递归消除`以避免出现无限循环的问题。

#### 左递归消除

左递归会导致递归下降分析法进入死循环，因此需要消除。

左递归有两种情况：“`直接左递归`”和“`间接左递归`”。

* “直接左递归”是指文法中存在一个非终结符A，使得A可以推出一个以A开头的产生式，并且这个产生式的第二个符号是该非终结符的某个后继符号。
* “间接左递归”是指文法中存在两个非终结符A和B，使得A可以推出一个以B开头的产生式，而B又可以推出一个以A开头的产生式。

消除直接左递归的方法是将文法中所有以 A 开头的产生式改写成以其他非终结符开头的产生式，而消除间接左递归的方法是先将文法中所有间接左递归转化为直接左递归，再消除直接左递归。

1. 直接左递归消除

   假设有一个文法：`A -> Aa | b`，其中 A 是非终结符，a 和 b 是终结符。

   这个文法中存在左递归，因为 A 可以推出一个以 A 开头的产生式 `Aa` 。

   为了消除左递归，我们可以将这个文法改写成：`A -> bA’，A’ -> aA’ | ε`。这样就消除了左递归。

   即

   ```cpp
   decl_psr(A) = (A.weak(), "abc") | "xyz";
   ```

   `A` 消除左递归后为：

   ```cpp
   decl_psr(rec_aux) = ("abc", rec_aux.weak()) | epsilon;  // A'
   psr(A)            = ("xyz", rec_aux);                   // A
   ```

   可以发现它(`rec_aux`)被转换为了“最右递归”构型，也就可以进一步等价转换为循环结构：
   ```cpp
   psr(rec_aux) = ("abc"_psr[any_cnt], epsilon);
   ```

   消除 `epsilon`
   ```cpp
   psr(rec_aux) = "abc"_psr[any_cnt];
   ```

   代入 `A`, 得
   ```cpp
   psr(A) = ("xyz", "abc"_psr[any_cnt]);
   ```

2. 间接左递归消除

   假设有一个文法：`S -> Aa | b，A -> Sc | d`，其中 `S` 和 `A` 是非终结符，`a`、`b` 和 `c` 是终结符。这个文法中存在间接左递归，因为 `S` 可以推出一个以 `A` 开头的产生式 `Aac`，而 `A` 又可以推出一个以 `S` 开头的产生式 `Sca`。

   为了消除间接左递归，我们可以先将文法中所有间接左递归转化为直接左递归，即将 `A` 带入 `S`，改写成 `S -> Sca | da | b`。然后再消除直接左递归，得到如下文法：`S -> daS' | bS'，S' = caS' | ε`。

   即

   ```cpp
   decl_psr(A);
   decl_psr(S) = (A.weak(), "a") | "b";   // S
   A           = (S.weak(), "c") | "d";   // A
   ```

   `A` 和 `S` 消除左递归后为：

   ```cpp
   decl_psr(aux) = ("c"_psr, "a", aux.weak()) | epsilon;   // S'     
   psr(S)        = ("d"_psr, "a", aux) | ("b", aux);       // S
   ```

   观察到 `aux` 是一个最右递归，所以可以将其转换为循环形式：
   ```cpp
   psr(aux) = (("c"_psr, "a")[any_cnt], epsilon);
   ```

   消除 `epsilon`
   ```cpp
   psr(aux) = ("c"_psr, "a")[any_cnt]; // or "ca"_psr[any_cnt]
   ```

   待入 `S` 得：
   ```cpp
   psr(S) = ("d"_psr, "a", "ca"_psr[any_cnt]) | ("b", "ca"_psr[any_cnt]);  // S
   ```

#### “最右递归” 和 “左递归” 的知识总结：

“最右递归” 和 “左递归” 存在对称关系，形式化表达如下：

> 在形式语言理论中，闭包运算符 `*` 用于表示一个语言的[克林闭包](https://zh.wikipedia.org/wiki/%E5%85%8B%E8%8E%B1%E5%B0%BC%E6%98%9F%E5%8F%B7)。

1. “直接最右递归” 和 “直接左递归” 的对称性

   ```
   A -> aA | b;   <=>   A -> (a*)b;    // 直接最右递归，它是将 “尾递归函数” 优化成 “循环迭代” 的理论基础
   A -> Aa | b;   <=>   A -> b(a)*;    // 直接左递归
   ```

2. “间接最右递归” 和 “间接左递归” 的对称性（以 `A -> B, B -> A` 为例）
   
   ```
          A -> aB | b; B -> cA | d;  // 间接最右递归
     <=>  A -> (ac)*(ad | b);        //   其循环的等价形式

          A -> Ba | b; B -> Ac | d;  // 间接左递归
     <=>  A -> (ad | b)(ac)*;        //   其循环的等价形式
   ```

   推导如下：

   * 间接最右递归
     ```
     A -> aB | b;
     B -> cA | d;
     ```
   
     将 `B` 代入 `A`
     ```
     A -> acA | ad | b;
     ```

     得到 A 的直接最右递归，则进一步，根据直接最右递归转换等式 `A -> aA | b;   <=>   A -> (a*)b;`，它等价于

     ```
     A -> (ac)*(ad | b);
     ```

   * 间接左递归
     ```
     A -> Ba | b;
     B -> Ac | d;
     ```
   
     将 `B` 代入 `A`，得
     ```
     A -> (Ac | d)a | b -> Aca | da | b;
     ```

     得到一个关于 `A` 的直接左递归，则进一步，根据直接左递归转换等式 `A -> Aa | b;  <=>   A -> b(a)*;`，它等价于
     ```
     A -> da(ca)* | b(ca)* -> (ad | b)(ac)*;
     ```
   
   如果你有兴趣，可以自行推导下  `A -> B, B -> C, C -> A` 或者更一般的间接（左/最右）递归的形式的循环等价形式。


### 致命条件 Parser

`fatal_if(cond_parser, fatal_message)` 函数可以构建一个“致命条件” `parser` 实例。

```cpp
psr(p) = ("abc", fatal_if("xyz", "fatal message ....."));
```

在 `parser p` 的识别过程中，"abc" 被识别成功之后，接着跟着 "xyz", 则会报告 `"fatal message ....."` 致命错误信息，并停止分析。

**注意： `fatal_if(cond_parser, "fatal_message")` 不会消耗字符，无论 `cond_parser` 是否识别成功。**

无条件致命错误可以用： `fatal_if(epsilon, "msg")` 来表达，比如：

```cpp
psr(hex) = ("0x", range('0', '9')('a', 'f')('A', 'F')[{2, 2}]) |  fatal_if(epsilon, "Illegal hexadecimal numbers");
```

可以在文法层面保证引导词 “`0x`” 后面必须紧跟 `/[0-9a-fA-F]{2}/`，否则就报告致命错误。

_`fatal_if(...)` 中的 `cond` 如果出现 `fatal` 的状态，则 `fatal_if(...)` 函数也是 `fatal` 的状态。_

### 逻辑否

`next_not(parser)` 函数是参数 `parser` 的否定，即当参数 `parser` 识别成功，`next_not(parser)` 将会失配；当参数 `parser` 失配，`next_not(parser)` 会识别成功；当参数 `parser` 识别遇到致命错误， `next_not(parser)` 也将会是致命错误。即它满足以下[`三值逻辑`](https://en.wikipedia.org/wiki/Three-valued_logic)关系：

```
not True = False;
not False = True;
not Fatal = Fatal;
```

比如

```cpp
psr(a) = ("abc", next_not("xyz"));
```

表示 "abc" 后面不能是 "xyz"，否则失配。

`next_not()` 函数不消耗任何字符。 


### 自定义 parser 函数

比如：

```cpp
psr(eat_space) = $([](const ScanArgs& args) -> ScanState {
   if (args.m_offset < args.m_length && (std::isspace((uint8_t)args.m_script[args.m_offset]))) {
       ++args.m_offset;
       return ScanState::OK;
   }
   return ScanState::Dismatch;
});
```

`struct ScanArgs` 定义如下： 

```cpp
struct ScanArgs {
    const char*  m_script = nullptr;   // 输入的语言
    std::size_t  m_length = 0;         // m_script 的有效长度
    std::size_t& m_offset;             // 当前识别到的位置
    Context&     m_contex;             // 识别上下文
    std::string& m_error_message;      // 识别错误时，需要传出的错误信息
};
```

`enum ScanState 的定义如下：`

```cpp
enum class ScanState { 
     OK = 0,   // 识别成功
     Dismatch, // 失配
     Fatal     // 致命错误
}; 
```

你可以用 `C++` 语言实现任意的 “自定义 parser 示例” 函数。这种接口类似于在 `lexpsr` 里面打了一个洞，允许你用 `C++` 的方式做识别。

_**不要滥用 “`自定义 parser 函数`”，推荐只在对性能敏感的地方使用它**_。 因为它的抽象层次较低，大范围使用它可能会带来各种潜在的风险。

### lambda 函数

`lexpsr` 是一个支持 “[`lambda calculus`](https://en.wikipedia.org/wiki/Lambda_calculus)” 的语言。

#### 函数声明

```cpp
psr(l0) = $curry([]() {
   return ("abc"_psr, "xyz");
});

psr(l1) = $curry([](Parser arg) {
   return (arg, "xyz");
});

psr(l2) = $curry([](Parser arg0, Parser arg1) {
   return (arg1, "xyz", arg1);
});

psr(l3) = $curry([](Parser arg0, Parser arg1, const Parser& arg2) {
   return (arg1, "xyz", arg1 | arg2);
});
```

`parser` 实例 `l0`、`l1`、`l2` 和 `l3` 都是函数类型的 `parser`。

`$curry()`是一个高阶函数，它可以接受任意参数个数的函数（或 lambda）。示例中函数（或 lambda）它分别接受 0 个参数、1 个参数、2 个参数 和 3 个参数，为了遵循 `everything is parser` 原则，函数的参数类型和返回值类型必须是 `Parser` 或 `const Parser&`。

#### 函数应用

函数应用的求值策略有两种：“立刻求值” 和 “延迟求值”，可以根据不同的场景使用相应的方式。

##### 立刻求值：`parser.apply(...)` 函数

```cpp
psr(f1) = $curry([](const Parser& arg){
    return "abc" | arg;
});
psr(f1_apply) = f1.apply("xyz");

psr(abc_or_xyz) = "abc"_psr | "xyz";
```

示例中的 `parser f1_apply` 与 `parser abc_or_xyz` 等价，都能接受的语言为： `{ "xzy", "abc" }`。


##### 延迟求值：`parser.with_args(...)` 函数

```cpp
psr(f1) = $curry([](const Parser& arg){
    return "abc" | arg;
});
psr(f1_with_arg) = f1.with_args("xyz");
```

示例中的 `parser f1_with_arg` 并不会立刻应用 "xyz" 这个参数，它只是参数 "xyz" 换成起来，等到 `parser.ScanScript(...)` 的时候才会执行 `.apply("xyz")`。

**_一般在书写文法的时候，`.with_args(...)` 使用的机会比较多，只有极个别的情况才会让你手动调用 `.apply(...)`。_**


#### 科里化

> 在 lambda 演算中，科里化（Currying）是一种将一个多参数函数转换为一系列单参数函数的技术，使得每个单参数函数都可以接受一个参数并返回一个结果。这种转换可以使得函数的使用更加灵活，使得函数的组合更加方便。

> 在 lambda 演算中，科里化可以通过使用柯里化函数来实现。柯里化函数是一个接受一个函数作为参数，并返回一个新的函数的函数。这个新的函数可以将原函数的多个参数转换为一系列单参数函数。例如，对于一个接受两个参数的函数`f(x,y)`，可以使用柯里化函数`curry(f)`来得到一个新的函数`g`，`g`接受一个参数`x`，并返回一个新的函数`h`，`h`接受一个参数`y`并返回`f(x,y)`的结果。这样，我们就可以通过调用`g(x)(y)`来实现调用`f(x,y)`的效果。

> 科里化在函数式编程中被广泛使用，它可以使得函数的组合更加方便，也可以使得函数的复用更加容易。

`lexpsr` 的函数构建过程是柯里化的。

针对以下文法：

```cpp
psr(f1) = $curry([](const Parser& arg0, const Parser& arg1, const Parser& arg2) {
    return arg0 | (arg1, arg2[{2, 4}]);
});

psr(a) = "a";
psr(b) = "b";
psr(c) = "c";

```

1. `parser.apply(...)` 函数

   ```cpp
   psr(f1_apply0) = f1.apply(a).apply(b).apply(c);
   psr(f1_apply1) = f1.apply(a, b).apply(c);
   psr(f1_apply2) = f1.apply(a, b, c);

   psr(f1_apply_x) = f1.apply(a, b);
   psr(f1_apply_y) = f1_apply_x.apply(c);
   ```
   示例中的 `f1_apply0`、`f1_apply1`、`f1_apply2` 和 `f1_apply_y` 都是等价的 `parser`。

2. `parser.with_args(...)` 函数

   ```cpp
   psr(f1_with_arg0) = f1.with_args(a).with_args(b).with_args(c);
   psr(f1_with_arg1) = f1.with_args(a, b).with_args(c);
   psr(f1_with_arg2) = f1.with_args(a, b, c);

   psr(f1_with_arg_x) = f1.with_args(a, b);
   psr(f1_with_arg_y) = f1_with_arg_x.with_args(c);
   ```
   示例中的 `f1_with_arg0`、`f1_with_arg1`、`f1_with_arg2` 和 `f1_with_arg_y` 都是等价的 `parser`。

### 递归函数

“递归函数” 是 `递归结构` 和 `lambda 函数` 的结合体。有时我们想使用递归结构，同时又想利用函数栈变量的概念完成一种语言识别任务，就必须使用“递归函数”。

1. 首先演示没有栈变量参与的“递归函数”
   ```cpp
   decl_psr(rec_fn0) = $curry([rec_fn0 = rec_fn0.weak()]() {
        return ("abc", rec_fn0) | "xyz"; 
   });
 
   decl_psr(rec_fn1) = $curry([&rec_fn1]() {  // 慎用这种捕获器，除非你能保证在函数调用时，rec_fn1 对象的栈变量生命周期还有效
        return ("abc", rec_fn1) | "xyz"; 
   });
   ```

   这里的 `rec_fn0` 与 `rec_fn1` 在识别语言的能力上是一样的，因为递归函数在解释自身时，只要不构成循环引用，捕获器无论是 `[rec_fn0 = rec_fn0.weak()]` 还是 `[&rec_fn1]` 都是一样的（避免自身引用计数自增 1）。

   但是 **`[rec_fn0 = rec_fn0.weak()]` 的写法是最安全的**，因为在函数执行时，`decl_psr(rec_fn1)` 的写法，`[&rec_fn1]` 可能会捕获一个 “悬垂引用”，这取决于你的用法，它受到 C++ 语言底层的限制 —— C++ 语言层面上没有“所有权”和“生命周期”的概念。


2. 然后演示需要利用栈变量特性的“递归函数”

   所谓`栈变量`特性，就是此变量会随着函数栈的弹出而失效，下次进入该函数，栈变量不会受到上一次的污染；或者在递归结构中，栈顶函数每次会重新申请栈变量，而不会污染函数栈下面的变量。最典型的就是 `XML` 的 `node` 中的 `node_name` 的比对，简化版的 XML 结构如下：

   ```cpp
       psr(_) = wss; // 白字符
       psr(ident) = range('0', '9')('a', 'z')('A', 'Z')('_', '_')[at_least_1];
       psr(leaf) = ident;

       decl_psr(node) = $curry([_, leaf, node = node.weak()](const Parser& ident) {
    
           decl_psr(node_name);   // 栈变量
           psr(head) = ("<", _, ident.slice_as_str_psr(node_name), _, ">");
    
           psr(tail) = ("<", _, "/", _,
               (node_name | fatal_if(nop, "The start and end of an xml node do not match.")),
               _, ">");
    
           psr(values) = (leaf | node.with_args(ident))[at_least_1];
           return (_, head, _, values,  _, tail, _);
       });

       psr(root) = (ignore_utf8bom, node.with_args(ident));
   ```

   * `nop` 等价于 `epsilon`；
   * `ignore_utf8bom` 忽略 UFT8 的 `BOM` 头，见其实现；
   * `parser1.slice_as_str_psr(parser2)` 是将 `parser1` 识别成功时所吃掉的 `token` 切片作为一个 `string parser` 给 `parser2`。
   * 栈变量用关键字 `decl_psr` 进行声明并不是必须的，这要看实际应用场景，这里刚好符合 `node_name` 在被 `head` 绑定时，它自身还没有完成绑定的情况（直到`head`识别成功后它才又被赋值），所以这里必须使用 `decl_psr`。

   `parser root` 能接受这样的语言样本：

   ```
         <x1>
             <a>a_v</a>
             <b> b_v < /b>
             <c>
                <c1> 
                    <d1> d1_v </d1>
                    <d2> d2_v </d2>
                </c1>
                <c2> c2_v </c2>
             </c>
         </x1>
   ```

   如果语言替换成
   ```
         <x1>
             <a>a_v</a>
             <b> b_v < /b>
             <c>
                <c1> 
                    <d1> d1_v </d1>
                    <d2> d2_v </d2>
                </c1>
                <c2> c2_v </c2>
             </!cxxx>
         </x1>
   ```

   则会报告以下错误：
   ```
   The start and end of an xml node do not match.
    10 |              </!cxxx>
       |                ^
   ```

   还有一种实现，这里也给出来，它的错误提示更加友好，也更加严谨：

   ```cpp
       psr(_) = wss; // 白字符
       psr(ident) = range('0', '9')('a', 'z')('A', 'Z')('_', '_')[at_least_1];
       psr(leaf) = ident;

       decl_psr(node) = $curry([_, leaf, node = node.weak()](const Parser& ident) {

           decl_psr(tail);
           psr(name_with_cb) = ident.with_slice_callback([tail, _](core::StrRef slice) mutable {
               psr(name) = slice.to_std_string();
               assert(std::get_if<PreDeclPsr>(&tail.m_psr));
               tail = ("<", _, "/", _, name, _, ">");
           });

           psr(head) = ("<", _, name_with_cb, _, ">");
           psr(values) = (leaf | node.with_args(ident))[at_least_1];
           psr(assert_tail) = tail | fatal_if(nop, "The start and end of an xml node do not match.");

           return (_, head, _, values, _, assert_tail, _);
       });

       psr(root) = node.with_args(ident);
   ```

   * `parser1.with_slice_callback(cb)` 函数的含义是 `parser1` 在识别成功后，会调用 `cb` 回调函数。 

### 字符串变量与整数变量

字符串变量与整数变量通常都被用在函数当中。

1. 字符串变量 parser

   你已经在“递归函数”章节的 XML 语言解析时，窥探过字符串变量的用法了，这里再进一步介绍下 `parser1.slice_as_int_psr(parser2, transducer)` 的细节：

   `.slice_as_int_psr(parser2, transducer)` 还有可以接受第二个参数 `transducer`，它的默认值是什么都不做，只将 `parser1` 识别成功后的 `token` 切片，原原本本的传递给 `parser2`，你还可以自定义 `transducer` 的行为，比如将切片先完成 `base64` 解编码这样的任务后再传递给 `parser2`。只要 `transducer` 的实现满足以下约束即可：

   _参数类型是 `core::StrRef` 或 `const core::StrRef&`, 返回值是类型是 `core::StrRef` 或 `const core::StrRef& ` 或 `std::string` 。_

2. 整数变量 parser

   比如下面伪代码：
   ```cpp
   fn loop = (cnt) -> {
        if (cnt > 0) {
            do_something(); // eat_one_byte();
            loop(cnt - 1);
        }
   }
   ```
   用 `lexpsr` 表达就是：

   ```cpp
   decl_psr(loop) = $curry([loop = loop.weak()](const Parser& cnt) { // or `[&loop]
       psr(a) = any_char;
       auto minus = [](auto v1, auto v2) { 
           return v1 - v2; 
       };
       return le(cnt, 0) | (a, loop.with_args(int_op(minus, cnt, 1)));
   });
   ```

   再如：

   ```cpp
   decl_psr(loop) = $curry([loop = loop.weak()]() { // `loop = loop.weak()` or `&loop` 
       psr(a) = any_char;
       psr(b) = any_char;

       decl_psr(int_a);
       psr(c) = (a.slice_as_int_psr<int>(int_a), b);  // c 是由 (a, b) 组成的序列
       return (c, eq(int_a, 0) | loop.with_args());
   });
   ```

   `c` 是由 `a` 和 `b` 组成的序列，`loop` 是循环 `c` 直到，`a` 对应的整数值等于 `0`。
   
几个重要的函数（APIs）：
   * 6 个关系比较函数：`eq(a, b)`、`ne(a, b)`、`gt(a, b)`、`ge(a, b)`、`lt(a, b)`、`le(a, b)`
      分别表示“等于`eq`”、“不等于`ne`”、“大于`gt`”、“大于等于`ge`”、“小于`lt`”、“小于等于`lt`”。 参数 a 和 b 的类型可以是 C++ 整型数据，也可以是 Parser。这些比较函数都是“惰性计算”的，并不立刻返回 “成功（`true`）” 和 “失配(`false`)”。
   * `int_op(op, a, b)`，此函数接受三个参数：
      * 第一个 `op` 是一个函数可调用物，须满足传入两个 C++  整型参数，返回一个 C++ 整型参数。
      * 第二个和第三个参数 `a` 和 `b` 的类型可以是 C++ 整型数据，也可以是 Parser。
   * `parser1.slice_as_int_psr<IntType>(Parser& out, _Trans&& transducer)` 函数，及不同位宽和转序 `transducer`
      * 该函数类似于 `slice_as_int_psr`，它是将 `parser1` 识别成功时的 `token` 切片作为一个 `IntPsr` 赋给参数 `out`
      * 模板参数 `IntType` 是 C++ 整型类型
      * 函数的第二个参数 `transducer` 具有默认值，默认值为 `tools::ToInt<IntType>()`。
         * 模板 `tools::ToInt` 接受两个模板参数，第一个为 `IntType`, 它必须是 C++ 整型类型；第二个参数是可选的，默认是不转字节序（主机字节序），如需转序须传入 `tools::_Net2HostOrder` 给  `tools::ToInt` 的第二个模板参数。
         * 也可以直接将主机字节序函数：`tools::ToU64()` / `tools::ToU32()` / `tools::ToU16()` / `tools::ToU8()` / `tools::ToI64()` / `tools::ToI32()` / `tools::ToI16()` / `tools::ToI8()` 和 网络转主机字节序函数：`tools::N2HU64()` / `tools::N2HU32()` / `tools::N2HU16()` / `tools::N2HU8()` / `tools::N2HI64()` / `tools::N2HI32()` / `tools::N2HI16()` / `tools::N2HI8()` 传递给 `transducer`。



### 正则表达式

_正则表达式功能尚未完成_

## EXTRA

_待补充_

### lexpsr 自动机的局限性

```cpp
psr(x) = ("a"_psr[at_most_1], "a", "b");        // 伪代码：psr x = a? a b;
psr(y) = ("a" | epsilon, "a", "b");             // 伪代码：psr y = (a | '') a b; 
psr(z) = ("a"_psr, "a", "b") | ("a"_psr, "b");  // 伪代码：psr z = (a a b) | (a b);
```

`parser` `x` `y` `z` 三者的是什么关系呢？

1. `x` 等价于 `y`
2. `x` 与 `y` 都不等价于 `z`; _这是由于自动机的构造方式决定的。_

由于 `lexpsr` 自动机构造方式的缺陷，导致 `x`, `y` 不能识别 `"ab"` 这样的语言，而 `z` 则可以将语言 `"ab"` 正确识别。

因为在 `x` 或 `y` 中， `a?` 或 `(a | '')` 与其后继 `parser` `ab` 存在某种形式的公共前缀 `a`，当输入语言 `"ab"` 时，其第一个字符 `'a'` 被 `a?` 或 `(a | '')` 成功消耗，`x` 或 `y` 中的 `parser` `ab` 期望下一个字符应该是 `'a'`，但却输入了 `'b'` 导致 `x` 或 `y` 失配。而 `z` 则不存在这个问题，第一个分支失配了之后，可以尝试匹配第二个分支 `ab`，可以成功识别语言 `"ab"` 。


### Newcomer Examples


_待补充_

### Frequently Asked Questions


_待补充_
