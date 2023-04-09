Welcome to the lexpsr wiki!

# Overview

## Introduction

`lexpsr in cpp` (referred to as `lexpsr` for short) is a `DSL` (Domain Specific Language) written in `C++` and based on `C++` syntax. It can be used as a "`meta-language`" for parsing "`formal languages`". At the same time, it can also be regarded as a small `C++ header-only` code library that providing "rich" and "more consistent" APIs.

When doing language parsing work, it uses the "`recursive descent analysis method`" to analyze lexical analysis and syntax parsing at the same time, so it is called `lexpsr`. It should be noted that `lexpsr` is not limited to syntax analysis of `context-free languages`.

In fact, although it is very good at "formal language parsing", its ability is not limited to this, because `lexpsr` is a meta-language that supports "[`lambda calculus`](https://en.wikipedia.org/wiki/Lambda_calculus)" - following the principle of "`everything is parser`". It supports writing variables, functions and recursion, as well as complex logic, and its language features are still evolving.

At the implementation level, `lexpsr` consists of two layers: `lexpsr_core` and `lexpsr_shell`, the latter is a packaging and extension of the former. Generally speaking, you will not deal directly with lexpsr_core. `lexpsr_core` only implements the parsing ability of `context-free languages`; most of `lexpsr`'s main language features are implemented at the `lexpsr_shell` layer.


## Prerequisites

* Minimum C++ standard requirement: `C++ 17`
* Supported compilers: `g++`/`clang++`/`MSVC`. The minimum version requirement for `Visual Studio` is `Visual Studio 2019`.

# Quick Start Example of Source Code

```cpp
#define LEXPSR_SHORT_KEYWORDS // Enable short keywords: psr & decl_psr
#include "lexpsr.h"

int foo() {
    using namespace lexpsr_shell;

    // Can handle the grammar of "non-negative integer addition expression": for example, 1 + 200 = 201
    // <Beginning of lexpsr grammar definition>
    decl_psr(num);
    psr(expr) = (num, "+", num, "=", num);                         // Pseudo code: psr expr = num "+" num "=" num;
    psr(num)  = (range('1', '9'), range('0', '9')[any_cnt]) | "0"; // The equivalent regular expression : /[1-9][0-9]*|0/
    // </End of lexpsr grammar definition>

    // Callback action after successful recognition of 'num'
    num <<= [](const ActionArgs& args) {
        std::cout << args.m_action_material.m_token.to_std_string() << std::endl;
        return true;
    };

    // Here is an example of a recognizable language:
    const std::string script = R"(

         23423 + 1032 
      = 24455

    )";

    // Recognize parameters:
    std::size_t offset = 0;
    core::Context ctx;
    std::string err;

    // Set white spaces
    ctx.SetWhiteSpaces(wss); // or `ctx.SetWhiteSpaces(Parser::EatWss);`

    // Recognize scanning scripts
    core::ScanState ss = expr.ScanScript(script.data(), script.size(), offset, ctx, err);
    if (ScanState::OK != ss || script.size() != offset) {
        std::cerr << err << std::endl;                              // Error message
        std::cerr << ctx.ErrorPrompts(offset, script) << std::endl; // Error prompt details
    }
    else {
        assert(ScanState::OK == ss && script.size() == offset);
        auto res = InvokeActions(ctx, err);  // Trigger the callback action after being recognized successfully
        if (!res.first) {
            std::cerr << err << std::endl;
        }
    }
}

```


# LANGUAGE FEATURES & TUTORIALS


## Writing in Front

