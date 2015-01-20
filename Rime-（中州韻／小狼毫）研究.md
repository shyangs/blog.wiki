# bopomofo.schema.yaml 的拼寫運算規則
從規則00到規則29依序運算，把漢語拼音轉換成注音。
```perl
# YAML
# 規則00，
    - erase/^xx$/
# 規則01，
    - xform/^m(\d)$/mu$1/  # 呣
# 規則02，
    - xform/^r5$/er5/  # 〜兒
# 規則03，
    - xform/iu/iou/
# 規則04，
    - xform/ui/uei/
# 規則05，
    - xform/ong/ung/
# 規則06：易(yi4)、亞(ya3)
    - xform/^yi?/i/
# 規則07，
    - xform/^wu?/u/
# 規則08，
    - xform/iu/v/
# 規則09，
    - xform/^([jqx])u/$1v/
# 規則10，
    - xform/([iuv])n/$1en/
# 規則11，
    - xform/^zhi?/Z/
# 規則12，
    - xform/^chi?/C/
# 規則13，
    - xform/^shi?/S/
# 規則14，
    - xform/^([zcsr])i/$1/
# 規則15，
    - xform/ai/A/
# 規則16，
    - xform/ei/I/
# 規則17，
    - xform/ao/O/
# 規則18，
    - xform/ou/U/
# 規則19，
    - xform/ang/K/
# 規則20，
    - xform/eng/G/
# 規則21，
    - xform/an/M/
# 規則22，
    - xform/en/N/
# 規則23，
    - xform/er/R/
# 規則24，
    - xform/eh/E/
# 規則25，
    - xform/([iv])e/$1E/
# 規則26，（首字母）簡拼支援：例如，「大」字的漢語拼音全拼為「da4」三個字母，可以減拼為聲母(d)一個字母
    - abbrev/^([bpmfdtnlgkhjqxZCSrzcs]).+$/$1/
# 規則27，支援聲調省略：例如，「大」字的注音漢語拼音全拼為「da4」三個字母，可以省略聲調(4)，減拼為(da)兩個字母
    - derive/^([A-Za-z]+)\d$/$1/
# 規則28，簡拼支援：例如，「大」字的漢語拼音全拼為「da4」三個字母，可以減拼為聲母(d)和聲調(4)兩個字母
    - abbrev/^([bpmfdtnlgkhjqxZCSrzcs]).+(\d)$/$1$2/
# 規則29，把漢語拼音(bpmf...)轉寫成注音（1qaz... 是 ㄅㄆㄇㄈ... 在鍵盤上的實際鍵值）
    - 'xlit|bpmfdtnlgkhjqxZCSrzcsiuvaoeEAIOUMNKGR12345|1qaz2wsxedcrfv5tgbyhnujm8ik,9ol.0p;/- 6347|'
```

# 從注音轉換為拼音
規則00到規則29倒序「逆運算」（即：規則29到規則00依序「逆運算」），把注音轉換成漢語拼音。
* 「略」字注音實際鍵值「xm,4」:
  * 逆規則29，「xm,4」->「lvE4」
  * 逆規則25，「lvE4」->「lve4」。「lve4」為「略」字的漢語拼音全拼。
* 「ㄝ」字注音鍵值「,」:
  * 逆規則29，「,」->「E」
  * 逆規則24，「E」->「eh」。「eh」為「欸」字的漢語拼音全拼。
  * **但臺灣實際上沒人將「欸」字唸成「ㄝ」，「欸」字注音只有「ㄞ」「ㄞˇ」「**ㄟˋ**」沒有「ㄝ」音。**在0.9.30注音臺灣正體方案，「欸」字注音為「ㄝ」「ㄞ」「ㄞˇ」「**ㄟ**」
* 「二」字注音鍵值「-4」:
  * 逆規則29，「-4」->「R4」
  * 逆規則23，「R4」->「er4」。「er4」為「二」字的漢語拼音全拼。
* 「恩」字注音鍵值「p 」:
  * 逆規則29，「p 」->「N1」
  * 逆規則22，「N1」->「en1」。「en1」為「恩」字的漢語拼音全拼。
