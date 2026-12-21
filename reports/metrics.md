# Evaluation

Test period: 2025-12-15 → 2026-12-15 (trained only on earlier data)

### 1-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 22.0 | 39.2 | 72% | 25.2 |
| Model without occasion features | 22.1 | 39.5 | 73% | 26.0 |
| Persistence (today's AQI) | 24.2 | 44.0 | 70% | 24.2 |
| 7-day mean | 34.0 | 58.5 | 62% | 39.2 |

Per city (model, MAE): delhi 56.6, dhaka 11.7, karachi 9.3, kolkata 23.5, lahore 15.0, mumbai 15.8

### 2-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 29.1 | 50.0 | 65% | 38.0 |
| Model without occasion features | 28.8 | 49.5 | 65% | 37.4 |
| Persistence (today's AQI) | 35.2 | 61.1 | 60% | 39.8 |
| 7-day mean | 37.1 | 63.9 | 60% | 42.8 |

Per city (model, MAE): delhi 69.7, dhaka 15.9, karachi 11.0, kolkata 34.2, lahore 19.9, mumbai 23.8

### 3-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 31.5 | 52.3 | 61% | 40.2 |
| Model without occasion features | 31.1 | 51.7 | 61% | 41.2 |
| Persistence (today's AQI) | 40.7 | 69.4 | 58% | 48.5 |
| 7-day mean | 39.0 | 66.8 | 57% | 44.3 |

Per city (model, MAE): delhi 73.7, dhaka 17.6, karachi 11.2, kolkata 38.9, lahore 21.8, mumbai 25.8
