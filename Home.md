# Welcome to the reti wiki!

retiは、国土交通省が配布している不動産取引価格情報（Real Estate Transaction-price Infomation data）をＲ言語で扱いやすくするためのツールが入っているＲパッケージです。

不動産取引価格情報は、次のURLからcsv形式のデータをzip圧縮したファイルとしてダウンロードすることが出来ます。
http://www.land.mlit.go.jp/webland/download.html

## このwikiでは次のコンテンツを用意しています。

 * retiパッケージについて
 * 不動産取引価格情報について
 * retiのインストール
 * retiの使い方
 * retiの関数一覧


# 不動産取引価格情報の詳細

オリジナルCSVデータの各列の詳細については、国土交通省の以下のページが参考になります。
http://www.land.mlit.go.jp/webland/note.html

## 列名の対応
retiでは、オリジナルCSVデータをＲのデータフレーム型に変換する際に、列名をより扱いやすいものに変更しています。
どの様に変換しているかは、[列名の対応表](https://github.com/rea-osaka/reti/wiki/%E5%88%97%E5%90%8D%E3%81%AE%E5%AF%BE%E5%BF%9C%E8%A1%A8)にまとめてあります。（この表には、英語版CSVの列名、webapi経由で得られるデータのjson項目名も併せてまとめています）

## 種別類型と各列のデータ対応
オリジナルCSVデータでは、不動産種別類型が混在しています。
そのため、全ての種別類型が全てのデータ列に対応しているわけでは無いので、これらデータの対応を[各種類ごとのデータ列対応表](https://github.com/rea-osaka/reti/wiki/%E5%90%84%E7%A8%AE%E9%A1%9E%E3%81%94%E3%81%A8%E3%81%AE%E3%83%87%E3%83%BC%E3%82%BF%E5%88%97%E5%AF%BE%E5%BF%9C%E8%A1%A8)にまとめました。

