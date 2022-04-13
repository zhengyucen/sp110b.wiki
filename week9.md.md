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
