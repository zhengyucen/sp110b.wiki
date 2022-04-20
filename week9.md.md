# 第九周筆記

# 作業系統

### 執行
```{r}
 gcc forever.c -o forever
./forever
```
### 結果
無窮迴圈(ctrl+c跳出)
## 行程
### 查看行程
```{r}
ps
```

### 終止行程
```{r}
kill + 行程代碼
```
## thread
### thread(兩個執行緒)
```{r}
gcc georgeMary.c -o georgeMary 
./georgeMary
```
### 結果
george一秒一次
mary 2秒一次
```{r}
George
----------------
Mary
George
----------------
George
----------------
Mary
George
```
### 行程代碼(linux)
```{r}
./georgeMary &
```

### 行程代碼
```{r}
gcc race.c -o race
./race
```
### 結果(非0代表有競爭情況)
```{r}
counter=4570963
```
```{r}
counter=4254466
```
```{r}
counter=-3411833
```
### 行程代碼(加了互斥鎖鎖定)
```{r}
gcc norace.c -o norace
./norace
```
### 結果
```{r}
counter=0
```
### 死結(deadlock)
```{r}
gcc deadlock.c -o deadlock
./deadlock
```
### 結果(中間進入死結無法完整輸出訊息)
```{r}
A lock x
B lock y
```
![image](https://user-images.githubusercontent.com/71420164/163119321-469c502b-642e-4d3e-83bf-5e805d6fb58e.png)

[圖片來源](https://medium.com/%E7%A8%8B%E5%BC%8F%E4%BA%BA%E6%9C%88%E5%88%8A/%E6%AD%BB%E7%B5%90%E7%9A%84c%E8%AA%9E%E8%A8%80%E7%AF%84%E4%BE%8B-95041600e2ad)

## 生產者消費者
```{r}
gcc -w producerConsumer.c -o producerConsumer 
./producerConsumer
```
### 結果
```{r}
Consumer 1 Just consumed item 1174 from slot 2
Producer 2. Put 1181 in slot 9
incremented in!
Consumer 3 Just consumed item 1175 from slot 3
Producer 0. Put 1182 in slot 0
incremented in!
.
.
```
## 哲學家進餐問題
![image](https://user-images.githubusercontent.com/71420164/163120913-d13e3a7c-ee60-450f-b1c0-00bbcf3c31b6.png)

[圖片來源](https://kknews.cc/tech/jkylnzp.html)
