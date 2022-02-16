# 第一周筆記

## 安裝軟體

1.CodeBlock 

2.msys2 

3.WSL

## 使用方法(msys2)

### 安裝gcc

pacman -S gcc

### 執行

cd到資料夾後 gcc sum.c -o sum

./sum

### gdb
gdb fact.o

gdb 指令

```
r: run
n: next  (空白也行)
p: print (p x=1 會把 x 設成 1 後再印出)
c:continue
p:print
s:step
q:quit
```

### objdump -d sum.o