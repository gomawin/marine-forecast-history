# marine-forecast-history

予報履歴の長期保存専用リポジトリ。**人間は push しない。** 更新は GitHub Actions
(`goma-brain` リポジトリの `forecast-collect` ワークフロー)のみが行う。

```
data/predictions/YYYY/MM/YYYY-MM-DD.jsonl   # 取得日(JST)ごとに1ファイル
```

- モデル: `ecmwf` / `gfs` / `consensus`(計算による統合)
- 項目の定義・経緯: goma-brain の `10_wingfoil/wind_forecast/forecast_collector/docs/`
  (`SPEC.md` が現状仕様、`HISTORY.md` が経緯)

## 出典

- ECMWF IFS forecast data, (c) European Centre for Medium-Range Weather Forecasts (ECMWF), licensed under CC BY 4.0.
  風速・風向は地点値へ補間・変換している(加工あり)。
- NOAA/NCEP GFS data.
