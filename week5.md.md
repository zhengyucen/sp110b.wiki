# 第五周筆記

## c6 網址:(https://github.com/ccc-c/c6)

### 編譯成執行檔
```{r}
gcc -w c6.c -o c6
```
### 使用方法
```{r}
./c6 test/fib.c  
```
### 結果
```{r}
f(7)=13
exit(8) cycle = 920
```
### 印出執行過程
```{r}
./c6 -s test/hello.c
```
### 結果
```{r}
1: #include <stdio.h>
2: 
3: int main()
4: {
5:   printf("hello, world\n");
    1:930098     ENT  0
    3:9300A8     ADDR 0:9700A0
    5:9300B8     PSH #堆疊
    6:9300C0     PRTF #printf
    7:9300C8     ADJ  1
6:   return 0;
    9:9300D8     IMM  0
    B:9300E8     LEV
7: }
    C:9300F0     LEV #離開
```
#### [更多高階指令介紹](https://github.com/ccc-c/c6/wiki/vm)

## 列印目的檔 
### 產生目的檔
```{r}
./c6 test/sum.c -o test/sum.o
```
### 可以直接執行
```{r}
./c6 -r test/sum.o
```
### 執行+執行過程(結果與上方相同)
```{r}
./c6 -d -r test/sum.o
```
#### [老師的目的檔詳細介紹](https://github.com/ccc-c/c6/wiki/obj)

#### 程式來源:

#### [c6](https://github.com/ccc-c/c6)

#### [陳鍾誠老師的]()