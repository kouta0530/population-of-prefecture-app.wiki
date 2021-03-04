@/components/PrefectureCheckBox.vue

チェックボックスとラベルを表示し、値が更新されたとき親コンポーネントに渡すコンポーネント

# クラス
```
 class PrefectureCheckBox extends Vue
```

# Prop

|プロパティ名|説明|
|---|---|
|prefCode?: number |都道府県のコードを示す |
|prefName?: string | 都道府県名を示す |

# Emit 

|Emit名|値|
|---|---|
|selectedPrefecture |[PrefectureCheckBoxParameter](https://github.com/kouta0530/population-of-prefecture-app/wiki/PrefectureCheckBoxParameter) |

# methods
なし