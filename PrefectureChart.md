@/components/PrefectureChart.vue

Chartを表示するコンポーネント  

# クラス
```
class PrefectureChart extends Mixins(Line, mixins.reactiveProp)
```

# Prop

|プロパティ名|説明|
|---|---|
|options?: Chart.ChartOptions| Chart.jsでのoptions変数に対応する |

# methods

|メソッド名|説明|
|---|---|
|mounted()|折れ線グラフが追加されたとき、またはオプションが変わったとき、Chartを描画するよう設定する |