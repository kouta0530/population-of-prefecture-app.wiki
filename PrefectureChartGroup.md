@/components/PrefectureChartGroup.vue

PrefecturePageで渡されたオプションやdataを受け取り、再描画させるコンポーネント  

# クラス
```
class PrefectureChartGroup extends Vue
```

# Prop

|プロパティ名|説明|
|---|---|
|items?:[PrefecturePopulationChartData](https://github.com/kouta0530/population-of-prefecture-app/wiki/PrefecturePopulationChartData) |Chartの軸やデータをまとめた変数 |
|options?: Chart.ChartOptions| Chart.jsでのoptions変数に対応する |

# methods

|メソッド名|説明|
|---|---|
|get upsertChartData():[PrefecturePopulationChartData](https://github.com/kouta0530/population-of-prefecture-app/wiki/PrefecturePopulationChartData) |折れ線グラフが追加されたとき、Chartに渡す |