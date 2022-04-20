# 第十周筆記

## js [sicpjs](https://github.com/cccbook/sicpjs/tree/master/ch01)

### 只有使用遞迴來進行運算(沒用迴圈)

### [平方根](https://github.com/cccbook/sicpjs/blob/master/ch01/02_sqrt.js)
```{r}
deno run 02_sqrt.js
```
### 結果
```{r}
sqrt(9)= 3.00009155413138
sqrt(100 + 37)= 11.704699917758145
sqrt(sqrt(2) + sqrt(3))= 1.7739279023207892
square(sqrt(1000))= 1000.000369924366
```
### 函數寫在函數內就只有該函數能用
```{r}
function sqrt(x) {
    function is_good_enough(guess) {
    return abs(square(guess) - x) < 0.001;
    }
    function improve(guess) {
    return average(guess, x / guess);
    }
    function sqrt_iter(guess) {
    return is_good_enough(guess)
    ? guess
    : sqrt_iter(improve(guess));
    }
    return sqrt_iter(1);
}
```
### 遞迴式迴圈  
```{r}
deno run 03_factorial.js

factorial(6)= 720
```
### 程式
```{r}
function factorial(n) {
    return n === 1
    ? 1
    : n * factorial(n - 1);
}
```
### 將所有東西定義為函數(+1-1)
```{r}
function inc(n) { return n+1 }
function dec(n) { return n-1 }
```
### a+b=a-1+b+1
```{r}
function plus(a, b) {
    return a === 0 ? b : plus(dec(a), inc(b));
}
```
### 執行and成果
```{r}
deno run 04_plus.js

plus(3,2)= 5
```
### 湊成100元的零錢(06_change.js)
```{r}
deno run 06_change.js

count_change(100)= 292
```
#### 07_expt 3種寫n次方程式
#### 08_prime 找質數
#### 10_serch 二分搜尋法
### 不動點定理
#### 至少有一個點讓 F(X)=X
```{r}
deno run 11_fixpoint.js

fixed_point(math_cos, 1)= 0.7390822985224023
fixed_point(y => math_sin(y) + math_cos(y), 1)= 1.2587315962971173
sqrt(2)= 1.4142135623746899
```
### pair
```{r}
deno run pair_test.js

head(x)= 1
tail(x)= 2      
head(head(z))= 1
head(tail(z))= 3
```
### cond?a:b
```{r}
if(cond) return a else b
```
```{r}
m==0?a
    :m==1?b
    :erro
```
### return
```{r}
return (m) => m(x,y)

return function(m){return m(x,y)}
```