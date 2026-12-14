# 水稻生育期模型 Rice Phenology Model（示意）

Single-file, zero-dependency zh-Hant web app modelling Taiwan two-crop rice phenology.

## Features
- Growing-degree-days with a trapezoidal temperature response (base Tb adjustable, optimum 30°C, ceiling 42°C)
- Photoperiod (day length from latitude + solar declination) delaying pre-heading development for short-day rice
- Regions （嘉南/彰化/桃園/花東）, first/second crop, early/medium/late cultivar types, transplant date
- Climate scenarios +0…+3°C with heading-date shift table
- Temperature-function calibration: grid search over Tb and heading thermal-time scale against illustrative synthetic observations (RMSE)
- Canvas thermal-time accumulation chart with stage thresholds

## Disclaimer
示意模型，非官方農情預報。All parameters, daily temperatures and "observations" are synthetic illustrative values; not an official agricultural forecast or cultivation advice.
