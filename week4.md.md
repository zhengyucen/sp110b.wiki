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