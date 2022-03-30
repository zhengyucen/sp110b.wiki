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

### msys2安裝sqlite
```{r}
pacman -S mingw-w64-x86_64-sqlite3
pkg-config --cflags sqlite3
pkg-config --libs sqlite3
```
### 執行
```{r}
./sqlite_write
```
```{r}
./sqlite_read
```
### 執行
```{r}
./build.sh curl1
```
```{r}
./sqlite_read
```
### make在msys2
### make安裝
```{r}
pacman -S make
```
### 執行(先ls到資料夾後make)
### 結果
```{r}
gcc -std=c99 -O0 sum.c main.c -o run
```
```{r}
gcc -std=c99 -O0 -c sum.c -o sum.o
ar -r libstat.a sum.o
ar: creating libstat.a
gcc -std=c99 -O0 -c main.c -o main.o
gcc -std=c99 -O0 libstat.a main.o -L ./ -lstat -o run
```