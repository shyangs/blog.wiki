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

i = 4
fn()  # 2
```
