# Evaluation

Test period: 2025-12-04 → 2026-12-04 (trained only on earlier data)

### 1-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 21.9 | 38.5 | 73% | 24.9 |
| Model without occasion features | 21.7 | 38.7 | 73% | 24.7 |
| Persistence (today's AQI) | 24.0 | 43.6 | 70% | 24.2 |
| 7-day mean | 33.6 | 58.0 | 62% | 39.2 |

Per city (model, MAE): delhi 54.5, dhaka 11.7, karachi 9.7, kolkata 23.8, lahore 15.2, mumbai 16.4

### 2-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 28.9 | 49.1 | 64% | 39.1 |
| Model without occasion features | 28.3 | 48.2 | 65% | 37.3 |
| Persistence (today's AQI) | 35.2 | 61.1 | 60% | 39.8 |
| 7-day mean | 36.7 | 63.3 | 60% | 42.8 |

Per city (model, MAE): delhi 68.3, dhaka 15.6, karachi 11.4, kolkata 34.5, lahore 20.5, mumbai 22.9

### 3-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 32.4 | 55.7 | 61% | 45.5 |
| Model without occasion features | 31.4 | 53.9 | 62% | 44.0 |
| Persistence (today's AQI) | 40.8 | 69.5 | 58% | 48.5 |
| 7-day mean | 38.4 | 66.0 | 58% | 44.3 |

Per city (model, MAE): delhi 77.9, dhaka 17.2, karachi 11.5, kolkata 41.6, lahore 21.5, mumbai 24.9
