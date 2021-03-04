@/models/PrefecturePopulationChartDataset.ts

```
export default interface PrefecturePopulationChartDataset {
  label: string;
  data: number[];
  fill: boolean;
  lineTension: number;
  borderColor: string;
}
```
# 説明  

都道府県の総人口の推移をChartに描画するときに扱うパラメータ

|プロパティ|説明|
|---|---|
|label: string| 凡例で表示する文字列 |
|data: number[] | グラフのy軸のパラメーター。今回は都道府県ごとの人口推移を扱う　|
|fill: boolean | グラフの背景色を示す。falseのとき、背景色を透明にする　|
|lineTension: number| グラフの曲がり具合を示す。0の時、直線になる　|
|borderColor: string | 折れ線グラフの色をカラーコードで指定する　|