# Evaluation

Test period: 2025-12-09 → 2026-12-09 (trained only on earlier data)

### 1-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 22.0 | 39.0 | 72% | 24.7 |
| Model without occasion features | 21.6 | 38.5 | 72% | 24.0 |
| Persistence (today's AQI) | 24.0 | 43.8 | 70% | 24.2 |
| 7-day mean | 34.2 | 58.9 | 62% | 39.2 |

Per city (model, MAE): delhi 55.1, dhaka 12.3, karachi 9.3, kolkata 23.8, lahore 15.6, mumbai 16.2

### 2-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 29.4 | 50.0 | 64% | 37.9 |
| Model without occasion features | 28.6 | 48.3 | 65% | 36.5 |
| Persistence (today's AQI) | 35.5 | 61.5 | 60% | 39.8 |
| 7-day mean | 37.4 | 64.3 | 59% | 42.8 |

Per city (model, MAE): delhi 69.6, dhaka 16.3, karachi 11.1, kolkata 35.5, lahore 20.6, mumbai 23.2

### 3-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 32.4 | 55.2 | 61% | 44.9 |
| Model without occasion features | 31.5 | 54.1 | 62% | 44.9 |
| Persistence (today's AQI) | 41.3 | 70.2 | 57% | 48.5 |
| 7-day mean | 39.2 | 67.2 | 57% | 44.3 |

Per city (model, MAE): delhi 78.2, dhaka 17.6, karachi 11.9, kolkata 38.6, lahore 22.0, mumbai 26.3
