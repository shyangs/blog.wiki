# bopomofo.schema.yaml 的拼寫運算規則
從規則00到規則29依序運算，把漢語拼音轉換成注音。
```YAML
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
# 規則06，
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
* 「女」字注音實際鍵值「sm3」:
  * 逆規則29，「sm3」->「nv3」
  * 「nv3」為「女」字的漢語拼音全拼。
* 「略」字注音實際鍵值「xm,4」:
  * 逆規則29，「xm,4」->「lvE4」
  * 逆規則25，「lvE4」->「lve4」
  * 「lve4」為「略」字的漢語拼音全拼。
* 「直」字注音實際鍵值「56」:
  * 逆規則29，「56」->「Z2」
  * 逆規則11，「Z2」->「zhi2」／「zi2」。
  * 「zhi2」為「直」字的漢語拼音全拼。