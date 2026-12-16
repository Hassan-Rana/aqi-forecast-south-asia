# Evaluation

Test period: 2025-12-10 → 2026-12-10 (trained only on earlier data)

### 1-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 21.8 | 38.9 | 73% | 25.1 |
| Model without occasion features | 21.9 | 39.2 | 73% | 25.5 |
| Persistence (today's AQI) | 24.1 | 43.8 | 70% | 24.2 |
| 7-day mean | 34.3 | 59.0 | 61% | 39.2 |

Per city (model, MAE): delhi 55.3, dhaka 11.7, karachi 9.5, kolkata 23.7, lahore 15.2, mumbai 15.6

### 2-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 29.1 | 49.6 | 64% | 38.4 |
| Model without occasion features | 28.4 | 48.6 | 65% | 36.3 |
| Persistence (today's AQI) | 35.4 | 61.4 | 60% | 39.8 |
| 7-day mean | 37.5 | 64.4 | 59% | 42.8 |

Per city (model, MAE): delhi 68.1, dhaka 15.9, karachi 11.2, kolkata 35.6, lahore 20.5, mumbai 23.1

### 3-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 32.1 | 54.9 | 60% | 42.5 |
| Model without occasion features | 31.2 | 53.1 | 62% | 45.4 |
| Persistence (today's AQI) | 41.2 | 70.0 | 57% | 48.5 |
| 7-day mean | 39.3 | 67.2 | 57% | 44.3 |

Per city (model, MAE): delhi 77.0, dhaka 17.2, karachi 11.3, kolkata 39.8, lahore 21.3, mumbai 26.3
