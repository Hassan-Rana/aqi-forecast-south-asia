# Evaluation

Test period: 2025-12-05 → 2026-12-05 (trained only on earlier data)

### 1-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 21.6 | 38.2 | 73% | 25.0 |
| Model without occasion features | 21.5 | 38.5 | 73% | 25.1 |
| Persistence (today's AQI) | 24.0 | 43.6 | 70% | 24.2 |
| 7-day mean | 33.7 | 58.2 | 62% | 39.2 |

Per city (model, MAE): delhi 55.3, dhaka 11.8, karachi 9.6, kolkata 22.3, lahore 14.8, mumbai 15.7

### 2-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 29.1 | 49.6 | 65% | 38.8 |
| Model without occasion features | 28.7 | 49.3 | 64% | 38.1 |
| Persistence (today's AQI) | 35.3 | 61.1 | 60% | 39.8 |
| 7-day mean | 36.8 | 63.4 | 60% | 42.8 |

Per city (model, MAE): delhi 68.1, dhaka 15.4, karachi 11.4, kolkata 35.0, lahore 20.3, mumbai 24.2

### 3-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 32.1 | 53.4 | 60% | 44.7 |
| Model without occasion features | 31.1 | 52.5 | 62% | 43.7 |
| Persistence (today's AQI) | 41.0 | 69.6 | 57% | 48.5 |
| 7-day mean | 38.5 | 66.2 | 58% | 44.3 |

Per city (model, MAE): delhi 74.4, dhaka 16.8, karachi 12.1, kolkata 40.7, lahore 22.8, mumbai 25.6
