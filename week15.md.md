# 第十五周筆記
## 下載 [sifive](https://www.sifive.com/software)
### 從頭讀[書](https://github.com/riscv2os/riscv2os/wiki)
### 01-HelloOs/os.c
```{r}
make qemu

Press Ctrl-A and then X to exit QEMU
qemu-system-riscv32 -nographic -smp 4 -machine virt -bios none -kernel os.elf      
Hello OS!
```

