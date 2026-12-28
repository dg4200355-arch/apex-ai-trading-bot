# APEX autonomous validation summary

- engine_version: 8.5-frozen-primary
- scan_mode: FULL80
- run_at_utc: 2026-12-28T01:28:29+00:00
- universe: 80
- result_rows: 80
- valid-data normal rejections: 7
- true data/engine errors: 0
- tickers with isolated OHLC repairs: 36
- total repaired OHLC bars: 85
- selection split: 75% boundary with 5-bar purge/embargo
- A-grade passed after global correction: 2
- watch-or-better: 7

## Top candidates

- 탈락 삼성전기 (009150.KS): strategy=돌파 {"lookback": 20, "vol": 0.9}, TEST=282.96%, PF=8.65, timing_p=0.074, q80=0.741, repairs=4, embargo=5, data_end=2026-12-28
- 탈락 Micron (MU): strategy=추세 {"fast": 21, "rsi_max": 76, "slow": 100, "vol_min": 0.65}, TEST=143.28%, PF=2.83, timing_p=0.444, q80=0.961, repairs=0, embargo=5, data_end=2026-12-24
- 탈락 LG이노텍 (011070.KS): strategy=돌파 {"lookback": 55, "vol": 1.0}, TEST=155.39%, PF=9.26, timing_p=0.099, q80=0.790, repairs=3, embargo=5, data_end=2026-12-28
- 탈락 Intel (INTC): strategy=추세 {"fast": 21, "rsi_max": 74, "slow": 200, "vol_min": 0.7}, TEST=132.08%, PF=3.48, timing_p=0.074, q80=0.741, repairs=0, embargo=5, data_end=2026-12-24
- 탈락 한화오션 (042660.KS): strategy=반전 {"bb": 0.18, "rsi": 38}, TEST=72.66%, PF=nan, timing_p=0.012, q80=0.198, repairs=3, embargo=5, data_end=2026-12-28
- 탈락 SK하이닉스 (000660.KS): strategy=AI {"threshold": 0.56}, TEST=59.93%, PF=2.22, timing_p=0.247, q80=0.898, repairs=3, embargo=5, data_end=2026-12-28
- A 대한항공 (003490.KS): strategy=반전 {"bb": 0.25, "rsi": 40}, TEST=48.37%, PF=44.13, timing_p=0.012, q80=0.198, repairs=2, embargo=5, data_end=2026-12-28
- A 한국전력 (015760.KS): strategy=AI {"threshold": 0.52}, TEST=38.76%, PF=14.61, timing_p=0.012, q80=0.198, repairs=0, embargo=5, data_end=2026-12-28
- 탈락 삼성물산 (028260.KS): strategy=추세 {"fast": 8, "rsi_max": 82, "slow": 55, "vol_min": 0.8}, TEST=40.25%, PF=1.68, timing_p=0.210, q80=0.898, repairs=1, embargo=5, data_end=2026-12-28
- 탈락 AMD (AMD): strategy=추세 {"fast": 8, "rsi_max": 76, "slow": 55, "vol_min": 0.65}, TEST=33.41%, PF=1.55, timing_p=0.494, q80=0.988, repairs=0, embargo=5, data_end=2026-12-24
- 탈락 삼성중공업 (010140.KS): strategy=반전 {"bb": 0.18, "rsi": 38}, TEST=30.11%, PF=7.14, timing_p=0.086, q80=0.768, repairs=3, embargo=5, data_end=2026-12-28
- 탈락 Tesla (TSLA): strategy=반전 {"bb": 0.18, "rsi": 38}, TEST=26.86%, PF=23.58, timing_p=0.012, q80=0.198, repairs=0, embargo=5, data_end=2026-12-24
- 탈락 삼성SDI (006400.KS): strategy=추세 {"fast": 8, "rsi_max": 82, "slow": 55, "vol_min": 0.8}, TEST=50.53%, PF=1.63, timing_p=0.235, q80=0.898, repairs=2, embargo=5, data_end=2026-12-28
- 탈락 Berkshire (BRK-B): strategy=반전 {"bb": 0.25, "rsi": 40}, TEST=21.93%, PF=nan, timing_p=0.012, q80=0.198, repairs=0, embargo=5, data_end=2026-12-24
- 탈락 기아 (000270.KS): strategy=반전 {"bb": 0.1, "rsi": 35}, TEST=20.45%, PF=5.56, timing_p=0.111, q80=0.808, repairs=2, embargo=5, data_end=2026-12-28
