# Evaluation

Test period: 2025-11-24 → 2026-11-24 (trained only on earlier data)

### 1-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 22.0 | 39.7 | 73% | 27.1 |
| Model without occasion features | 22.0 | 39.5 | 72% | 27.8 |
| Persistence (today's AQI) | 23.8 | 43.2 | 70% | 24.2 |
| 7-day mean | 33.1 | 57.5 | 62% | 39.2 |

Per city (model, MAE): delhi 58.0, dhaka 11.6, karachi 9.4, kolkata 22.6, lahore 14.6, mumbai 15.4

### 2-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 29.2 | 49.7 | 64% | 39.9 |
| Model without occasion features | 28.4 | 48.3 | 65% | 37.3 |
| Persistence (today's AQI) | 34.7 | 60.1 | 61% | 39.8 |
| 7-day mean | 36.2 | 62.8 | 60% | 42.8 |

Per city (model, MAE): delhi 70.3, dhaka 15.5, karachi 11.4, kolkata 35.9, lahore 19.7, mumbai 22.2

### 3-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 31.9 | 55.5 | 61% | 44.4 |
| Model without occasion features | 30.4 | 51.7 | 62% | 41.8 |
| Persistence (today's AQI) | 40.0 | 68.1 | 58% | 48.5 |
| 7-day mean | 38.0 | 65.8 | 58% | 44.3 |

Per city (model, MAE): delhi 77.4, dhaka 17.0, karachi 11.7, kolkata 40.0, lahore 20.8, mumbai 24.7
