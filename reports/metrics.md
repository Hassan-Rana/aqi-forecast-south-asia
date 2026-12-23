# Evaluation

Test period: 2025-12-17 → 2026-12-17 (trained only on earlier data)

### 1-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 21.9 | 39.1 | 72% | 25.2 |
| Model without occasion features | 22.0 | 39.0 | 72% | 26.1 |
| Persistence (today's AQI) | 24.2 | 44.0 | 70% | 24.2 |
| 7-day mean | 34.0 | 58.6 | 62% | 39.2 |

Per city (model, MAE): delhi 56.1, dhaka 11.8, karachi 9.3, kolkata 22.6, lahore 15.4, mumbai 15.9

### 2-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 28.8 | 49.1 | 65% | 38.2 |
| Model without occasion features | 29.0 | 50.1 | 64% | 39.7 |
| Persistence (today's AQI) | 35.2 | 61.2 | 60% | 39.8 |
| 7-day mean | 37.2 | 64.0 | 60% | 42.8 |

Per city (model, MAE): delhi 68.7, dhaka 16.3, karachi 10.9, kolkata 33.4, lahore 19.5, mumbai 24.0

### 3-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 31.2 | 52.4 | 61% | 41.9 |
| Model without occasion features | 30.8 | 51.6 | 61% | 41.5 |
| Persistence (today's AQI) | 40.9 | 69.7 | 57% | 48.5 |
| 7-day mean | 39.1 | 67.0 | 57% | 44.3 |

Per city (model, MAE): delhi 74.1, dhaka 17.3, karachi 11.4, kolkata 38.0, lahore 21.4, mumbai 25.1