* 「按」字注音鍵值「04」:
  * 逆規則29，「04」->「M4」
  * 逆規則21，「M4」->「an4」。「an4」為「按」字的漢語拼音全拼。
* 「崩」字注音鍵值「1/ 」:
  * 逆規則29，「1/ 」->「bG1」
  * 逆規則20，「bG1」->「beng1」。「beng1」為「崩」字的漢語拼音全拼。
* 「旁」字注音鍵值「q;6」:
  * 逆規則29，「q;6」->「pK2」
  * 逆規則19，「pK2」->「pang2」。「pang2」為「旁」字的漢語拼音全拼。
* 「有」字注音鍵值「u.3」:
  * 逆規則29，「u.3」->「iU3」
  * 逆規則18，「iU3」->「iou3」
  * 逆規則06，「iou3」->「you3」。「you3」為「有」字的漢語拼音全拼。
* 「小」字注音鍵值「vul3」:
  * 逆規則29，「vul3」->「xiO3」
  * 逆規則17，「xiO3」->「xiao3」。「xiao3」為「小」字的漢語拼音全拼。
* 「妹」字注音鍵值「ao4」:
  * 逆規則29，「ao4」->「mI4」
  * 逆規則16，「mI4」->「mei4」。「mei4」為「妹」字的漢語拼音全拼。

```javascript
// javascript： 注音 => 中介 => 漢語拼音
var 注音音節鍵值編碼 = "xm,4";
// 逆規則29，
var 注音字母表 = "1qaz2wsxedcrfv5tgbyhnujm8ik,9ol.0p;/- 6347";
var 中介字母表 = "bpmfdtnlgkhjqxZCSrzcsiuvaoeEAIOUMNKGR12345"; // 漢語拼音的擴充版(和注音一對一)
注音音節鍵值編碼.split("").map(function(碼元){
  return 中介字母表[注音字母表.indexOf(碼元)];
}).join("")
// 逆規則25，
  .replace(/([iv])E/g, "$1e")
// 逆規則24，
  .replace(/E/g, "eh")
// 逆規則23，
  .replace(/R/g, "er")
// 逆規則22，
  .replace(/N/g, "en")
// 逆規則21，
  .replace(/M/g, "an")
// 逆規則20，
  .replace(/G/g, "eng")
// 逆規則19，
  .replace(/K/g, "ang")
// 逆規則18，
  .replace(/U/g, "ou")
// 逆規則17，
  .replace(/O/g, "ao")
// 逆規則16，
  .replace(/I/g, "ei")
// 逆規則15，
  .replace(/A/g, "ai")
// 逆規則14，
  .replace(/^[zcsr]/, "$1i")
// 逆規則13，例子：師（"S1" ,"shi1"），沙（"Sa1", "sha1"）
  .replace(/^S(\d)$/, "shi$1").replace(/^S/, "sh")
// 逆規則12，例子：持（"C2" ,"chi2"），查（"Ca2", "cha2"）
  .replace(/^C(\d)$/, "chi$1").replace(/^C/, "ch")
// 逆規則11，例子：志（"Z1" ,"zhi1"），炸（"Za1", "zha1"）
  .replace(/^Z(\d)$/, "zhi$1").replace(/^Z/, "zh")
// 逆規則10，
  .replace(/([iuv])en/g, "$1n")
// 逆規則09，
  .replace(/^([jqx])v/, "$1u")
// 逆規則08，
  .replace(/v/g, "iu")
// 逆規則07，例子：吳（"u2" ,"wu2"），挖（"ua1", "wa1"）
  .replace(/^u(\d)$/, "wu$1").replace(/^u/, "w")
// 逆規則06，例子：易（"i4" ,"yi4"），亞（"ia3", "ya3"）
  .replace(/^i(\d)$/, "yi$1").replace(/^i/, "y")
// 逆規則05，
  .replace(/ung/g, "ong")
// 逆規則04，
  .replace(/uei/g, "ui")
// 逆規則03，
  .replace(/iou/g, "iu")
// 逆規則02，
  .replace(/^er5$/, "r5")
// 逆規則01，
  .replace(/^mu(\d)$/, "m$1")
```