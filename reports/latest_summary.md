# APEX autonomous validation summary

- engine_version: 8.5-frozen-primary
- scan_mode: FULL80
- run_at_utc: 2026-12-21T00:34:50+00:00
- universe: 80
- result_rows: 80
- valid-data normal rejections: 6
- true data/engine errors: 0
- tickers with isolated OHLC repairs: 36
- total repaired OHLC bars: 86
- selection split: 75% boundary with 5-bar purge/embargo
- A-grade passed after global correction: 0
- watch-or-better: 4

## Top candidates

- 탈락 삼성전기 (009150.KS): strategy=돌파 {"lookback": 20, "vol": 0.9}, TEST=279.16%, PF=8.62, timing_p=0.074, q80=0.847, repairs=4, embargo=5, data_end=2026-12-21
- 탈락 Micron (MU): strategy=추세 {"fast": 21, "rsi_max": 76, "slow": 100, "vol_min": 0.65}, TEST=144.88%, PF=2.83, timing_p=0.321, q80=0.969, repairs=0, embargo=5, data_end=2026-12-18
- 탈락 Intel (INTC): strategy=돌파 {"lookback": 20, "vol": 0.9}, TEST=92.36%, PF=8.18, timing_p=0.062, q80=0.823, repairs=0, embargo=5, data_end=2026-12-18
- 탈락 한화오션 (042660.KS): strategy=반전 {"bb": 0.18, "rsi": 38}, TEST=72.66%, PF=nan, timing_p=0.012, q80=0.494, repairs=3, embargo=5, data_end=2026-12-21
- 탈락 삼성물산 (028260.KS): strategy=추세 {"fast": 8, "rsi_max": 82, "slow": 55, "vol_min": 0.8}, TEST=54.28%, PF=1.84, timing_p=0.160, q80=0.969, repairs=1, embargo=5, data_end=2026-12-21
- 탈락 삼성SDI (006400.KS): strategy=추세 {"fast": 8, "rsi_max": 82, "slow": 55, "vol_min": 0.8}, TEST=73.07%, PF=1.81, timing_p=0.160, q80=0.969, repairs=2, embargo=5, data_end=2026-12-21
- 탈락 대한항공 (003490.KS): strategy=반전 {"bb": 0.25, "rsi": 40}, TEST=50.04%, PF=nan, timing_p=0.025, q80=0.494, repairs=2, embargo=5, data_end=2026-12-21
- 탈락 AMD (AMD): strategy=추세 {"fast": 8, "rsi_max": 76, "slow": 55, "vol_min": 0.65}, TEST=33.41%, PF=1.55, timing_p=0.395, q80=0.969, repairs=0, embargo=5, data_end=2026-12-18
- 탈락 Tesla (TSLA): strategy=반전 {"bb": 0.18, "rsi": 38}, TEST=26.86%, PF=23.58, timing_p=0.012, q80=0.494, repairs=0, embargo=5, data_end=2026-12-18
- 탈락 삼성중공업 (010140.KS): strategy=추세 {"fast": 21, "rsi_max": 76, "slow": 100, "vol_min": 0.65}, TEST=29.46%, PF=1.90, timing_p=0.086, q80=0.864, repairs=3, embargo=5, data_end=2026-12-21
- 탈락 셀트리온 (068270.KS): strategy=반전 {"bb": 0.25, "rsi": 40}, TEST=20.13%, PF=6.45, timing_p=0.198, q80=0.969, repairs=5, embargo=5, data_end=2026-12-21
- 탈락 기아 (000270.KS): strategy=반전 {"bb": 0.1, "rsi": 35}, TEST=20.45%, PF=5.56, timing_p=0.148, q80=0.969, repairs=2, embargo=5, data_end=2026-12-21
- 탈락 HLB (028300.KQ): strategy=반전 {"bb": 0.25, "rsi": 40}, TEST=11.35%, PF=nan, timing_p=0.272, q80=0.969, repairs=7, embargo=5, data_end=2026-12-21
- 탈락 Berkshire (BRK-B): strategy=반전 {"bb": 0.25, "rsi": 40}, TEST=18.71%, PF=nan, timing_p=0.025, q80=0.494, repairs=0, embargo=5, data_end=2026-12-18
- 탈락 Amazon (AMZN): strategy=반전 {"bb": 0.1, "rsi": 35}, TEST=25.19%, PF=nan, timing_p=0.049, q80=0.790, repairs=0, embargo=5, data_end=2026-12-18
