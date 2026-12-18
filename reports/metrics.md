# Evaluation

Test period: 2025-12-12 → 2026-12-12 (trained only on earlier data)

### 1-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 21.9 | 39.3 | 73% | 26.3 |
| Model without occasion features | 21.9 | 39.3 | 73% | 26.4 |
| Persistence (today's AQI) | 24.2 | 44.1 | 70% | 24.2 |
| 7-day mean | 34.2 | 58.9 | 61% | 39.2 |

Per city (model, MAE): delhi 57.2, dhaka 12.0, karachi 9.5, kolkata 21.7, lahore 15.0, mumbai 15.8

### 2-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 29.2 | 50.7 | 65% | 41.8 |
| Model without occasion features | 28.6 | 49.9 | 65% | 38.3 |
| Persistence (today's AQI) | 35.4 | 61.4 | 60% | 39.8 |
| 7-day mean | 37.3 | 64.2 | 59% | 42.8 |

Per city (model, MAE): delhi 71.3, dhaka 16.0, karachi 11.3, kolkata 33.0, lahore 19.9, mumbai 23.4

### 3-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 31.5 | 53.6 | 62% | 43.7 |
| Model without occasion features | 31.0 | 52.4 | 62% | 42.4 |
| Persistence (today's AQI) | 41.0 | 69.7 | 58% | 48.5 |
| 7-day mean | 39.0 | 66.9 | 57% | 44.3 |

Per city (model, MAE): delhi 75.3, dhaka 17.4, karachi 11.5, kolkata 38.3, lahore 21.2, mumbai 25.4
