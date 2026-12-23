# APEX autonomous validation summary

- engine_version: 8.5-frozen-primary
- scan_mode: FULL80
- run_at_utc: 2026-12-23T01:32:30+00:00
- universe: 80
- result_rows: 80
- valid-data normal rejections: 5
- true data/engine errors: 0
- tickers with isolated OHLC repairs: 36
- total repaired OHLC bars: 85
- selection split: 75% boundary with 5-bar purge/embargo
- A-grade passed after global correction: 0
- watch-or-better: 5

## Top candidates

- 탈락 Micron (MU): strategy=추세 {"fast": 21, "rsi_max": 76, "slow": 100, "vol_min": 0.65}, TEST=144.88%, PF=2.83, timing_p=0.321, q80=0.942, repairs=0, embargo=5, data_end=2026-12-21
- 탈락 삼성전기 (009150.KS): strategy=AI {"threshold": 0.64}, TEST=97.40%, PF=3.10, timing_p=0.309, q80=0.942, repairs=4, embargo=5, data_end=2026-12-23
- 탈락 Intel (INTC): strategy=돌파 {"lookback": 20, "vol": 0.9}, TEST=92.84%, PF=8.20, timing_p=0.062, q80=0.823, repairs=0, embargo=5, data_end=2026-12-21
- 탈락 LG이노텍 (011070.KS): strategy=돌파 {"lookback": 20, "vol": 1.15}, TEST=107.42%, PF=4.37, timing_p=0.173, q80=0.942, repairs=3, embargo=5, data_end=2026-12-23
- 탈락 한화오션 (042660.KS): strategy=반전 {"bb": 0.18, "rsi": 38}, TEST=72.66%, PF=nan, timing_p=0.012, q80=0.494, repairs=3, embargo=5, data_end=2026-12-23
- 탈락 삼성물산 (028260.KS): strategy=추세 {"fast": 8, "rsi_max": 82, "slow": 55, "vol_min": 0.8}, TEST=53.59%, PF=1.83, timing_p=0.160, q80=0.942, repairs=1, embargo=5, data_end=2026-12-23
- 탈락 대한항공 (003490.KS): strategy=반전 {"bb": 0.25, "rsi": 40}, TEST=51.07%, PF=nan, timing_p=0.025, q80=0.494, repairs=2, embargo=5, data_end=2026-12-23
- 탈락 AMD (AMD): strategy=추세 {"fast": 8, "rsi_max": 76, "slow": 55, "vol_min": 0.65}, TEST=33.41%, PF=1.55, timing_p=0.395, q80=0.942, repairs=0, embargo=5, data_end=2026-12-21
- 탈락 삼성SDI (006400.KS): strategy=추세 {"fast": 8, "rsi_max": 82, "slow": 55, "vol_min": 0.8}, TEST=57.93%, PF=1.69, timing_p=0.185, q80=0.942, repairs=2, embargo=5, data_end=2026-12-23
- 탈락 Tesla (TSLA): strategy=반전 {"bb": 0.18, "rsi": 38}, TEST=26.86%, PF=23.58, timing_p=0.012, q80=0.494, repairs=0, embargo=5, data_end=2026-12-21
- 탈락 삼성중공업 (010140.KS): strategy=추세 {"fast": 21, "rsi_max": 74, "slow": 200, "vol_min": 0.7}, TEST=29.24%, PF=1.77, timing_p=0.074, q80=0.847, repairs=3, embargo=5, data_end=2026-12-23
- 탈락 셀트리온 (068270.KS): strategy=반전 {"bb": 0.25, "rsi": 40}, TEST=20.13%, PF=6.45, timing_p=0.198, q80=0.942, repairs=5, embargo=5, data_end=2026-12-23
- 탈락 기아 (000270.KS): strategy=반전 {"bb": 0.1, "rsi": 35}, TEST=20.45%, PF=5.56, timing_p=0.123, q80=0.942, repairs=2, embargo=5, data_end=2026-12-23
- 탈락 Caterpillar (CAT): strategy=돌파 {"lookback": 20, "vol": 0.9}, TEST=17.29%, PF=2.07, timing_p=0.160, q80=0.942, repairs=0, embargo=5, data_end=2026-12-21
- 탈락 HLB (028300.KQ): strategy=반전 {"bb": 0.25, "rsi": 40}, TEST=11.35%, PF=nan, timing_p=0.259, q80=0.942, repairs=7, embargo=5, data_end=2026-12-23
