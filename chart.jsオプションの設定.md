## 関連issue
[growth_curve_sample#issue5](https://github.com/msm0046/growth_curve_sample/issues/5)

## 参考記事
[chart.js　棒グラフ　オプション色々](https://qiita.com/masatatsu/items/a311e88f19eecd8f47ab)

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