# Evaluation

Test period: 2025-12-11 → 2026-12-11 (trained only on earlier data)

### 1-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 21.7 | 38.8 | 73% | 25.9 |
| Model without occasion features | 21.8 | 38.6 | 73% | 25.0 |
| Persistence (today's AQI) | 24.1 | 43.9 | 70% | 24.2 |
| 7-day mean | 34.3 | 59.0 | 61% | 39.2 |

Per city (model, MAE): delhi 56.2, dhaka 11.9, karachi 9.2, kolkata 22.4, lahore 15.2, mumbai 15.3

### 2-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 29.1 | 50.0 | 64% | 41.5 |
| Model without occasion features | 28.7 | 49.6 | 65% | 39.4 |
| Persistence (today's AQI) | 35.4 | 61.4 | 60% | 39.8 |
| 7-day mean | 37.4 | 64.3 | 59% | 42.8 |

Per city (model, MAE): delhi 69.2, dhaka 16.1, karachi 11.0, kolkata 34.4, lahore 19.9, mumbai 24.0

### 3-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 31.9 | 53.9 | 60% | 43.1 |
| Model without occasion features | 31.1 | 52.5 | 61% | 43.3 |
| Persistence (today's AQI) | 41.1 | 69.9 | 57% | 48.5 |
| 7-day mean | 39.2 | 67.1 | 57% | 44.3 |

Per city (model, MAE): delhi 75.1, dhaka 17.5, karachi 11.8, kolkata 39.4, lahore 22.1, mumbai 25.6
