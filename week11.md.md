# 第十一周筆記

### 只有使用遞迴來進行運算(沒用迴圈)

### 要在msys2中執行
```{r}
gcc georgeMary.c -lpthread
./a.exe
```
### 加上&能丟到背景執行
```{r}
./a.exe &
```
### 刪除
```{r}
ps找到行程後
kill掉
```
### thread競爭
```{r}
gcc race.c -lpthread
./a.exe

counter=-6881137
```
### 解釋
```{r}
c=c+1>R1=C
     >R1=R1+1
     >C=R1
c=c-1>R1=C
     >R1=R1-1
     >C=R1

共用變數交錯執行就會導致不等於0
```
### 防止競爭(norace.c)
```{r}
pthread_mutex_t mutex1 = PTHREAD_MUTEX_INITIALIZER;

#互斥鎖
# 先鎖定再解鎖,可以確保不被同時加減

pthread_mutex_lock( &mutex1 );
counter = counter + 1;
pthread_mutex_unlock( &mutex1 );
```
### 防止競爭實作(norace.c)
```{r}
gcc norace.c -lpthread
./a.exe

counter=0
```
### 死結
```{r}
gcc deadlock.c -lpthread
./a.exe

A lock x
B lock y
```
### 詳情請看[week9](https://github.com/zhengyucen/sp110b/wiki/week9.md)

### forever.c(一直跑,每執行一次多一個行程)
```{r}
gcc forever.c -o forever
./forever
```

#### fork1.c(要在msys2上跑)
```{r}
gcc fork1.c
./a
 
1918  : Hello world!
1920  : Hello world!
1919  : Hello world!
1921  : Hello world!
```
#### fork2.c(要在msys2上跑)
```{r}
gcc fork2.c
./a
 
1934  : enter
1934  : after 1st fork
1935  : after 1st fork
1934  : Hello world!
1937  : Hello world!
1935  : Hello world!
1936  : Hello world!
```

#### fork3.c(要在msys2上跑)
```{r}
gcc fork3.c
./a
 
1943  : enter
1943  : after 1st fork
1944  : after 1st fork
1944  : Hello world!
1943  : Hello world!
1946  : Hello world!
1945  : Hello world!
```