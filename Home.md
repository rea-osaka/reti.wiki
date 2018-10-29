# Welcome to the reti wiki!

## 各類型ごとの追加データ対応

||宅地（土地と建物）|宅地（土地）|中古マンション等|農地・林地|
|:---|:---|:---|:---|:---|
|date_col|○|○|○|○|
|howfar_col|○|○|○|×|
|howfar_category|○|○|○|×|
|area_size|○|○|×|○|
|huge_land|○|○|×|○|
|floor_size|○|×|×|×|
|too_small_fsize|○|×|×|×|
|huge_fsize|○|×|×|×|
|building_duration|○|×|○|×|
|bd_years|○|×|○|×|
|building_before_war|○|×|○|×|
|room_size|×|×|○|×|
|huge_room|×|×|○|×|



## 列名の対応表

|retiデータ項目名|csvオリジナル日本語列名|csvオリジナルASCII列名|jsonデータ項目名|
|:---|:---|:---|:---|
|なし|No|No|なし|
|種類|種類|Type|Type|
|地域|地域|Region|Region|
|code|市区町村コード|City,Town,Ward,Village code|MunicipalityCode|
|県名|都道府県名|Prefecture|Prefecture|
|市名|市区町村名|City,Town,Ward,Village|Municipality|
|地区名|地区名|Area|DistrictName|
|駅名|最寄駅：名称|Nearest station：Name|NearestStation|
|駅分|最寄駅：距離（分）|Nearest station：Distance(minute)|TimeToNearestStation|
|取引総額|取引価格（総額）|Transaction-price(total)|TradePrice|
|坪単価|坪単価|なし|PricePerUnit|
|間取り|間取り|Layout|FloorPlan|
|面積|面積（㎡）|Area(m^2)|Area|
|土地単価|取引価格（㎡単価）|Transaction-price(Unit price m^2)|UnitPrice|
|土地形状|土地の形状|Land shape|LandShape|
|間口|間口|Frontage|Frontage|
|延床面積|延床面積（㎡）|Total floor area(m^2)|TotalFloorArea|
|建築年|建築年|Year of construction|BuildingYear|
|建物構造|建物の構造|Building structure|Structure|
|建物用途|用途|Use|Use|
|今後|今後の利用目的|Purpose of Use|Purpose|
|道路方位|前面道路：方位|Frontage road：Direction|Direction|
|道路種類|前面道路：種類|Frontage road：Classification|Classification|
|道路幅員|前面道路：幅員（ｍ）|Frontage road：Breadth(m)|Breadth|
|都市計画|都市計画|City Planning|CityPlanning|
|建蔽率|建ぺい率（％）|Maximus Building Coverage Ratio(%)|CoverageRatio|
|容積率|容積率（％）|Maximus Floor-area Ratio(%)|FloorAreaRatio|
|取引時点|取引時点|Transaction period|Period|
|改装|改装|Renovation|Renovation|
|取引事情|取引の事情等|Transactional factors|Remarks|

## 各類型ごとのデータ対応

|列番号|reti|オリジナル|宅地（土地と建物）|宅地（土地）|中古マンション等|農地・林地|
|:---|:---|:---|:---|:---|:---|:---|
|1|種類|種類|○|○|○|○|
|2|地域|地域|○|○|×|×|
|3|code|市区町村コード|○|○|○|○|
|4|県名|都道府県名|○|○|○|○|
|5|市名|市区町村名|○|○|○|○|
|6|地区名|地区名|○|○|○|○|
|7|駅名|最寄駅：名称|○|○|○|×|
|8|駅分|最寄駅：距離（分）|○|○|○|×|
|9|取引総額|取引価格（総額）|○|○|○|○|
|10|坪単価|坪単価|×|○|×|×|
|11|間取り|間取り|×|×|○|×|
|12|面積|面積（㎡）|○|○|○|○|
|13|土地単価|取引価格（㎡単価）|×|○|×|×|
|14|土地形状|土地の形状|○|○|×|×|
|15|間口|間口|○|○|×|×|
|16|延床面積|延床面積（㎡）|○|×|×|×|
|17|建築年|建築年|○|×|○|×|
|18|建物構造|建物の構造|○|×|○|×|
|19|建物用途|用途|○|×|○|×|
|20|今後|今後の利用目的|○|○|○|○|
|21|道路方位|前面道路：方位|○|○|×|×|
|22|道路種類|前面道路：種類|○|○|×|×|
|23|道路幅員|前面道路：幅員（ｍ）|○|○|×|×|
|24|都市計画|都市計画|○|○|○|×|
|25|建蔽率|建ぺい率（％）|○|○|○|×|
|26|容積率|容積率（％）|○|○|○|×|
|27|取引時点|取引時点|○|○|○|○|
|28|改装|改装|×|×|○|×|
|29|取引事情|取引の事情等|○|○|○|○|

