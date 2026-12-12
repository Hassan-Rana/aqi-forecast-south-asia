# Evaluation

Test period: 2025-12-06 → 2026-12-06 (trained only on earlier data)

### 1-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 21.6 | 38.6 | 73% | 25.0 |
| Model without occasion features | 21.5 | 37.8 | 73% | 24.8 |
| Persistence (today's AQI) | 24.0 | 43.6 | 70% | 24.2 |
| 7-day mean | 33.8 | 58.3 | 62% | 39.2 |

Per city (model, MAE): delhi 54.7, dhaka 11.9, karachi 9.5, kolkata 22.6, lahore 15.0, mumbai 15.8

### 2-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 29.6 | 50.9 | 64% | 38.9 |
| Model without occasion features | 28.6 | 48.7 | 65% | 38.4 |
| Persistence (today's AQI) | 35.3 | 61.1 | 61% | 39.8 |
| 7-day mean | 36.9 | 63.6 | 60% | 42.8 |

Per city (model, MAE): delhi 70.6, dhaka 15.9, karachi 10.8, kolkata 37.2, lahore 20.4, mumbai 22.6

### 3-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 31.6 | 52.6 | 61% | 42.6 |
| Model without occasion features | 30.6 | 50.9 | 62% | 41.8 |
| Persistence (today's AQI) | 41.0 | 69.7 | 57% | 48.5 |
| 7-day mean | 38.6 | 66.4 | 58% | 44.3 |

Per city (model, MAE): delhi 72.9, dhaka 16.9, karachi 11.8, kolkata 40.3, lahore 22.2, mumbai 25.4
