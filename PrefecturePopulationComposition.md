@/models/PrefecturePopulationComposition.ts

```
export default interface PrefecturePopulationComposition {
  label: string;
  data: PrefecturePopulation[];
}
```
# 説明
都道府県の人口推移を取得したときに使われるパラメータ


|プロパティ|説明|
|---|---|
|label:string| 扱うデータの種類を示す　|
|data:PrefecturePopulation[]|　都道府県の人口推移を取得したときに使われるパラメータ。詳しくは [こちら](https://github.com/kouta0530/population-of-prefecture-app/wiki/PrefecturePopulationPopulation) |