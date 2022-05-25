# 第十五周筆記
## 下載 [sifive](https://www.sifive.com/software)
### 08-ipcchat fifo(msys2)
```{r}
gcc chat.c -o chat
//機器1
./chat 1
hi

receive: hi2

//機器2
./chat 0
hi2

receive: hi
```