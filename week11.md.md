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
### 01-basic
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
### 02-child
#### fork2.c(要在msys2上跑)
```{r}
gcc fork2.c
./a
 
1953 : I am parent!
1956 : I am child!
1954 : I am parent!
1955 : I am child!
```
### 03-exec
#### execvp1.c(要在msys2上跑)
```{r}
gcc execvp1.c
./a
 
execvp():before
total 65
-rwxr-xr-x 1 user user 62735 Apr 27 15:41 a.exe
drwxr-xr-x 1 user user     0 Mar 23 14:35 backup
-rw-r--r-- 1 user user   185 Mar 23 14:35 execvp1.c
```
### 04-system
#### system1.c(要在msys2上跑)
```{r}
gcc system1.c
./a
 
total 67
-rwxr-xr-x 1 user user 62223 Apr 27 15:45 a.exe
-rw-r--r-- 1 user user   274 Mar 23 14:35 mysystem0.c
-rw-r--r-- 1 user user   351 Mar 23 14:35 mysystem1.c
-rw-r--r-- 1 user user   106 Mar 23 14:35 system1.c
main end!
```
#### mysystem0.c(要在msys2上跑)
```{r}
gcc system0.c
./a
 
total 67
-rwxr-xr-x 1 user user 62241 Apr 27 15:46 a.exe
-rw-r--r-- 1 user user   274 Mar 23 14:35 mysystem0.c
-rw-r--r-- 1 user user   351 Mar 23 14:35 mysystem1.c
-rw-r--r-- 1 user user   106 Mar 23 14:35 system1.c
```
#### mysystem1.c(要在msys2上跑)
```{r}
gcc system1.c
./a
 
total 67
-rwxr-xr-x 1 user user 62623 Apr 27 15:47 a.exe
-rw-r--r-- 1 user user   274 Mar 23 14:35 mysystem0.c
-rw-r--r-- 1 user user   351 Mar 23 14:35 mysystem1.c
-rw-r--r-- 1 user user   106 Mar 23 14:35 system1.c
main end!
```
