# Evaluation

Test period: 2025-12-16 → 2026-12-16 (trained only on earlier data)

### 1-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 21.7 | 38.4 | 72% | 23.9 |
| Model without occasion features | 21.9 | 38.9 | 72% | 24.9 |
| Persistence (today's AQI) | 24.1 | 44.0 | 70% | 24.2 |
| 7-day mean | 34.0 | 58.6 | 62% | 39.2 |

Per city (model, MAE): delhi 55.3, dhaka 11.9, karachi 9.4, kolkata 22.4, lahore 15.4, mumbai 15.9

### 2-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 28.6 | 48.4 | 64% | 37.6 |
| Model without occasion features | 28.9 | 49.4 | 64% | 39.5 |
| Persistence (today's AQI) | 35.2 | 61.2 | 60% | 39.8 |
| 7-day mean | 37.2 | 64.0 | 60% | 42.8 |

Per city (model, MAE): delhi 66.1, dhaka 16.1, karachi 11.0, kolkata 33.9, lahore 20.6, mumbai 24.0

### 3-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 30.9 | 51.6 | 61% | 41.6 |
| Model without occasion features | 30.9 | 52.1 | 62% | 43.1 |
| Persistence (today's AQI) | 40.9 | 69.6 | 57% | 48.5 |
| 7-day mean | 39.0 | 66.9 | 57% | 44.3 |

Per city (model, MAE): delhi 72.0, dhaka 16.7, karachi 11.5, kolkata 38.5, lahore 21.4, mumbai 25.4
