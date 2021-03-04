@/components/PrefectureLabel.vue

ヘッダーなど、見出しの文字列を表示するコンポーネント

# クラス
```
class PrefectureLabel extends Vue
```

# Prop

|プロパティ名|説明|
|---|---|
|label?: string | 表示する文字列 |
|size!: number　| 文字列のfont-sizeを調整する |
|color?: string | 文字列の色を指定する |
|align?: string| text-alignを設定する |

# methods

|メソッド名|説明|
|---|---|
|get fontSize(): number| 画面のサイズに応じて、文字列の大きさを調整する。678px以下の時、size * 1.5をフォントサイズとする |
|get alignChange() | 画面のサイズに応じてtext-alignを変更する678px以下の時、中央ぞろえにする |
|updateWindowWidth()  | 画面のサイズを更新する　|
|mounted() | resizeイベントを追加する |
|destory()| resizeイベントを削除する |
