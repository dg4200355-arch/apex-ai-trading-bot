# APEX autonomous validation summary

- engine_version: 8.5-frozen-primary
- scan_mode: FULL80
- run_at_utc: 2026-12-29T03:51:28+00:00
- universe: 80
- result_rows: 80
- valid-data normal rejections: 6
- true data/engine errors: 0
- tickers with isolated OHLC repairs: 36
- total repaired OHLC bars: 85
- selection split: 75% boundary with 5-bar purge/embargo
- A-grade passed after global correction: 0
- watch-or-better: 3

## Top candidates

- 탈락 삼성전기 (009150.KS): strategy=돌파 {"lookback": 20, "vol": 0.9}, TEST=268.23%, PF=8.54, timing_p=0.099, q80=0.878, repairs=4, embargo=5, data_end=2026-12-29
- 탈락 Micron (MU): strategy=추세 {"fast": 21, "rsi_max": 76, "slow": 100, "vol_min": 0.65}, TEST=148.28%, PF=2.87, timing_p=0.370, q80=0.961, repairs=0, embargo=5, data_end=2026-12-28
- 탈락 Intel (INTC): strategy=추세 {"fast": 21, "rsi_max": 74, "slow": 200, "vol_min": 0.7}, TEST=135.63%, PF=3.61, timing_p=0.074, q80=0.847, repairs=0, embargo=5, data_end=2026-12-28
- 탈락 LG이노텍 (011070.KS): strategy=돌파 {"lookback": 55, "vol": 1.0}, TEST=137.39%, PF=8.84, timing_p=0.123, q80=0.898, repairs=3, embargo=5, data_end=2026-12-29
- 탈락 한화오션 (042660.KS): strategy=반전 {"bb": 0.18, "rsi": 38}, TEST=72.66%, PF=nan, timing_p=0.012, q80=0.247, repairs=3, embargo=5, data_end=2026-12-29
- 탈락 대한항공 (003490.KS): strategy=반전 {"bb": 0.25, "rsi": 40}, TEST=50.73%, PF=nan, timing_p=0.012, q80=0.247, repairs=2, embargo=5, data_end=2026-12-29
- 탈락 삼성물산 (028260.KS): strategy=추세 {"fast": 8, "rsi_max": 82, "slow": 55, "vol_min": 0.8}, TEST=43.26%, PF=1.72, timing_p=0.185, q80=0.947, repairs=1, embargo=5, data_end=2026-12-29
- 탈락 AMD (AMD): strategy=추세 {"fast": 8, "rsi_max": 76, "slow": 55, "vol_min": 0.65}, TEST=34.02%, PF=1.55, timing_p=0.481, q80=0.988, repairs=0, embargo=5, data_end=2026-12-28
- 탈락 Tesla (TSLA): strategy=반전 {"bb": 0.18, "rsi": 38}, TEST=26.86%, PF=23.58, timing_p=0.025, q80=0.395, repairs=0, embargo=5, data_end=2026-12-28
- 탈락 삼성중공업 (010140.KS): strategy=반전 {"bb": 0.18, "rsi": 38}, TEST=30.11%, PF=7.14, timing_p=0.086, q80=0.864, repairs=3, embargo=5, data_end=2026-12-29
- 탈락 SK하이닉스 (000660.KS): strategy=AI {"threshold": 0.56}, TEST=38.14%, PF=1.77, timing_p=0.407, q80=0.961, repairs=3, embargo=5, data_end=2026-12-29
- 탈락 Berkshire (BRK-B): strategy=반전 {"bb": 0.25, "rsi": 40}, TEST=23.99%, PF=nan, timing_p=0.012, q80=0.247, repairs=0, embargo=5, data_end=2026-12-28
- 탈락 기아 (000270.KS): strategy=반전 {"bb": 0.1, "rsi": 35}, TEST=20.45%, PF=5.56, timing_p=0.123, q80=0.898, repairs=2, embargo=5, data_end=2026-12-29
- 탈락 셀트리온 (068270.KS): strategy=반전 {"bb": 0.25, "rsi": 40}, TEST=20.13%, PF=6.45, timing_p=0.185, q80=0.947, repairs=5, embargo=5, data_end=2026-12-29
- 탈락 HLB (028300.KQ): strategy=반전 {"bb": 0.25, "rsi": 40}, TEST=11.35%, PF=nan, timing_p=0.272, q80=0.947, repairs=7, embargo=5, data_end=2026-12-29
