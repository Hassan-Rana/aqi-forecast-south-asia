# Evaluation

Test period: 2025-12-19 → 2026-12-19 (trained only on earlier data)

### 1-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 21.7 | 38.7 | 72% | 25.2 |
| Model without occasion features | 21.6 | 38.7 | 73% | 25.3 |
| Persistence (today's AQI) | 24.3 | 44.2 | 70% | 24.2 |
| 7-day mean | 34.0 | 58.6 | 61% | 39.2 |

Per city (model, MAE): delhi 56.1, dhaka 11.7, karachi 9.1, kolkata 21.4, lahore 15.4, mumbai 16.3

### 2-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 28.5 | 48.2 | 64% | 37.3 |
| Model without occasion features | 28.6 | 48.9 | 64% | 39.1 |
| Persistence (today's AQI) | 35.3 | 61.3 | 60% | 39.8 |
| 7-day mean | 37.2 | 64.0 | 59% | 42.8 |

Per city (model, MAE): delhi 66.3, dhaka 16.1, karachi 11.1, kolkata 34.0, lahore 19.8, mumbai 23.9

### 3-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 30.9 | 52.9 | 62% | 41.6 |
| Model without occasion features | 31.3 | 53.8 | 62% | 43.4 |
| Persistence (today's AQI) | 40.8 | 69.7 | 58% | 48.5 |
| 7-day mean | 39.1 | 67.0 | 57% | 44.3 |

Per city (model, MAE): delhi 75.0, dhaka 17.2, karachi 11.7, kolkata 34.9, lahore 21.1, mumbai 25.8
