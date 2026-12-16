# APEX autonomous validation summary

- engine_version: 8.5-frozen-primary
- scan_mode: FULL80
- run_at_utc: 2026-12-16T09:33:59+00:00
- universe: 80
- result_rows: 80
- valid-data normal rejections: 7
- true data/engine errors: 0
- tickers with isolated OHLC repairs: 36
- total repaired OHLC bars: 85
- selection split: 75% boundary with 5-bar purge/embargo
- A-grade passed after global correction: 0
- watch-or-better: 6

## Top candidates

- 탈락 삼성전기 (009150.KS): strategy=돌파 {"lookback": 20, "vol": 0.9}, TEST=291.16%, PF=8.71, timing_p=0.074, q80=0.988, repairs=4, embargo=5, data_end=2026-12-16
- 탈락 Micron (MU): strategy=추세 {"fast": 21, "rsi_max": 76, "slow": 100, "vol_min": 0.65}, TEST=172.73%, PF=3.03, timing_p=0.272, q80=0.988, repairs=0, embargo=5, data_end=2026-12-14
- 탈락 SK하이닉스 (000660.KS): strategy=추세 {"fast": 21, "rsi_max": 74, "slow": 200, "vol_min": 0.7}, TEST=107.13%, PF=2.06, timing_p=0.383, q80=0.988, repairs=3, embargo=5, data_end=2026-12-16
- 탈락 AMD (AMD): strategy=추세 {"fast": 8, "rsi_max": 76, "slow": 55, "vol_min": 0.65}, TEST=77.59%, PF=1.98, timing_p=0.210, q80=0.988, repairs=0, embargo=5, data_end=2026-12-14
- 탈락 한화오션 (042660.KS): strategy=반전 {"bb": 0.18, "rsi": 38}, TEST=72.66%, PF=nan, timing_p=0.012, q80=0.658, repairs=3, embargo=5, data_end=2026-12-16
- 탈락 삼성물산 (028260.KS): strategy=추세 {"fast": 8, "rsi_max": 82, "slow": 55, "vol_min": 0.8}, TEST=56.29%, PF=1.83, timing_p=0.160, q80=0.988, repairs=1, embargo=5, data_end=2026-12-16
- B 대한항공 (003490.KS): strategy=반전 {"bb": 0.25, "rsi": 40}, TEST=46.42%, PF=18.81, timing_p=0.025, q80=0.658, repairs=2, embargo=5, data_end=2026-12-16
- 탈락 삼성SDI (006400.KS): strategy=추세 {"fast": 8, "rsi_max": 82, "slow": 55, "vol_min": 0.8}, TEST=68.91%, PF=1.78, timing_p=0.173, q80=0.988, repairs=2, embargo=5, data_end=2026-12-16
- 탈락 Caterpillar (CAT): strategy=돌파 {"lookback": 20, "vol": 0.9}, TEST=21.49%, PF=2.30, timing_p=0.198, q80=0.988, repairs=0, embargo=5, data_end=2026-12-14
- 탈락 삼성중공업 (010140.KS): strategy=추세 {"fast": 21, "rsi_max": 74, "slow": 200, "vol_min": 0.7}, TEST=25.12%, PF=1.68, timing_p=0.099, q80=0.988, repairs=3, embargo=5, data_end=2026-12-16
- 탈락 셀트리온 (068270.KS): strategy=반전 {"bb": 0.25, "rsi": 40}, TEST=20.13%, PF=6.45, timing_p=0.198, q80=0.988, repairs=5, embargo=5, data_end=2026-12-16
- 탈락 기아 (000270.KS): strategy=반전 {"bb": 0.1, "rsi": 35}, TEST=20.45%, PF=5.56, timing_p=0.148, q80=0.988, repairs=2, embargo=5, data_end=2026-12-16
- 탈락 Amazon (AMZN): strategy=반전 {"bb": 0.1, "rsi": 35}, TEST=25.19%, PF=nan, timing_p=0.049, q80=0.988, repairs=0, embargo=5, data_end=2026-12-14
- 탈락 Berkshire (BRK-B): strategy=반전 {"bb": 0.25, "rsi": 40}, TEST=18.71%, PF=nan, timing_p=0.025, q80=0.658, repairs=0, embargo=5, data_end=2026-12-14
- B Walmart (WMT): strategy=반전 {"bb": 0.25, "rsi": 40}, TEST=12.05%, PF=3.15, timing_p=0.259, q80=0.988, repairs=0, embargo=5, data_end=2026-12-14
