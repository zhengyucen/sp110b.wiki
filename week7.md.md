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
```
### 執行
```{r}
pkg-config --cflags sqlite3 -I/mingw64/include
```
```{r}
pkg-config --libs sqlite3 -L/mingw64/lib -lsqlite3 -lz
```