Constraints on language design: Because `lexpsr in cpp` is a `DSL` at the `C++` level, its syntax is constrained by [`C++ operator overloading rules`](https://en.cppreference.com/w/cpp/language/operators) and [`C++ operator precedence rules`](https://en.cppreference.com/w/cpp/language/operator_precedence).

## Declaration of parser

1. Ordinary/Normal Parser

   ```cpp
   psr(parser_name); // Declare a Parser named 'parser_name' that is not bound to any production.
   ```

2. Pre-declared Parser

   ```cpp
   decl_psr(parser_name); // Declare a Parser named 'parser_name' that is not bound to any production.
   ```
   It is usually used in scenarios such as "recursive structures", "recursive functions", "function local variables", etc.

   Strictly speaking, `decl_psr` must be used in the following scenarios:
      * When you use a parser that has not yet been bound in a production;
      * When you want to make any changes to a `parser` that has already been bound.
      
   If you still can't figure out whether to use `psr(...)` or `decl_psr(...)`, then you can use `decl_psr` for all cases without considering performance.   
   

## Parser Binding
      
When declaring a parser, it is usually directly bound to a production using the `=` symbol. For example, a string type `parser "abc"` can be bound to `parser a` like this:

```cpp
psr(a) = "abc"; 
```

or 

```cpp
decl_psr(a) = "abc";
```

## Production

From the perspective of `Formal Language Theory`, a `production` is the positive closure of a `parser`. In other words,  $expr = parser^+$ .

`parser` can be combined in various ways (structural combination, functional combination, etc.) to form another parser, which constitutes a production of the parser.

A parser that is not bound to any `production` will report a fatal error during the recognition process. 



## String Literal Parser


A `string literal parser` is constructed from a C/C++ string literal and is a type of `string parser`, which belongs to the category of terminal symbols. 

There are two ways to write a string literal parser: the general way and the shorthand way. 

For example, `psr(s1) = "abc"_psr;` is the general way to write a `string literal parser`, while `psr(s2) = "abc";` is the shorthand way. 

Both `s1` and `s2` are equivalent parsers that can recognize the language `"abc"`.

In most cases, the `_psr` suffix can be omitted from string literals. 

However, there are some situations where it must be added due to `C++` syntax limitations. For example, 

* When all branches or sequences are composed of string literals: `"abc" | "def" | "xyz"` or `("abc", "def", "xyz")` is incorrect. At least one of the literals in a branch or sequence must be deducible as a parser. It can be written as `"abc"_psr | "def" | "xyz"` or `("abc", "def"_psr, "xyz")`.
* Looping a `string literal parser`: `psr(a) = "a"[{3, 4}];` is incorrect and must be written as `psr(a) = "a"_psr[{3, 4}];`
* Automatic return type deduction for functions or function-like objects: `[]() { return "a"; }` returns a string type, while `[]() { return "a"_psr; }` returns a parser type.

If you are unsure when to add the `_psr` suffix and when it can be omitted, you can always add the `_psr` suffix to all string literals to ensure correctness. 


## Sequence Structure

A `sequence structure`, also known as an `ordered structure`, represents a `parser` that executes in the order in which it is written. If any `parser` in the sequence structure fails to recognize (mismatch or fatal error), then the entire `sequence structure` will fail (mismatch or fatal error).

For example:

```cpp
psr(s1) = "abc";
psr(s2) = "def";
psr(s3) = "ghi";
psr(seq) = (s1, s2, s3); // Sequence structure
```

`s1`, `s2`, and `s3` form a `sequence structure` connected by '`,`'. In the example, parser `seq` can recognize the language `"abcdefghi"`.

Due to `C++ language` limitations, `s1`, `s2`, and `s3` can only be connected by symbols and cannot be written directly as `psr(seq) = s1 s2 s3`. In language design, `,` was chosen as the sequence connector. However, since `,` has the lowest priority in `C++ language`, even lower than `=`, the `sequence structure` must be enclosed in a pair of parentheses `()` to increase its priority.

If you find it too cumbersome to write parentheses, you can also use `-` as the sequence connector: `psr(seq) = s1 - s2 - s3;` is also possible. However, it is recommended that the writing style of a project be consistent and not mixed with `,` and `-`.


## Loop Structure

A `loop structure` is created by specifying a loop quantifier for a parser. The loop quantifier specifies the minimum and maximum number of times the parser can be repeated.

For example:
```cpp
psr(a) = "a";
psr(loop1) = a[{2, 40}]; // or `psr(loop1) = a[2, 40];` in C++23
```
The quantifier `{2, 40}` indicates that `loop1` is composed of parser `a` repeated at least 2 times and at most 40 times. If the loop condition is not met, then `loop1` fails to recognize (mismatch).

There are several convenient quantifiers built into the language:
- `a[at_least_1]` is equivalent to `a[at_least(1)]`, `a[loop_cnt(1, ~uint64_t(0))]`, or `a[{1, ~uint64_t(0)}]` (or `a[1, ~uint64_t(0)]` in C++23)
- `a[at_most_1]` is equivalent to `a[at_most(1)]`, `a[loop_cnt(0, 1)]`, or `a[{0, 1}]` (or `a[0, 1]` in C++23)
- `a[at_least(n)]` where `n` is a C++ integer variable greater than or equal to 0, is equivalent to `a[loop_cnt(n, ~uint64_t(0))]`, or `a[{n, ~uint64_t(0)}]` (or `a[n, ~uint64_t(0)]` in C++23)
- `a[at_most(n)]` where `n` is a C++ integer variable greater than or equal to 0, is equivalent to `a[loop_cnt(0, n)]`, or `a[{0, n}]` (or `a[0, n]` in C++23)


## Branch Structure

### Ordered Branch

An ordered branch structure is created by connecting parsers with the `|` symbol.

For example:
```cpp
psr(a) = "abc";
psr(b) = "xy";
psr(c) = "123";
psr(branch0) = a | b | c;
```
In the example, parser `branch0` can recognize the language `{ "abc", "xy", "123" }`.

An ordered branch structure is called "ordered" because it recognizes branches in the order in which they are written from left to right. 

_**When a branch is successfully recognized, it does not continue to recognize branches to its right and reports that the branch structure has been successfully recognized.**_

_**If all branches fail to recognize, then the branch structure will also fail to recognize.**_


For example:

```cpp
psr(branch1) = "ab"_psr | "abc";
```
It shows an ordered branch structure where parser `branch1` can recognize the language `{ "ab" }`, but **cannot** recognize `"abc"`.

The reason for this is that `branch1` is an ordered branch structure. When the input is `"abc"`, it first tries to recognize the leftmost branch `"ab"_psr`, which is successfully recognized. Therefore, it does not continue to recognize the next branch `"abc"_psr`, and `branch1`'s recognition responsibility is completed. The last character `'c'` in the input is then handed over to other subsequent parsers for processing.



### Character Set

`Character set` is also a type of `branch`. A character set can recognize at most one 8-bit character, and its range of recognizable values is `/[\x00-\xff]/` or `epsilon`. Therefore, a `character set` is also a `terminal symbol`. Here, `epsilon` is `ε`, which represents an "empty character" (or "empty string") in formal language theory.


### Positive Character Set

There are several ways to create a positive character set:

1. Using the `range(...)` function:
```cpp
psr(a_to_z)  = range('a', 'z');                       // Equivalent regular expression: /[a-z]/
psr(alpha)   = range('a', 'z')('A', 'Z');             // Equivalent regular expression: /[a-zA-Z]/
psr(alnum)   = range('a', 'z')('A', 'Z')('0', '9');   // Equivalent regular expression: /[a-zA-Z0-9]/
psr(anyChar) = range('\x00', '\xff');                 // Equivalent regular expression: /[\x00-\xff]/
```

2. Using the `set(...)` function:
```cpp
psr(abc) = set("abc"); // Equivalent regular expression: /[abc]/
psr(eps) = set("");    // Recognizable language equivalent to epsilon: empty character
```

3 Using `set` and `range` together:
```cpp
psr(charset0) = set("wsx")('0', '9')('\x00', '\x0a'); // Equivalent regular expression: /[wsx0-9\x00-\x0a]/
```

### Negative Character Set

There are two ways to create a negative character set:

1. Using the `negative_range()` function:
```cpp
psr(n_a2c) = negative_range('a', 'c'); // Equivalent regular expression: /[^a-c]/
```
2. Using the `negative_set()` function:
```cpp
psr(n_abc)   = negative_set("abc"); // Equivalent regular expression: /[^abc]/
psr(anyChar) = negative_set("");    // Equivalent regular expression: /[^]/ or /[\x00-\xff]/. Note: Some regular expression engines do not support the [^] notation.
```

It is not recommended to use negative character sets together or with positive character sets because it is not intuitive. For example:

```cpp
psr(charset1) = negative_set("abcdefghijklmnopqrstuvwxyz")('0', '9')('a', 'b'); 
```

The equivalent regular expression for parser `charset1` is `/[^abcdefghijklmnopqrstuvwxyz]|[0-9a-b]/`, which is also equivalent to `/[^c-z]/`.

## Recognition Callback

This part show you how to set a recognition callback for a parser.
 
* A recognition callback is a callable object (function, C++ functor, lambda, C++ function wrapper, etc.) with the signature `bool(const ActionArgs&)` that can be set for any parser instance. 
* A parser with a recognition callback set is still a parser.

The return value of the callable object is `bool`: `true` means success and continues to execute the next recognition callback; `false` means failure and immediately stops executing subsequent recognition callbacks and returns.

Registering the recognition callback of `parser` requires the use of the operator "`<<=`".

For example,
```cpp
psr(abc0) = "abc"      <<= [](const ActionArgs&) { return true; };
decl_psr(abc1) = "abc" <<= [](const ActionArgs&) { return true; };

abc1 <<= [](const ActionArgs&) { return true; };

psr(xyz) = "xyz" 
    <<= [](const ActionArgs&) { return true; }
    <<= [](const ActionArgs&) { return true; };
```

The definition of `struct ActionArgs` is as follows:
```cpp
struct ActionArgs {
    const ActionMaterial& m_action_material;  // Data generated by the recognition node, mainly token information.
    Context&              m_contex;           // Recognition context
    std::string&          m_error_message;    // Error message passed out when the recognition callback needs to return false.
};
```

## Recursive Structure

Due to the nature of recursive structures themselves, parsers that make up recursion must be declared using the `decl_psr(...)` keyword.

For example:
```cpp
decl_psr(rec) = ("abc", rec.weak()) | "xyz";
```
In the example, parser `rec` can accept the language `{ "abcxyz", "abcabcxyz", "abcabcabcxyz", ... }`.

When writing a recursive structure, you must pay attention to the following three points:
1. Pay attention to the termination condition of recursion, otherwise it will cause an infinite loop or runtime stack overflow.
2. Recursive parsers must be declared using the `decl_psr(...)` keyword.
3. Since `lexpsr in cpp`'s `decl_psr(...)` is implemented using C++'s shared pointer (`std::shared_ptr<Parser>`), its underlying reference counting mechanism may have a risk of circular reference memory leakage caused by the "self-reference problem". Therefore, in the example, `rec`'s reference to itself must use the `.weak()` function to pass its own weak reference to ensure that it does not leak memory.
     > In formal logic systems, "self-reference" often causes some problems, such as Russell's paradox of sets, the barber paradox, Turing machine's undecidability of halting, etc. These problems are respectively given extremely profound explanations and proofs by Kurt Godel (Gödel) and Alan Turing. Generally speaking, restrictions must be imposed on this system to avoid such problems, or mechanisms outside the system must be added to patch them.

     > The `lexpsr` language implemented based on `C++` syntax mechanisms has some limitations. At this level of `C++` language, `lexpsr` has no way to elegantly solve the `self-reference problem` of `decl_psr(...)`. In order not to prohibit the expression of "recursive" logic and facilitate memory management, `.weak()` must be used to patch it to avoid memory errors. Unless the syntax of `lexpsr` is a language that is not implemented based on `C++` language mechanisms, the memory problems caused by `self-reference` in recursion can be solved during the compilation of this language. Of course, it can also not use `std::shared_ptr<Parser>`, but choose to hold a set of memory collector mechanisms to avoid this problem, unfortunately I haven't implemented it yet _:(_ .

Some tips on using `.weak()`:

After writing the grammar, if you are worried about forgetting `.weak()`, you can run the program with `valgrind` or `sannitizer`. If a memory leak is reported, add `.weak()` to the parser instance declared with the `decl_psr(...)` keyword.



### `left recursion` and `right recursion`

The recursive structures include: `left recursion` and `right recursion` (including `rightmost recursion`).

`Left recursion` and `right recursion` refer to a production in which a non-terminal symbol `A` can derive a production that starts with itself. If the second symbol of this production is one of the successor symbols of this non-terminal symbol, then this production is left recursive. If the second symbol of this production is not itself, then this production is right recursive.

For example, for the following grammar:

```
A -> Aα | β
```

If `α` starts with `A`, then this grammar is `left recursive`. If `α` does not start with `A`, then this grammar is `right recursive`.

#### Rightmost Recursion


All "rightmost recursions" can be converted into loop form:

```cpp
decl_psr(rec_psr0) = ("abc", rec_psr0.weak()) | "xyz";  // rightmost recursions
psr(loop_psr0)     = ("abc"_psr[any_cnt], "xyz");       // loop form
```

`rec_psr0` and `loop_psr0` are two equivalent parser instances. They accept the same language, which is `{ "(abc)*xyz" }`.

`*` is the [`Kleene closure`](https://en.wikipedia.org/wiki/Kleene_star) of a language. Here `(abc)*` means that `abc` is repeated 0 or more times.

> In formal language theory, the closure operator `*` is used to represent the [Kleene closure](https://en.wikipedia.org/wiki/Kleene_star) of a language. For a language `L`, its Kleene closure `L*` is defined as:
> ```
> L* = { w1 w2 ... wn | n >= 0 and wi ∈ L for all i }
> ```
>
> That is to say, `L*` contains all strings formed by concatenating strings in `L`, including empty strings. Note that when `n = 0`, the concatenated string is an empty string. In regular expressions, the closure operator `*` also has a similar meaning. It indicates that a character or character set can appear zero or more times. For example, the regular expression `a*` can match an `empty string`, `a`, `aa`, `aaa`, etc.


The pseudo-code can be more intuitive:

```
A = aA | b;  // rightmost recursions

// Equivalent (recursive descent analysis) pseudocode:
fn A = () {
   if (eat('a')) {
        return A();   // tail rec call 
   }
   else {
        return eat('b');
   }
}

// Further equivalent pseudocode:
fn A = regex(/a*b/);
```

#### Right Recursion

```cpp
decl_psr(rec_psr1) = ("a", rec_psr1.weak(), "b") | "c";
```

parser `rec_psr1` can accept the language `{ "abc", "aabbc", "aaabbbc", "aaaabbbbc", ... }`.

#### Left Recursion


The following grammar belongs to the left recursion configuration: 

```cpp
decl_psr(rec_psr2) = (rec_psr2.weak(), "abc") | "xyz"; // left recursion
```

_**Note that `left recursion` will cause an `infinite loop problem`.**_


#### Introduction To Parsing Algorithms

> "Recursive descent parsing" is a top-down parsing method implemented through recursive function calls. In recursive descent parsing, each non-terminal symbol corresponds to a function, and the main body of the function is the right side of the production of the non-terminal symbol. When the parser encounters a non-terminal symbol, it calls the corresponding function of the non-terminal symbol and then recursively calls other non-terminal symbols in the function until all non-terminal symbols are processed.

In addition to "recursive descent parsing" used by lexpsr, there are also other parsing algorithms such as "top-down predictive parsing", "shift-reduce parsing", "LR(k) parsing", and "LL(k) parsing".

> "Top-down predictive parsing" is a method that constructs a predictive parsing table based on the first symbol set of the right side of the production and then starts from the left end of the input string to perform derivation and matching operations until the entire sentence is derived or cannot be matched.

> "Shift-reduce parsing" is a bottom-up parsing method that starts from the left end of the input string and pushes input symbols into the stack through shift actions, and then continuously attempts to perform reduction operations until the entire sentence is reduced to the start symbol.

> "LR(k) parsing" is a bottom-up parsing method that uses an LR parsing table composed of states, symbols, and actions to analyze input strings and allows a maximum lookahead of k input symbols. In this method, the grammar must meet properties such as SLR and LR(1).

> "LL(k) parsing" is a top-down parsing method that uses an LL parsing table composed of states, symbols, and actions to analyze input strings and allows a maximum lookahead of k input symbols.

> , etc.

The problem of infinite loops with left recursion occurs not only in "recursive descent parsing," but also in other parsing algorithms. For example, for an LR(k) parser, if there is left recursion, the LR item set may grow infinitely, causing the algorithm to not terminate. 

Therefore, when designing grammar rules, it is necessary to avoid using left recursion as much as possible or to eliminate left recursion to avoid the problem of infinite loops.


#### Left Recursion Elimination

Left recursion will cause recursive descent analysis to enter an infinite loop, so it needs to be eliminated.

There are two types of left recursion: direct and indirect. 

* Direct left recursion occurs when a non-terminal symbol in a production rule directly references itself on the left side of the production.
* Indirect left recursion occurs when a non-terminal symbol references itself on the left side of the production through one or more intermediate non-terminal symbols. 


Direct left recursion can be eliminated by rewriting production rules so that they start with a different non-terminal symbol. 
Indirect left recursion can be eliminated by first transforming it into direct left recursion and then eliminating the direct left recursion.


1. Direct Left Recursion Elimination

  Direct left recursion can be eliminated by rewriting production rules so that they start with a different non-terminal symbol. For example, consider the following grammar with direct left recursion:

  ```
  A -> Aα | β
  ```

  _, where `A` is non-terminal symbol and `α`, `β` are terminal symbol._

  This grammar can be rewritten to eliminate direct left recursion as follows:

  ```
  A -> βA'
  A' -> αA' | ε
  ```

  In this new grammar, the production rule `A -> Aα | β` has been replaced with two new production rules: `A -> βA'` and `A' -> αA' | ε`. This eliminates the direct left recursion in the original grammar.


  That is,

  ```cpp
  decl_psr(A) = (A.weak(), "abc") | "xyz";
  ```

  After eliminating left recursion for `A`:

  ```cpp
  decl_psr(rec_aux) = ("abc", rec_aux.weak()) | epsilon;  // A'
  psr(A)            = ("xyz", rec_aux);                   // A
  ```

  It can be seen that it (`rec_aux`) has been transformed into a "rightmost recursion" configuration, which can be further equivalently transformed into a loop structure:
  ```cpp
  psr(rec_aux) = ("abc"_psr[any_cnt], epsilon);
  ```

  Eliminate `epsilon`
  ```cpp
  psr(rec_aux) = "abc"_psr[any_cnt];
  ```

  Substituting `A`, we get
  ```cpp
  psr(A) = ("xyz", "abc"_psr[any_cnt]);
  ```

2. Indirect left recursion elimination

  Suppose there is a grammar: `S -> Aa | b, A -> Sc | d`, where `S` and `A` are non-terminal symbols and `a`, `b`, and `c` are terminal symbols. This grammar has indirect left recursion because `S` can derive a production that starts with `A` `Aac`, while `A` can derive a production that starts with `S` `Sca`.

  To eliminate indirect left recursion, we can first transform all indirect left recursion in the grammar into direct left recursion, that is, substitute `A` into `S`, rewrite it as `S -> Sca | da | b`. Then eliminate direct left recursion to obtain the following grammar: `S -> daS' | bS', S' = caS' | ε`.

  That is,

  ```cpp
  decl_psr(A);
  decl_psr(S) = (A.weak(), "a") | "b";   // S
  A           = (S.weak(), "c") | "d";   // A
  ```

  After eliminating left recursion for `A` and `S`:

  ```cpp
  decl_psr(aux) = ("c"_psr, "a", aux.weak()) | epsilon;   // S'     
  psr(S)        = ("d"_psr, "a", aux) | ("b", aux);       // S
  ```

  Observing that `aux` is a rightmost recursion, it can be transformed into a loop form:
  ```cpp
  psr(aux) = (("c"_psr, "a")[any_cnt], epsilon);
  ```

  Eliminate `epsilon`
  ```cpp
  psr(aux) = ("c"_psr, "a")[any_cnt]; // or "ca"_psr[any_cnt]
  ```

  Substituting into `S`, we get:
  ```cpp
  psr(S) = ("d"_psr, "a", "ca"_psr[any_cnt]) | ("b", "ca"_psr[any_cnt]);  // S
  ```

#### Summary of Knowledge on Rightmost Recursion and Left Recursion

Rightmost recursion and left recursion have a symmetrical relationship, which can be formally expressed as follows：

> In formal language theory, the closure operator `*` is used to represent the [Kleene closure](https://en.wikipedia.org/wiki/Kleene_star) of a language.

1. The symmetry between "direct rightmost recursion" and "direct left recursion":

```
A -> aA | b;   <=>   A -> (a*)b; // Direct rightmost recursion, 
                                 // which is the theoretical basis for optimizing
                                 // "tail recursive functions" into "loop iterations"
A -> Aa | b;   <=>   A -> b(a)*; // Direct left recursion
```

2. The symmetry between "indirect rightmost recursion" and "indirect left recursion" (taking A -> B, B -> A as an example):
```
       A -> aB | b; B -> cA | d;  // Indirect rightmost recursion
  <=>  A -> (ac)*(ad | b);        //   Its equivalent loop form

       A -> Ba | b; B -> Ac | d;  // Indirect left recursion
  <=>  A -> (ad | b)(ac)*;        //   Its equivalent loop form
```

The derivation is as follows:

* Indirect rightmost recursion:

```
A -> aB | b;
B -> cA | d;
```

Substituting B into A:

```
A -> acA | ad | b;
```

Obtaining the direct rightmost recursion of A, further, according to the conversion equation of direct rightmost recursion `A -> aA | b; <=> A -> (a*)b;`, it is equivalent to:

```
A -> (ac)*(ad | b);
```

* Indirect left recursion:

```
A -> Ba | b;
B -> Ac | d;
```

Substituting `B` into `A`, we get:

```
A -> (Ac | d)a | b -> Aca | da | b;
```

Obtaining a direct left recursion about `A`, further, according to the conversion equation of direct left recursion `A -> Aa | b; <=> A -> b(a)*;`, it is equivalent to:

```
A -> da(ca)* | b(ca)* -> (ad | b)(ac)*;
```


If you are interested, you can derive the equivalent loop form of indirect (left/rightmost) recursion in the form of `A -> B, B -> C, C -> A` or more general forms on your own.


## Fatal Condition Parser

The `fatal_if(cond_parser, fatal_message)` function can be used to construct a "fatal condition" `parser` instance.

```cpp
psr(p) = ("abc", fatal_if("xyz", "fatal message ....."));
```

In the recognition process of `parser p`, after "abc" is successfully recognized, followed by "xyz", it will report the fatal error message `"fatal message ....."` and stop parsing.

**Note: `fatal_if(cond_parser, "fatal_message")` does not consume characters, regardless of whether `cond_parser` is successfully recognized or not.**

Unconditional fatal errors can be expressed using: `fatal_if(epsilon, "msg")`, for example:

```cpp
psr(hex) = ("0x", range('0', '9')('a', 'f')('A', 'F')[{2, 2}]) |  fatal_if(epsilon, "Illegal hexadecimal numbers");
```

This ensures at the grammar level that the leading word "`0x`" must be immediately followed by `/[0-9a-fA-F]{2}/`, otherwise a fatal error will be reported.

_If the `cond` in `fatal_if(...)` is in a `fatal` state, then the `fatal_if(...)` function is also in a `fatal` state._


### Logical Negation

The `next_not(parser)` function is the negation of the `parser` parameter, that is, when the `parser` parameter is successfully recognized, `next_not(parser)` will fail to match; when the `parser` parameter fails to match, `next_not(parser)` will be recognized successfully; when the `parser` parameter encounters a fatal error during recognition, `next_not(parser)` will also be a fatal error. That is, it satisfies the following [`Three-valued Boolean`](https://en.wikipedia.org/wiki/Three-valued_logic) logical relationship:

```
not True = False;
not False = True;
not Fatal = Fatal;
```

For example

```cpp
psr(a) = ("abc", next_not("xyz"));
```

Indicates that "xyz" cannot be after "abc", otherwise it will fail to match.

The `next_not()` function does not consume any characters.



### Custom Parser Function

For example:

```cpp
psr(eat_space) = $([](const ScanArgs& args) -> ScanState {
   if (args.m_offset < args.m_length && (std::isspace((uint8_t)args.m_script[args.m_offset]))) {
       ++args.m_offset;
       return ScanState::OK;
   }
   return ScanState::Dismatch;
});
```

`struct ScanArgs` is defined as follows:

```cpp
struct ScanArgs {
    const char*  m_script = nullptr;   // Input language
    std::size_t  m_length = 0;         // Valid length of m_script
    std::size_t& m_offset;             // Current recognized position
    Context&     m_contex;             // Recognition context
    std::string& m_error_message;      // Error message to be passed out when recognition fails
};
```

`enum ScanState is defined as follows:`

```cpp
enum class ScanState { 
     OK = 0,   // Recognition successful
     Dismatch, // Mismatch
     Fatal     // Fatal error
}; 
```

You can implement any "custom parser example" function using `C++`. This interface is similar to punching a hole in `lexpsr`, allowing you to do recognition in a `C++` way.

_**Do not abuse the "`custom parser function`", it is recommended to use it only in performance-sensitive places**_. Because its level of abstraction is relatively low, large-scale use of it may bring various potential risks.


### Lambda Functions

`lexpsr` is a language that supports [`lambda calculus`](https://en.wikipedia.org/wiki/Lambda_calculus).

#### Function Declaration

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

`parser` instances `l0`, `l1`, `l2`, and `l3` are all function-type `parsers`.

`$curry()` is a higher-order function that can accept functions (or lambdas) with any number of arguments. In the example, the function (or lambda) accepts 0 arguments, 1 argument, 2 arguments, and 3 arguments respectively. In order to follow the principle of `everything is parser`, the argument type and return type of the function must be `Parser` or `const Parser&`.

#### Function Application

There are two evaluation strategies for function application: "immediate evaluation" and "delayed evaluation". The appropriate method can be used depending on the scenario.

##### Immediate Evaluation: `parser.apply(...)` Function

```cpp
psr(f1) = $curry([](const Parser& arg){
    return "abc" | arg;
});
psr(f1_apply) = f1.apply("xyz");

psr(abc_or_xyz) = "abc"_psr | "xyz";
```

In the example, `parser f1_apply` is equivalent to `parser abc_or_xyz`, both of which can accept the language: `{ "xzy", "abc" }`.

##### Delayed Evaluation: `parser.with_args(...)` Function

```cpp
psr(f1) = $curry([](const Parser& arg){
    return "abc" | arg;
});
psr(f1_with_arg) = f1.with_args("xyz");
```

In the example, `parser f1_with_arg` does not immediately apply the argument "xyz". It only holds onto the argument "xyz" and waits until `parser.ScanScript(...)` is executed before executing `.apply("xyz")`.

**_Generally when writing grammar, `.with_args(...)` is used more often and only in very rare cases will you need to manually call `.apply(...)`._**


#### Currying

> In lambda calculus, currying is a technique that transforms a multi-argument function into a series of single-argument functions, where each single-argument function takes one argument and returns a result. This transformation makes the use of functions more flexible and makes it easier to combine functions.

> In lambda calculus, currying can be achieved by using a currying function. A currying function is a function that takes a function as an argument and returns a new function. This new function can transform the multiple arguments of the original function into a series of single-argument functions. For example, for a function `f(x,y)` that takes two arguments, we can use the currying function `curry(f)` to obtain a new function `g`. `g` takes one argument `x` and returns a new function `h`. `h` takes one argument `y` and returns the result of `f(x,y)`. In this way, we can achieve the effect of calling `f(x,y)` by calling `g(x)(y)`.

> Currying is widely used in functional programming. It makes it easier to combine functions and makes it easier to reuse functions.

The process of building functions in `lexpsr` is curried.

For the following grammar:

```cpp
psr(f1) = $curry([](const Parser& arg0, const Parser& arg1, const Parser& arg2) {
    return arg0 | (arg1, arg2[{2, 4}]);
});

psr(a) = "a";
psr(b) = "b";
psr(c) = "c";
```

1. `parser.apply(...)` function

   ```cpp
   psr(f1_apply0) = f1.apply(a).apply(b).apply(c);
   psr(f1_apply1) = f1.apply(a, b).apply(c);
   psr(f1_apply2) = f1.apply(a, b, c);

   psr(f1_apply_x) = f1.apply(a, b);
   psr(f1_apply_y) = f1_apply_x.apply(c);
   ```
   In the example, `f1_apply0`, `f1_apply1`, `f1_apply2`, and `f1_apply_y` are equivalent parsers.

2. `parser.with_args(...)` function

   ```cpp
   psr(f1_with_arg0) = f1.with_args(a).with_args(b).with_args(c);
   psr(f1_with_arg1) = f1.with_args(a, b).with_args(c);
   psr(f1_with_arg2) = f1.with_args(a, b, c);

   psr(f1_with_arg_x) = f1.with_args(a, b);
   psr(f1_with_arg_y) = f1_with_arg_x.with_args(c);
   ```
   In the example, `f1_with_arg0`, `f1_with_arg1`, `f1_with_arg2`, and `f1_with_arg_y` are equivalent parsers.
   
   
### Recursive Function

A "recursive function" is a combination of a "recursive structure" and a "lambda function". Sometimes we want to use a recursive structure and at the same time take advantage of the concept of function stack variables to complete a language recognition task, so we must use a "recursive function".

1. First demonstrate the "recursive function" without stack variables involved
   ```cpp
   decl_psr(rec_fn0) = $curry([rec_fn0 = rec_fn0.weak()]() {
        return ("abc", rec_fn0) | "xyz"; 
   });
 
   decl_psr(rec_fn1) = $curry([&rec_fn1]() {  // Be careful when using this type of capture, unless you can ensure that the rec_fn1 object's stack variable is still valid during function call
        return ("abc", rec_fn1) | "xyz"; 
   });
   ```

   Here `rec_fn0` and `rec_fn1` have the same ability to recognize languages because when interpreting themselves in recursive functions, as long as they do not form a circular reference, the capture is either `[rec_fn0 = rec_fn0.weak()]` or `[&rec_fn1]` are the same (avoid self-reference count increment by 1).

   However, **the `[rec_fn0 = rec_fn0.weak()]` writing method is the safest**, because during the execution of the function, the `decl_psr(rec_fn1)` writing method, `[&rec_fn1]` may capture a "dangling reference", which depends on your usage. It is subject to the limitations of the underlying C++ language - there is no concept of "ownership" and "lifetime" at the C++ language level.


2. Then demonstrate the "recursive function" that needs to use the characteristics of stack variables

   The so-called `stack variable` characteristic means that this variable will become invalid as the function stack pops out. The next time you enter this function, the stack variable will not be polluted by the previous time; or in a recursive structure, each time The top-level function will reapply for stack variables without polluting the variables below the function stack. The most typical example is comparing `node_name` in `XML`'s `node`. A simplified version of XML structure is as follows:

   ```cpp
       psr(_) = wss; // white character
       psr(ident) = range('0', '9')('a', 'z')('A', 'Z')('_', '_')[at_least_1];
       psr(leaf) = ident;

       decl_psr(node) = $curry([_, leaf, node = node.weak()](const Parser& ident) {
    
           decl_psr(node_name);   // Stack variable
           psr(head) = ("<", _, ident.slice_as_str_psr(node_name), _, ">");

           psr(tail) = ("<", _, "/", _,
               (node_name | fatal_if(nop, "The start and end of an xml node do not match.")),
               _, ">");

           psr(values) = (leaf | node.with_args(ident))[at_least_1];
           return (_, head, _, values,  _, tail, _);
       });

       psr(root) = (ignore_utf8bom, node.with_args(ident));
   ```

   * `nop` is equivalent to `epsilon`;
   * `ignore_utf8bom` ignores UFT8's `BOM` header, see its implementation;
   * `parser1.slice_as_str_psr(parser2)` slices the `token` eaten by `parser1` when it is successfully recognized as a `string parser` for `parser2`.
   * It is not necessary to declare stack variables with the keyword `decl_psr`, depending on the actual application scenario. Here it just happens to meet the situation where `node_name` is bound by `head`, but it has not completed binding itself (until after `head` is successfully recognized). So here you must use `decl_psr`.
   

   `parser root` can accept language samples like this:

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

   If the language is replaced with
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
   The following error will be reported:
   ```
   The start and end of an xml node do not match.
    10 |              </!cxxx>
       |                ^
   ```

   There is also another implementation, which is also given here. Its error prompt is more friendly and rigorous:
   ```cpp
       psr(_) = wss; // white spaces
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

   * The meaning of the `parser1.with_slice_callback(cb)` function is that after `parser1` is successfully recognized, the `cb` callback function will be called.
   

### String Variables and Integer Variables

String variables and integer variables are commonly used in functions.

1. String variable parser

   You have already glimpsed the usage of string variables in the "Recursive Functions" chapter when parsing XML language. Here we will further introduce the details of `parser1.slice_as_int_psr(parser2, transducer)`:

   `.slice_as_int_psr(parser2, transducer)` can also accept a second parameter `transducer`, whose default value is to do nothing and pass the `token` slice recognized by `parser1` directly to `parser2`. You can also customize the behavior of `transducer`, such as completing tasks like `base64` decoding before passing it to `parser2`. As long as the implementation of `transducer` meets the following constraints:

   _The parameter type is `core::StrRef` or `const core::StrRef&`, and the return type is `core::StrRef` or `const core::StrRef&` or `std::string`._

2. Integer Variable Parser

   For example, the following pseudocode:
   ```cpp
   fn loop = (cnt) -> {
        if (cnt > 0) {
            do_something(); // eat_one_byte();
            loop(cnt - 1);
        }
   }
   ```
   Expressed in `lexpsr`:

   ```cpp
   decl_psr(loop) = $curry([loop = loop.weak()](const Parser& cnt) { // or `[&loop]
       psr(a) = any_char;
       auto minus = [](auto v1, auto v2) { 
           return v1 - v2; 
       };
       return le(cnt, 0) | (a, loop.with_args(int_op(minus, cnt, 1)));
   });
   ```

   Another example:

   ```cpp
   decl_psr(loop) = $curry([loop = loop.weak()]() { // `loop = loop.weak()` or `&loop` 
		psr(a) = any_char;
		psr(b) = any_char;

		decl_psr(int_a);
		psr(c) = (a.slice_as_int_psr<int>(int_a), b);  // c is a sequence composed of (a, b)
		return (c, eq(int_a, 0) | loop.with_args());
	});
   ```

   `c` is a sequence composed of `a` and `b`, and `loop` loops `c` until the integer value corresponding to `a` is equal to `0`.
   

Several important functions (APIs):
   * 6 relational comparison functions: `eq(a, b)`, `ne(a, b)`, `gt(a, b)`, `ge(a, b)`, `lt(a, b)`, `le(a, b)`
      They represent "equal to `eq`", "not equal to `ne`", "greater than `gt`", "greater than or equal to `ge`", "less than `lt`", and "less than or equal to `lt`" respectively. The types of parameters a and b can be C++ integer data or Parser. These comparison functions are all "lazily computed" and do not immediately return "success (`true`)" or "mismatch (`false`)".
   * `int_op(op, a, b)` function accepts three parameters:
      * The first `op` is a function callable that must accept two C++ integer parameters and return a C++ integer parameter.
      * The second and third parameters `a` and `b` can be C++ integer data or Parser.
   * `parser1.slice_as_int_psr<IntType>(Parser& out, _Trans&& transducer)` function, with different bit widths and transducers
      * This function is similar to `slice_as_int_psr`. It assigns the `token` slice of `parser1` as an `IntPsr` to the parameter `out` when it is successfully recognized.
      * The template parameter `IntType` is a C++ integer type.
      * The second parameter of the function, `transducer`, has a default value. The default value is `tools::ToInt<IntType>()`.
         * The template `tools::ToInt` accepts two template parameters. The first is `IntType`, which must be a C++ integer type. The second parameter is optional and defaults to not converting the byte order (host byte order). If you need to convert the order, you must pass in `tools::_Net2HostOrder` to the second template parameter of `tools::ToInt`.
         * You can also directly pass host byte order functions: `tools::ToU64()` / `tools::ToU32()` / `tools::ToU16()` / `tools::ToU8()` / `tools::ToI64()` / `tools::ToI32()` / `tools::ToI16()` / `tools::ToI8()` and network-to-host byte order functions:  `tools::N2HU64()` / `tools::N2HU32()` / `tools::N2HU16()` / `tools::N2HU8()` / `tools::N2HI64()` / `tools::N2HI32()` / `tools::N2HI16()` / `tools::N2HI8()` to transducer.


### Regular Expressions

_Regular expression functionality is not yet complete_

## EXTRA

_To be supplemented_

### Limitations of `lexpsr` Automata

```cpp
psr(x) = ("a"_psr[at_most_1], "a", "b");        // Pseudo-code: psr x = a? a b;
psr(y) = ("a" | epsilon, "a", "b");             // Pseudo-code: psr y = (a | '') a b; 
psr(z) = ("a"_psr, "a", "b") | ("a"_psr, "b");  // Pseudo-code: psr z = (a a b) | (a b);
```

What is the relationship between parser `x`, `y` and `z`?

1. `x` is equivalent to `y`
2. `x` and `y` are not equivalent to `z`; _This is due to the way the automaton is constructed._

Due to the defects in the construction of the `lexpsr` automaton, `x`, `y` cannot recognize languages such as `"ab"`, while `z` can correctly recognize the language `"ab"`.

This is because in `x` or `y`, `a?` or `(a | '')` has some form of common prefix `a` with its successor `parser` `ab`. When the input language is `"ab"`, its first character `'a'` is successfully consumed by `a?` or `(a | '')`, and the `parser` `ab` in `x` or `y` expects the next character to be `'a'`, but instead inputs `'b'`, causing `x` or `y` to mismatch. However, there is no such problem with `z`. After the first branch fails to match, it can try to match the second branch `ab`, which can successfully recognize the language `"ab"`.


### Newcomer Examples


_To be supplemented_

### Frequently Asked Questions

_To be supplemented_
