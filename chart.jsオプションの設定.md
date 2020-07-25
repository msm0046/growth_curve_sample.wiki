## 参考記事
[chart.js　棒グラフ　オプション色々](https://qiita.com/masatatsu/items/a311e88f19eecd8f47ab)

## 実装したいオプション
- y軸に身長(cm)と体重(kg)の数値を設定したい
- 身長(cm)と体重(kg)を入力するフォームを作りたい
- 身長(cm)と体重(kg)をデータベースに保存したい
- 保存された身長(cm)と体重(kg)の値を折れ線グラフとして表示したい

## 実装したオプション
ディレクトリ`app/assets/JavaScripts/growth_curve_sample.coffee`

**グラフのタイプ**

`type: 'line'`

**x軸データ**
```
data: {
       labels: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12],
}
```

**レスポンシブ**
```
options: {
       responsive: true,
}
```