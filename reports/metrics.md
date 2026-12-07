# Evaluation

Test period: 2025-12-01 → 2026-12-01 (trained only on earlier data)

### 1-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 21.7 | 38.7 | 73% | 25.3 |
| Model without occasion features | 21.7 | 38.7 | 72% | 26.0 |
| Persistence (today's AQI) | 23.8 | 43.4 | 70% | 24.2 |
| 7-day mean | 33.4 | 57.8 | 62% | 39.2 |

Per city (model, MAE): delhi 55.0, dhaka 11.5, karachi 9.5, kolkata 23.1, lahore 14.9, mumbai 15.8

### 2-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 29.4 | 50.3 | 65% | 38.4 |
| Model without occasion features | 28.8 | 49.2 | 65% | 37.3 |
| Persistence (today's AQI) | 34.9 | 60.6 | 61% | 39.8 |
| 7-day mean | 36.4 | 63.0 | 60% | 42.8 |

Per city (model, MAE): delhi 69.0, dhaka 15.5, karachi 11.3, kolkata 37.8, lahore 19.2, mumbai 23.3

### 3-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 31.8 | 52.9 | 61% | 42.3 |
| Model without occasion features | 30.8 | 51.7 | 63% | 42.4 |
| Persistence (today's AQI) | 40.5 | 68.9 | 58% | 48.5 |
| 7-day mean | 38.1 | 65.8 | 58% | 44.3 |

Per city (model, MAE): delhi 71.6, dhaka 17.2, karachi 11.7, kolkata 43.0, lahore 21.5, mumbai 25.7
