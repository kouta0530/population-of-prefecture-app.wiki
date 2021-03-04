@/models/PrefectureCheckBoxParameter

```
export default interface PrefectureCheckBoxParameter {
  prefCode: number;
  prefName: string;
  checked: boolean;
}
```

# 説明
都道府県ごとのチェックボックスの値が更新されたとき、渡されるパラメータ  


|プロパティ|説明|
|---|---|
|prefCode:number|都道府県のコードを示す。人口推移の取得APIで使う|
|prefName:string|都道府県名をしめす |
|checked: boolean|チェックボックスの値を示す。チェックされているときtrueを返す |