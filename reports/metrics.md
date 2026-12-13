# Evaluation

Test period: 2025-12-07 → 2026-12-07 (trained only on earlier data)

### 1-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 22.0 | 38.9 | 73% | 24.2 |
| Model without occasion features | 21.6 | 38.5 | 72% | 24.2 |
| Persistence (today's AQI) | 24.0 | 43.8 | 70% | 24.2 |
| 7-day mean | 34.0 | 58.5 | 62% | 39.2 |

Per city (model, MAE): delhi 56.4, dhaka 11.7, karachi 9.5, kolkata 23.3, lahore 15.3, mumbai 16.0

### 2-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 29.5 | 50.8 | 65% | 40.5 |
| Model without occasion features | 28.8 | 48.8 | 64% | 37.4 |
| Persistence (today's AQI) | 35.4 | 61.3 | 60% | 39.8 |
| 7-day mean | 37.2 | 63.9 | 60% | 42.8 |

Per city (model, MAE): delhi 69.0, dhaka 16.1, karachi 10.8, kolkata 37.5, lahore 20.5, mumbai 23.2

### 3-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 31.5 | 53.3 | 61% | 42.5 |
| Model without occasion features | 31.0 | 52.9 | 62% | 42.6 |
| Persistence (today's AQI) | 41.1 | 69.8 | 57% | 48.5 |
| 7-day mean | 38.9 | 66.7 | 57% | 44.3 |

Per city (model, MAE): delhi 73.2, dhaka 17.3, karachi 11.4, kolkata 39.8, lahore 21.7, mumbai 25.6
