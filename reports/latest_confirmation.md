# APEX frozen stress confirmation

- engine: 8.5-frozen-confirm
- split: 75% boundary with 5-bar purge/embargo
- candidates from primary scan: 6
- confirmed: 5
- processing errors: 0

## Results

- 보류 KT (030200.KS): AI {"threshold": 0.52}, repro_error=0.0187, embargo=5, cost_med=1.86%, neighbor_pos=33%, 10y_pos=25%, reason=1차재현오차, 비용스트레스, 비용PF, 파라미터민감, 파라미터수익, 10년구간안정, 10년중앙수익, 10년MDD
- 확인후보 대한항공 (003490.KS): 반전 {"bb": 0.25, "rsi": 40}, repro_error=0.0000, embargo=5, cost_med=44.68%, neighbor_pos=100%, 10y_pos=50%, reason=-
- 확인후보 Walmart (WMT): 반전 {"bb": 0.25, "rsi": 40}, repro_error=0.0000, embargo=5, cost_med=10.71%, neighbor_pos=100%, 10y_pos=75%, reason=-
- 확인후보 신한지주 (055550.KS): 돌파 {"lookback": 20, "vol": 0.9}, repro_error=0.0000, embargo=5, cost_med=9.89%, neighbor_pos=100%, 10y_pos=75%, reason=-
- 확인후보 Visa (V): 반전 {"bb": 0.25, "rsi": 40}, repro_error=0.0000, embargo=5, cost_med=4.87%, neighbor_pos=80%, 10y_pos=100%, reason=-
- 확인후보 Mastercard (MA): 반전 {"bb": 0.18, "rsi": 38}, repro_error=0.0000, embargo=5, cost_med=3.27%, neighbor_pos=100%, 10y_pos=75%, reason=-
