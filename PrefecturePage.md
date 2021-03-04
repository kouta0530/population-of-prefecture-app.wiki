@views/PrefecturePage.vue

<img src="https://user-images.githubusercontent.com/38244340/109844901-ed663c80-7c8f-11eb-9580-f89e747d3f49.png" height="500px">

1. ヘッダー   
2. ラベル
3. チェックボックス
4. チャート

# 概要

## 1. ヘッダー
入力された文字列や背景色等のヘッダーを表示する

## 2. ラベル
入力された文字列を表示する

## 3. チェックボックス
押下したとき、都道府県の総人口の推移を取得し、リストに追加する  
もう一度、押下するとリストから都道府県の総人口の推移を取り出す。  

## 4. チャート
リスト内の都道府県ごとの総人口の推移をチャートに描画する

# params
|パラメータ名|説明|
|---|---|
|public prefectureList?: [Prefecture[]]()| 都道府県一覧  |
|public prefecturePopulationChartData: [PrefecturePopulationChartData](https://github.com/kouta0530/population-of-prefecture-app/wiki/PrefecturePopulationChartData) | Chart上で表示する都道府県ごとの折れ線グラフのデータ |
|public options | Chartで扱うoptions用の変数 |


# methods

|メソッド名|説明|
|---|---|
|async created() | 都道府県一覧を取得する |
|getPrefectureCode(value: [PrefectureCheckBoxParameter](https://github.com/kouta0530/population-of-prefecture-app/wiki/PrefectureCheckBoxParameter)) | 子コンポーネントから渡されたチェックボックスの値に応じて、都道府県の総人口を取得、削除を行う |
|async getPrefecturePopulation(prefCode: number, prefName: string) | 都道府県コードから対応する総人口推移を取得する |
|addPrefecturePopulationChartDataset(prefName: string, items: [PrefecturePopulation[]](https://github.com/kouta0530/population-of-prefecture-app/wiki/PrefecturePopulation) )  | 取得した都道府県の総人口の推移を折れ線グラフに追加する |
|removePrefecturePopulationChartDataset(prefName: string | Chartから対応する都道府県の折れ線グラフを削除する |

