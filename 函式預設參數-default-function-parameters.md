```javascript
// javascript (ES6) 的 函式預設參數 在 函式呼叫時 解析
var a = 2;
function fn(i = a){
  alert(i);
}

a = 4;
fn();  // 4
```

```python
# python 的 函式預設參數 在 函式定義時 解析
a = 2
def fn(i = a):
  print(i)

a = 4
fn()  # 2
```

```python
# python 的 函式預設參數 只在 函式定義時 賦值一次，再次呼叫會保留前次的值
def fn(x, L=[]):
  L.append(x)
  return L

print(fn(1))   # [1]
print(fn(7))   # [1, 7]
print(fn(13))  # [1, 7, 13]
```

```javascript
// javascript (ES6)
function fn(x, L=[]){
  L.push(x);
  return L.toString();
}

console.log(fn(1))   // "1"
console.log(fn(7))   // "7"
console.log(fn(13))  // "13"
```