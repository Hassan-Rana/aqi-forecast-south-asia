# Evaluation

Test period: 2025-12-13 → 2026-12-13 (trained only on earlier data)

### 1-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 22.0 | 38.3 | 72% | 23.7 |
| Model without occasion features | 21.9 | 38.8 | 73% | 25.0 |
| Persistence (today's AQI) | 24.2 | 44.1 | 70% | 24.2 |
| 7-day mean | 34.2 | 58.8 | 61% | 39.2 |

Per city (model, MAE): delhi 56.1, dhaka 12.0, karachi 9.8, kolkata 22.6, lahore 15.1, mumbai 16.5

### 2-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 28.8 | 49.3 | 65% | 40.0 |
| Model without occasion features | 28.3 | 48.7 | 66% | 39.2 |
| Persistence (today's AQI) | 35.4 | 61.4 | 60% | 39.8 |
| 7-day mean | 37.2 | 64.0 | 59% | 42.8 |

Per city (model, MAE): delhi 68.4, dhaka 15.7, karachi 11.0, kolkata 33.5, lahore 20.5, mumbai 23.8

### 3-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 30.3 | 51.6 | 62% | 42.8 |
| Model without occasion features | 30.7 | 52.8 | 62% | 43.5 |
| Persistence (today's AQI) | 40.9 | 69.6 | 58% | 48.5 |
| 7-day mean | 39.0 | 66.8 | 57% | 44.3 |

Per city (model, MAE): delhi 71.4, dhaka 17.5, karachi 11.3, kolkata 36.1, lahore 20.6, mumbai 25.0
