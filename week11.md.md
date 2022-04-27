# 第十一周筆記

### 只有使用遞迴來進行運算(沒用迴圈)

### 要在msys2中執行
```{r}
gcc georgeMary.c -lpthread
./a.exe
```
### 加上&能丟到背景執行
```{r}
./a.exe&
```
### 加上&能丟到背景執行
```{r}
./a.exe&
```
### thread競爭
```{r}
gcc race.c -lpthread
./a.exe

counter=-6881137
```
#### 解釋
```{r}
c=c+1>R1=C
     >R1=R1+1
     >C=R1
c=c-1>R1=C
     >R1=R1-1
     >C=R1

共用變數交錯執行就會導致不等於0
```