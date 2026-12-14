# Evaluation

Test period: 2025-12-08 → 2026-12-08 (trained only on earlier data)

### 1-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 21.4 | 38.1 | 73% | 25.0 |
| Model without occasion features | 21.3 | 37.7 | 73% | 24.7 |
| Persistence (today's AQI) | 24.1 | 43.8 | 70% | 24.2 |
| 7-day mean | 34.1 | 58.7 | 62% | 39.2 |

Per city (model, MAE): delhi 54.2, dhaka 11.8, karachi 9.3, kolkata 22.5, lahore 14.9, mumbai 15.9

### 2-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 29.0 | 49.3 | 65% | 37.3 |
| Model without occasion features | 28.5 | 48.8 | 65% | 36.2 |
| Persistence (today's AQI) | 35.4 | 61.5 | 61% | 39.8 |
| 7-day mean | 37.3 | 64.1 | 59% | 42.8 |

Per city (model, MAE): delhi 67.8, dhaka 16.0, karachi 11.0, kolkata 35.3, lahore 20.5, mumbai 23.2

### 3-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 31.5 | 52.8 | 61% | 42.4 |
| Model without occasion features | 30.8 | 52.0 | 62% | 42.4 |
| Persistence (today's AQI) | 41.2 | 70.0 | 57% | 48.5 |
| 7-day mean | 39.1 | 66.9 | 57% | 44.3 |

Per city (model, MAE): delhi 72.5, dhaka 17.9, karachi 11.7, kolkata 40.3, lahore 21.9, mumbai 24.5
