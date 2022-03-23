# 第六周筆記

## 組合語言

### 編譯成執行檔
```{r}
gcc foobar.c -o foobar
```
### 使用方法
```{r}
./foobar
```
### 結果
```{r}
r=740740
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
### 可以直接執行
```{r}
./c6 -r test/sum.o
```
### 執行+執行過程(結果與上方相同)
```{r}
./c6 -d -r test/sum.o
```
#### [老師的目的檔詳細介紹](https://github.com/ccc-c/c6/wiki/obj)