# Evaluation

Test period: 2025-12-20 → 2026-12-20 (trained only on earlier data)

### 1-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 22.2 | 39.7 | 73% | 27.7 |
| Model without occasion features | 22.0 | 38.9 | 74% | 26.2 |
| Persistence (today's AQI) | 24.3 | 44.2 | 70% | 24.2 |
| 7-day mean | 34.1 | 58.7 | 61% | 39.2 |

Per city (model, MAE): delhi 57.9, dhaka 11.5, karachi 9.1, kolkata 22.0, lahore 15.7, mumbai 16.8

### 2-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 29.2 | 49.6 | 65% | 39.3 |
| Model without occasion features | 29.3 | 50.3 | 64% | 40.7 |
| Persistence (today's AQI) | 35.3 | 61.4 | 60% | 39.8 |
| 7-day mean | 37.3 | 64.1 | 59% | 42.8 |

Per city (model, MAE): delhi 69.3, dhaka 15.9, karachi 11.4, kolkata 33.5, lahore 20.5, mumbai 24.5

### 3-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 30.6 | 51.7 | 62% | 41.9 |
| Model without occasion features | 30.5 | 51.7 | 62% | 42.5 |
| Persistence (today's AQI) | 40.8 | 69.6 | 58% | 48.5 |
| 7-day mean | 39.2 | 67.1 | 57% | 44.3 |

Per city (model, MAE): delhi 72.2, dhaka 17.4, karachi 11.7, kolkata 36.8, lahore 20.4, mumbai 25.3
