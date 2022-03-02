# 第三周筆記

## [genEnglish.c](https://github.com/zhengyucen/sp110b/blob/master/genEnglish.md)
### 由以下單字組成
```{r}
char* n[] = {"dog", "cat"};
char* v[] = {"chase", "eat"};
char* det[] = {"a", "the"};
```
### 結果
```{r}
the cat chase a cat
the dog chase the cat
the cat eat a cat
```
## genExp.c
### 運算式產生
### 結果
```{r}
7-9/(2*(1*9-(7*4)/((5/1+2)/8))-(7/4)/(((3/(7/5))*0)*9+8*1))
6*1
4+(5*6)/2-0-4*9
4/(8/6)
2-9/9
9*8
4/0
7+3
(5/8)*3
7*4
```
## exp0.c
### 執行
```{r}
gcc exp0.c -o exp0 產生執行檔
./exp0 '3+8+9'
```
### 結果
```{r}
t0=3
t1=8
t2=t0+t1
t3=9
t4=t2+t3
```