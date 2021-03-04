@/models/prefecture.ts

```
export default interface Prefecture {
  prefCode: number;
  prefName: string;
}
```
# 説明
都道府県一覧を取得するときなどに使われるパラメータ  


|プロパティ|説明|
|---|---|
|prefCode:number|都道府県のコードを示す。人口推移の取得APIで使う|
|prefName:string|都道府県名をしめす |