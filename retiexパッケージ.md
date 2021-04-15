retiパッケージで取り込んだ土地建物一体データに対して、
平均を始めとする要約統計量の一覧が簡単に得られるようになるツールを含んだ
拡張パッケージ「retiex(レチ・エクステンション)」です。

# インストール

githubからのインストールです。

```
devtools::install_github("rea-osaka/retiex")
```

# 出来ること

主な機能は以下の通り

- 年毎、四半期毎を集計し、平均、標準偏差、四分位の一覧を得られる。
- 対前期間の比率、増減比、差分の一覧が得られる。
- 四半期データの４期を一周期とした、移動要約統計量が得られる。

# 関数の紹介

準備

```
library(tidyverse)
library(reti)
library(retiex)

hirakata <- 
  reti_read_LB("all_osaka.csv") %>% 
  reti_filter_by_city("枚方市") 
```

## retiex_summary() 関数

retiデータを四半期毎の要約統計量データにしてくれます。

```
my_summary <-
  hirakata %>% retiex_summary()
```

年毎にしたい場合は、引数を渡します。

```
my_summary <-
  hirakata %>% retiex_summary(term = "year")
```

## retiex_rolling_summary() 関数

retiデータを四半期毎の移動平均等の要約統計量データにしてくれます。

```
my_summary <-
  hirakata %>% retiex_rolling_summary()
```


## add_change_rate_cols() 関数

求められた要約統計量に、
対前期間との比率列を追加する

```
my_summary %>%
  add_change_rate_cols()
```

## add_change_rate_cols() 関数

求められた要約統計量、または、
先に比率を追加したデータに更に、
対前期間との増減比の列を追加する

```
my_summary %>%
  add_change_rate_cols() %>% 
  add_change_rate_diff_cols()
```

## add_change_diff_cols() 関数

求められた要約統計量、または、
先に比率を追加したデータに更に、
対前期間との差分の列を追加する

```
my_summary %>%
  add_change_rate_cols() %>% 
  add_change_rate_diff_cols() %>% 
  add_change_diff_cols()
```