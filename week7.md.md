# 第七周筆記

## 組合語言

### 執行
```{r}
gcc svd1.c -o svd1
```
### 結果
```{r}
svd1.c:6:10: fatal error: gsl/gsl_math.h: No such file or directory
 #include <gsl/gsl_math.h>
          ^~~~~~~~~~~~~~~~
compilation terminated.
```
### 需要wsl
```{r}
wsl> sudo apt install libgsl-dev

wsl> gcc svd1.c -o svd1 -lgsl

wsl> ./svd1
```

### 產生.s檔更詳細的列出
```{r}
gcc -S --verbose-asm foobar.c -o foobar_mac.s
```
### 05-asm/02-gnu內的.s檔看組合語言語法


## 目的檔 (objdump)

### 只編譯不連結
```{r}
gcc -c add.c -o add.o
```
#### objdump 是在類 Unix 作業系統上顯示關於目的檔的各種資訊的命令行程式
### 反組譯目的檔

```{r}
objdump -d add.o
```