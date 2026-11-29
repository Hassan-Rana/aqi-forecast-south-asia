# Evaluation

Test period: 2025-11-23 → 2026-11-23 (trained only on earlier data)

### 1-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 21.4 | 38.1 | 72% | 26.5 |
| Model without occasion features | 21.6 | 38.6 | 73% | 26.3 |
| Persistence (today's AQI) | 23.7 | 43.1 | 70% | 24.2 |
| 7-day mean | 33.1 | 57.5 | 62% | 39.2 |

Per city (model, MAE): delhi 55.3, dhaka 11.6, karachi 9.3, kolkata 21.8, lahore 14.7, mumbai 15.7

### 2-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 28.8 | 49.6 | 65% | 40.0 |
| Model without occasion features | 28.5 | 49.3 | 65% | 39.9 |
| Persistence (today's AQI) | 34.6 | 60.0 | 61% | 39.8 |
| 7-day mean | 36.2 | 62.8 | 60% | 42.8 |

Per city (model, MAE): delhi 68.7, dhaka 15.1, karachi 11.1, kolkata 36.1, lahore 19.3, mumbai 22.5

### 3-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 30.8 | 51.4 | 61% | 41.5 |
| Model without occasion features | 30.1 | 50.7 | 63% | 40.9 |
| Persistence (today's AQI) | 39.9 | 68.0 | 58% | 48.5 |
| 7-day mean | 37.9 | 65.7 | 58% | 44.3 |

Per city (model, MAE): delhi 72.8, dhaka 16.7, karachi 11.8, kolkata 37.4, lahore 20.7, mumbai 25.1
