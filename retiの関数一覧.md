# 読み込み用の関数

国土交通省配布の不動産取引価格情報csvファイルをＲに取り込むための関数です。

取り込みたい種類ごとに異なる関数を使います。
また、これらの関数を使うと、それぞれの種類に応じたデータ分析をしやすくするための追加データが付け足されます。
これら関数は、csvファイルから取り込んだデータをdata.frame型のデータとして出力します。

|種別類型|対応する関数|
|:---|:---|
|宅地（土地と建物）|get_LBdata()|
|宅地（土地）|get_LOdata()|
|中古マンション等|get_Mdata()|
|農地・林地|get_FWdata()|

第一引数にcsvファイルのパスを渡します。

例
```R
osaka <- get_LOdata("sample_osaka.csv")
```

複数ファイルのベクトルを渡した場合、取り込まれたデータは一つのデータフレームファイルにまとめられて出力されます。

例
```R
osaka_hyougo <- get_LOdata(c("sample_osaka.csv","sample_hyougo.csv"))
```


また、これら種類別取り込み関数のベースとなっている、ファイルから取り込んで列名だけを変更する関数もあります。

|種別類型|対応する関数|
|:---|:---|
|汎用|read_csvfile()|


# データ選別用の関数


## 種別毎のデータを取り出す
不動産取引価格情報では、種類が「宅地（土地）」と「宅地（土地と建物）」のものについては、種別データがあります。
get_LOdata()及びget_LBdata()関数は、デフォルトで全ての種別を取り込みます。これらのデータから特定の種別のデータのみを取り出したい場合に`subset_with_kind()`関数が使えます。

|選別したいもの|対応する関数|
|:---|:---|
|種別|subset_with_kind()|

使い方は、第一引数に対象となるデータフレーム、第二引数に取り出したい種別を表す文字列を渡します。
種別を表す文字は次の通りです。

|文字|意味|
|:---|:---|
|R|住宅地(Residence)|
|C|商業地(Commercial)|
|F|工業地(Factory)|
|U|宅地見込地(Unresidence)|

複数の文字を与えると複数種類を選択できます。

例
```R
osaka <- get_LOdata("sample_osaka.csv")
resi_osaka <- subset_with_kind(osaka, "R")
factory_and_commerce_osaka <- subset_with_kind(osaka, "FC")
```

また、この関数は、get_LOdata()及びget_LBdata()関数の内部で呼び出されており、kind引数に種別に対応する文字列を渡すことで、csv取り込み時に種別を指定することも出来る。（デフォルトでは、kind引数に"RCFU"が渡されている）

例
```R
reti_osaka <- get_LOdata("sample_osaka.csv", kind = "R")
```

## 市名等でデータを取り出す
上記関数で取り込まれたデータを、都道府県、市、駅名で簡単に選別できます。

|選別したいもの|対応する関数|
|:---|:---|
|都道府県|reti_extract_by_prefecture()|
|市|reti_extract_by_city()|
|駅名|reti_extract_by_station()|

第一引数に対象となるデータフレームを第二引数に取り出したい都道府県名、市名等を文字列で渡します。

例
```R
osaka <- get_LOdata("sample_osaka.csv")
hirakata <- reti_extract_by_city(osaka, "枚方市")
```

複数のものを取り出したい場合は、複数文字列をベクトルにして渡します。ベクトルはc()関数で作成できます。

```R
osaka <- get_LOdata("sample_osaka.csv")
kitakawachi <- reti_extract_by_city(osaka, c("枚方市","寝屋川市","交野市","守口市","門真市","大東市","四条畷市"))
```

内部では、第二引数の文字列をパターンとして先頭一致するパターンとして検索関数に渡しています。

