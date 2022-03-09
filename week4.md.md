# 第四周筆記

## [exp0var.c](https://github.com/zhengyucen/sp110b/blob/master/exp0var.md)
### 執行
```{r}
gcc exp0var.c -o exp0var  產生執行檔
./exp0var 'x+5-y'
```
### 結果
```{r}
=== EBNF Grammar =====
E=F ([+-] F)*
F=Number | '(' E ')'
==== parse:x+5-y ========
# t0=x
@x
D=M
@t0
M=D
# t1=5
@5
D=A
@t1
M=D
# t2=t0+t1
@t0
D=M
@t1
D=D+M
@t2
M=D
# t3=y
@y
D=M
@t3
M=D
# t4=t2-t3
@t2
D=M
@t3
D=D-M
@t4
M=D
```
## [lexer.c](https://github.com/zhengyucen/sp110b/blob/master/lexer.md)

### 將程式拆成一個一個token
### 執行
```{r}
gcc lexer.c -o lexer 
./lexer sum.c 
```
### 結果
```{r}
0:#
1:include
2:"sum.h"
3:int
4:main
5:(
6:)
7:{
8:int
9:t
10:=
11:sum
12:(
13:10
14:)
15:;
16:printf
17:(
18:"sum(10)=%d\n"
19:,
20:t
21:)
22:;
23:}
```

## compiler
### 因為make不能用所以直接打指令
```{r}
gcc -std=c99 -O0 lexer.c compiler.c main.c -o compiler
./compiler test/while.c
```
### 結果
```{r}
========== lex ==============
token=i
token==
token=1
token=;
token=while
token=(
token=i
token=<
token=10
token=)
token=i
token==
token=i
token=+
token=1
token=;
========== dump ==============
0:i
1:=
2:1
3:;
4:while
5:(
6:i
7:<
8:10
9:)
10:i
11:=
12:i
13:+
14:1
15:;
============ parse =============
t0 = 1
i = t0
(L0)
t1 = i
t2 = 10
t3 = t1 < t2
if not T3 goto L1
t4 = i
t5 = 1
t6 = t4 + t5
i = t6
goto L0
(L1)
```
