# Chart用のコンポーネントの設計

1. vue-property-decoratorからMixintをimportする
2. vue-chart.jsからmixinsとグラフタイプをimportする(今回はLine)
3. Mixinを継承する。Mixinの値は2.でimportしたものを使う。(mixins.reactivePropとすることでporpが変わったときに再描画される)
4. mountedにthis.render(this.chartData,this.options)を呼ぶ

* templateは記載しないこと
* optionsのみをPropで用意すること(chartDataは必要ない)


# 参考リンク
https://qiita.com/kiyc/items/a94a202bf06fff644f62  
https://belltree.life/vue-chartjs/

TypeScriptは[こちら](https://blog.isystk.com/system_develop/frontend/vuejs/778/)

optionsについては[こちら](http://www.kogures.com/hitoshi/javascript/chartjs/index.html)を参考