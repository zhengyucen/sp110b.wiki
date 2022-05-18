# 第十三周筆記

### 05-http hello(msys2)
```{r}
make
./helloWebServer

Server started at port: 8080
0:got connection, client_fd=4
1:got connection, client_fd=4
2:got connection, client_fd=4
(去網址http://localhost:8080/ 可以看到helloworld)
```
### 05-http head(msys2)
```{r}
./headWebServer
(頁面和hello相同,但在server能看到header)
```
![image](https://user-images.githubusercontent.com/71420164/167779799-3512ed15-bd66-4dbc-bacc-cff4d14209bc.png)

### 05-http html(msys2)
```{r}
./htmlServer
(不能在根目錄了 網址http://localhost:8080/hello.html)
```
### 05-http html(msys2)
```{r}
./htmlThreadServer

server端回應多了
path=/hello.html
path contain .htm
responseFile:fpath=./web/hello.html
```
### 06-crawler download(msys2)
```{r}
make
./download

抓取網頁放到page內(msys2上失敗會卡住)
```
### 06-crawler crawSeq(msys2)
```{r}
make
./crawSeq

抓取多個網頁放到page內(msys2上失敗會卡住)
```