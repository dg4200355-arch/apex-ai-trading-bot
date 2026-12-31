# APEX autonomous validation summary

- engine_version: 8.5-frozen-primary
- scan_mode: FULL80
- run_at_utc: 2026-12-31T01:49:27+00:00
- universe: 80
- result_rows: 80
- valid-data normal rejections: 5
- true data/engine errors: 0
- tickers with isolated OHLC repairs: 36
- total repaired OHLC bars: 85
- selection split: 75% boundary with 5-bar purge/embargo
- A-grade passed after global correction: 0
- watch-or-better: 6

## Top candidates

- 탈락 Micron (MU): strategy=추세 {"fast": 21, "rsi_max": 76, "slow": 100, "vol_min": 0.65}, TEST=141.87%, PF=2.82, timing_p=0.383, q80=0.920, repairs=0, embargo=5, data_end=2026-12-29
- 탈락 Intel (INTC): strategy=추세 {"fast": 21, "rsi_max": 74, "slow": 200, "vol_min": 0.7}, TEST=135.63%, PF=3.61, timing_p=0.074, q80=0.920, repairs=0, embargo=5, data_end=2026-12-29
- 탈락 LG이노텍 (011070.KS): strategy=돌파 {"lookback": 55, "vol": 1.0}, TEST=123.63%, PF=8.52, timing_p=0.123, q80=0.920, repairs=3, embargo=5, data_end=2026-12-30
- 탈락 삼성전기 (009150.KS): strategy=AI {"threshold": 0.52}, TEST=111.84%, PF=2.47, timing_p=0.457, q80=0.920, repairs=4, embargo=5, data_end=2026-12-30
- 탈락 한화오션 (042660.KS): strategy=반전 {"bb": 0.18, "rsi": 38}, TEST=72.66%, PF=nan, timing_p=0.012, q80=0.329, repairs=3, embargo=5, data_end=2026-12-30
- B 대한항공 (003490.KS): strategy=반전 {"bb": 0.25, "rsi": 40}, TEST=46.41%, PF=18.79, timing_p=0.012, q80=0.329, repairs=2, embargo=5, data_end=2026-12-30
- 탈락 삼성물산 (028260.KS): strategy=추세 {"fast": 8, "rsi_max": 82, "slow": 55, "vol_min": 0.8}, TEST=44.38%, PF=1.74, timing_p=0.210, q80=0.920, repairs=1, embargo=5, data_end=2026-12-30
- 탈락 AMD (AMD): strategy=추세 {"fast": 8, "rsi_max": 76, "slow": 55, "vol_min": 0.65}, TEST=31.92%, PF=1.53, timing_p=0.506, q80=0.920, repairs=0, embargo=5, data_end=2026-12-29
- 탈락 삼성중공업 (010140.KS): strategy=반전 {"bb": 0.18, "rsi": 38}, TEST=30.11%, PF=7.14, timing_p=0.086, q80=0.920, repairs=3, embargo=5, data_end=2026-12-30
- 탈락 Berkshire (BRK-B): strategy=반전 {"bb": 0.25, "rsi": 40}, TEST=23.74%, PF=nan, timing_p=0.012, q80=0.329, repairs=0, embargo=5, data_end=2026-12-29
- 탈락 한국전력 (015760.KS): strategy=AI {"threshold": 0.52}, TEST=26.32%, PF=2.47, timing_p=0.049, q80=0.920, repairs=0, embargo=5, data_end=2026-12-30
- 탈락 기아 (000270.KS): strategy=반전 {"bb": 0.1, "rsi": 35}, TEST=20.45%, PF=5.56, timing_p=0.123, q80=0.920, repairs=2, embargo=5, data_end=2026-12-30
- 탈락 셀트리온 (068270.KS): strategy=반전 {"bb": 0.25, "rsi": 40}, TEST=20.13%, PF=6.45, timing_p=0.185, q80=0.920, repairs=5, embargo=5, data_end=2026-12-30
- 탈락 HLB (028300.KQ): strategy=반전 {"bb": 0.25, "rsi": 40}, TEST=11.35%, PF=nan, timing_p=0.259, q80=0.920, repairs=7, embargo=5, data_end=2026-12-30
- 탈락 Amazon (AMZN): strategy=반전 {"bb": 0.1, "rsi": 35}, TEST=25.19%, PF=nan, timing_p=0.062, q80=0.920, repairs=0, embargo=5, data_end=2026-12-29
