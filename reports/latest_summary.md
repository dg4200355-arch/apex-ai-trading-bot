# APEX autonomous validation summary

- engine_version: 8.5-frozen-primary
- scan_mode: FULL80
- run_at_utc: 2026-12-07T02:45:20+00:00
- universe: 80
- result_rows: 80
- valid-data normal rejections: 9
- true data/engine errors: 0
- tickers with isolated OHLC repairs: 36
- total repaired OHLC bars: 85
- selection split: 75% boundary with 5-bar purge/embargo
- A-grade passed after global correction: 0
- watch-or-better: 5

## Top candidates

- 탈락 삼성전기 (009150.KS): strategy=돌파 {"lookback": 20, "vol": 0.9}, TEST=286.25%, PF=8.68, timing_p=0.123, q80=0.926, repairs=4, embargo=5, data_end=2026-12-07
- 탈락 Micron (MU): strategy=추세 {"fast": 21, "rsi_max": 76, "slow": 100, "vol_min": 0.65}, TEST=186.92%, PF=3.13, timing_p=0.185, q80=0.926, repairs=0, embargo=5, data_end=2026-12-04
- 탈락 AMD (AMD): strategy=추세 {"fast": 8, "rsi_max": 76, "slow": 55, "vol_min": 0.65}, TEST=76.76%, PF=1.97, timing_p=0.296, q80=1.000, repairs=0, embargo=5, data_end=2026-12-04
- 탈락 한화오션 (042660.KS): strategy=반전 {"bb": 0.18, "rsi": 38}, TEST=72.66%, PF=nan, timing_p=0.012, q80=0.658, repairs=3, embargo=5, data_end=2026-12-07
- 탈락 삼성SDI (006400.KS): strategy=추세 {"fast": 8, "rsi_max": 82, "slow": 55, "vol_min": 0.8}, TEST=72.81%, PF=1.80, timing_p=0.185, q80=0.926, repairs=2, embargo=5, data_end=2026-12-07
- B 대한항공 (003490.KS): strategy=반전 {"bb": 0.25, "rsi": 40}, TEST=43.89%, PF=10.79, timing_p=0.025, q80=0.658, repairs=2, embargo=5, data_end=2026-12-07
- 탈락 삼성물산 (028260.KS): strategy=추세 {"fast": 8, "rsi_max": 82, "slow": 55, "vol_min": 0.8}, TEST=48.74%, PF=1.71, timing_p=0.173, q80=0.926, repairs=1, embargo=5, data_end=2026-12-07
- 탈락 Salesforce (CRM): strategy=추세 {"fast": 8, "rsi_max": 82, "slow": 55, "vol_min": 0.8}, TEST=31.68%, PF=2.32, timing_p=0.037, q80=0.741, repairs=0, embargo=5, data_end=2026-12-04
- 탈락 삼성중공업 (010140.KS): strategy=추세 {"fast": 21, "rsi_max": 76, "slow": 100, "vol_min": 0.65}, TEST=24.68%, PF=1.74, timing_p=0.111, q80=0.926, repairs=3, embargo=5, data_end=2026-12-07
- 탈락 Caterpillar (CAT): strategy=돌파 {"lookback": 20, "vol": 0.9}, TEST=21.68%, PF=2.31, timing_p=0.198, q80=0.930, repairs=0, embargo=5, data_end=2026-12-04
- 탈락 셀트리온 (068270.KS): strategy=반전 {"bb": 0.25, "rsi": 40}, TEST=20.13%, PF=6.45, timing_p=0.185, q80=0.926, repairs=5, embargo=5, data_end=2026-12-07
- 탈락 기아 (000270.KS): strategy=반전 {"bb": 0.1, "rsi": 35}, TEST=20.45%, PF=5.56, timing_p=0.160, q80=0.926, repairs=2, embargo=5, data_end=2026-12-07
- 탈락 Berkshire (BRK-B): strategy=반전 {"bb": 0.25, "rsi": 40}, TEST=18.71%, PF=nan, timing_p=0.025, q80=0.658, repairs=0, embargo=5, data_end=2026-12-04
- 탈락 Amazon (AMZN): strategy=반전 {"bb": 0.1, "rsi": 35}, TEST=25.19%, PF=nan, timing_p=0.049, q80=0.790, repairs=0, embargo=5, data_end=2026-12-04
- 관찰 신한지주 (055550.KS): strategy=돌파 {"lookback": 20, "vol": 0.9}, TEST=12.34%, PF=2.60, timing_p=0.370, q80=1.000, repairs=2, embargo=5, data_end=2026-12-07
