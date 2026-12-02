# marine-forecast-history

予報履歴の長期保存専用リポジトリ。**人間は push しない。** 更新は GitHub Actions
(`goma-brain` リポジトリの `forecast-collect` ワークフロー)のみが行う。

```
data/predictions/YYYY/MM/YYYY-MM-DD.jsonl   # 取得日(JST)ごとに1ファイル
```

項目の定義は goma-brain 側
`10_wingfoil/wind_forecast/forecast_collector/README.md` を参照。

## 出典

- ECMWF IFS forecast data, © European Centre for Medium-Range Weather Forecasts (ECMWF), licensed under CC BY 4.0.
  風速・風向は地点値へ補間・変換している(加工あり)。
- NOAA/NCEP GFS data.
