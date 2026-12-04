# Evaluation

Test period: 2025-11-28 → 2026-11-28 (trained only on earlier data)

### 1-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 21.7 | 39.0 | 72% | 26.4 |
| Model without occasion features | 21.6 | 38.7 | 73% | 26.8 |
| Persistence (today's AQI) | 23.9 | 43.4 | 70% | 24.2 |
| 7-day mean | 33.3 | 57.9 | 62% | 39.2 |

Per city (model, MAE): delhi 56.0, dhaka 11.7, karachi 9.4, kolkata 23.1, lahore 14.7, mumbai 15.5

### 2-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 28.9 | 50.2 | 65% | 40.0 |
| Model without occasion features | 28.2 | 48.1 | 64% | 37.5 |
| Persistence (today's AQI) | 34.9 | 60.5 | 61% | 39.8 |
| 7-day mean | 36.3 | 63.0 | 60% | 42.8 |

Per city (model, MAE): delhi 69.3, dhaka 15.2, karachi 11.4, kolkata 34.9, lahore 19.4, mumbai 23.5

### 3-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 31.7 | 53.8 | 60% | 42.5 |
| Model without occasion features | 30.4 | 50.8 | 62% | 41.6 |
| Persistence (today's AQI) | 40.3 | 68.7 | 58% | 48.5 |
| 7-day mean | 37.9 | 65.7 | 58% | 44.3 |

Per city (model, MAE): delhi 76.5, dhaka 17.1, karachi 12.1, kolkata 38.3, lahore 20.7, mumbai 25.2
