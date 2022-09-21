## Big O
### 常用函式階

伺服器德盛式不能稱為算法
00 infinite.py BigO無限大(說法不存在 不能算演算法)

---
## 紅黑數 Red-Black Tree
 (2^n-1) 排滿 / 穩定 / 有效率

---
## 函數
用數學描述物件導向 -> 必要條件:物件狀態外部化
ex. inc(x) -> state=x; inc(state)

---
## __init__ & self

---
## super()

---
```
設計模式
```

---
## Cn取k (Cn,k)
n! -> log
```py
import math
def logFactorial(n):
    r=0
    for i in range(1,n+1):
        r+=math.log(1)
    return r

def factorial(n):
    logf=logFactorial(n)
    return int(math.exp(logf))

def factorial(n):
    p = 1
    for i in range(n):
        p = p * (i+1)
    return p

print(factorial(10))
```

---

## 疊代法則(kind of函數不動點)
### x = f(x)
x1 = f(x0)
x2 = f(x1)
.
.
.
1. 收斂
2. 發散 (not ideal)
3. 振盪
4. 渾沌
## 爬山演算法(極大值)vs下山演算法(極小值)

## 000
1. 隨機
2. 疊代
3. 蒙地卡羅
4. 逐步改良
    a. 貪婪
    b. 爬山
5. 代理 delegate


