@/models/PrefecturePopulationChartData.ts

```
export default interface PrefecturePopulationChartData {
  labels: number[];
  datasets: PrefecturePopulationChartDataset[];
}
```
# 説明
Chart上で描画する折れ線グラフのデータを扱うパラメータ


|プロパティ|説明|
|---|---|
|labels:number[]| x軸で表示する値を扱う |
|datasets:[PrefecturePopulationChartDataset[]](https://github.com/kouta0530/population-of-prefecture-app/wiki/PrefecturePopulationChartDataset)| 都道府県ごとの折れ線グラフを描画するためのパラメーター　|