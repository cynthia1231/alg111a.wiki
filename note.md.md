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
