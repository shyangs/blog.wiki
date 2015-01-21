本文是研究 注音轉拼音 而產生的心得。並且開了一個[將注音輸入法詞庫轉換為拼音輸入法詞庫](https://github.com/shyangs/bd2pd)。
# bopomofo.schema.yaml 的拼寫運算規則
從規則00到規則29依序運算，把漢語拼音轉換成注音。
```perl
# YAML
# 規則00，碼表中有幾個拼音不明的字，編碼成xx了，消滅它
    - erase/^xx$/
# 規則01，
    - xform/^m(\d)$/mu$1/  # 呣
# 規則02，
    - xform/^r5$/er5/  # 〜兒，漢語拼音中，在拼音後連寫-r 表示兒化。例如: 妹（meir），妹儿（meir）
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

# 注音／拼音有發音差異的字音
* 「呣」漢語拼音有三個音「m2」「m4」「mou2」，台灣只有「mou2」(「ㄇㄡˊ」一個音). 在0.9.30注音臺灣正體方案，要打「ㄇㄨˊ」。
* 「攣」漢語拼音只有一個音「luan2」，台灣有兩個音「luan2」(ㄌㄨㄢˊ)、「lvan2」(ㄌㄩㄢˊ)、「lian」(ㄌㄧㄢˋ)三個音。漢拼中「lvan」(ㄌㄩㄢ)為無效拼音（沒有這個音）。 在0.9.30注音臺灣正體方案，要打「ㄌㄨㄢ」替代「ㄌㄩㄢ」。

# 從注音轉換為拼音
規則00到規則29倒序「逆運算」（即：規則29到規則00依序「逆運算」），把注音轉換成漢語拼音。
* 「ㄝ」字注音鍵值「,」:
  * 逆規則29，"," -29> "E"
  * 逆規則24，"E" -24> "eh"。「eh」為「欸」字的漢語拼音全拼。
  * **但臺灣實際上沒人將「欸」字唸成「ㄝ」，「欸」字注音只有「ㄞ」「ㄞˇ」「**ㄟˋ**」沒有「ㄝ」音。**在0.9.30注音臺灣正體方案，「欸」字注音為「ㄝ」「ㄞ」「ㄞˇ」「**ㄟ**」
* 「二」："-4" -29> "R4" -23> "er4"
* 「恩」："p " -29> "N1" -22> "en1"
* 「按」："04" -29> "M4" -21> "an4"
* 「崩」："1/ " -29> "bG1" -20> "beng1"
* 「風」："z/ " -29> "fG1" -20> "feng1"
* 「旁」："q;6" -29> "pK2" -19> "pang2"
* 「有」："u.3" -29> "iU3" -18> "iou3" -06> "you3"
* 「小」："vul3" -29> "xiO3" -17> "xiao3"
* 「妹」："ao4" -29> "mI4" -16> "mei4"
* 「台」："w96" -29> "tA2" -15> "tai2"
* 「自」："y4" -29> "z4" -14> "zi4"
* 「師」："g " -29> "S1" -13> "shi1"
* 「查」："t86" -29> "Ca2" -12> "cha2"
* 「桌」："5ji " -29> "Zuo1" -11> "zhuo1"
* 「巾」："rup " -29> "jiN1" -22> "jien1" -10> "jin1"
* 「晶」："ru/ " -29> "jiG1" -20> "jieng1" -10> "jing1"
* 「略」："xm,4" -29> "lvE4" -25> "lve4"
* 「雪」："vm,3" -29> "xvE3" -25> "xve3" -09> "xue3"
* 「去」："fm4" -29> "qv4" -09> "qu4"
* 「女」："sm3" -29> "nv3"
* 「魚」："m6" -29> "v2" -08> "iu2"-06> "yu2"
* 「月」："m,4" -29> "vE3" -25> "ve3" -08> "iue3" -06> "yue3"
* 「翁」："j/ " -29> "uG1" -20> "ueng1" -07> "weng1"
* 「眾」："5j/4" -29> "ZuG4" -20> "Zueng4" -11> "zhueng1" -10> "zhung1" -05> "zhong1"
* 「追」："5jo " -29>  "ZuI1" -16> "Zuei1" -11> "zhuei1" -04> "zhui1"
* 「妞」："su. " -29> "niU1" -18> "niou1" -03> "niu1"
* 「謀」："a.6" -29> "mU2" -18> "mou2"
* 「模」(ㄇㄨˊ)："aj6" -29> "mu2"

```javascript
//　javascript： 注音音節鍵碼 => 中介 => 漢語拼音音節編碼
var 注音鍵碼轉漢拚 = function(注音音節鍵值編碼){
  // 逆規則29，
  var 注音鍵碼表 = "1qaz2wsxedcrfv5tgbyhnujm8ik,9ol.0p;/- 6347";
  var 中介鍵碼表 = "bpmfdtnlgkhjqxZCSrzcsiuvaoeEAIOUMNKGR12345"; // 漢語拼音的擴充版(和注音一對一)
  return 注音音節鍵值編碼.split("").map(function(碼元){
    return 中介鍵碼表[注音鍵碼表.indexOf(碼元)];
  }).join("")
  // 漢拼中「lvan」(ㄌㄩㄢ)為無效拼音（沒有這個音）。以「ㄌㄨㄢ」替代「ㄌㄩㄢ」。
    .replace(/^lvM(\d)$/, "luM$1")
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
    .replace(/^([zcsr])(\d)$/, "$1i$2")
  // 逆規則13，例子：師（"S1" ,"shi1"），沙（"Sa1", "sha1"）
    .replace(/^S(\d)$/, "shi$1").replace(/^S/, "sh")
  // 逆規則12，例子：持（"C2" ,"chi2"），查（"Ca2", "cha2"）
    .replace(/^C(\d)$/, "chi$1").replace(/^C/, "ch")
  // 逆規則11，例子：志（"Z1" ,"zhi1"），炸（"Za1", "zha1"）
    .replace(/^Z(\d)$/, "zhi$1").replace(/^Z/, "zh")
  // 逆規則08，
    .replace(/^v/, "iu")
  // 逆規則07，例子：吳（"u2" ,"wu2"），挖（"ua1", "wa1"），「翁」
    .replace(/^u(\d)$/, "wu$1").replace(/^u/, "w")
  // 逆規則06，例子：因應，易（"i4" ,"yi4"），亞（"ia3", "ya3"）
    .replace(/^ien/, "yin").replace(/^i(\d)$/, "yi$1").replace(/^i/, "y")
  // 逆規則10
    .replace(/([iuv])en/g, "$1n")
  // 逆規則09，
    .replace(/^([jqx])vng/, "$1iung").replace(/^([jqx])v/, "$1u")
  // 逆規則05，
    .replace(/ung/g, "ong")
  // 逆規則04，
    .replace(/uei/g, "ui")
  // 逆規則03，
    .replace(/iou/g, "iu");
  // 逆規則02，兒化音，微軟、雅虎、新酷音的注音輸入法皆沒有輕聲兒化音
  //.replace(/^er5$/, "r5")
};
```