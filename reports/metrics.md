# Evaluation

Test period: 2025-12-22 → 2026-12-22 (trained only on earlier data)

### 1-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 22.1 | 39.2 | 72% | 24.4 |
| Model without occasion features | 21.9 | 39.1 | 73% | 24.4 |
| Persistence (today's AQI) | 24.3 | 44.2 | 70% | 24.2 |
| 7-day mean | 34.1 | 58.8 | 61% | 39.2 |

Per city (model, MAE): delhi 57.5, dhaka 11.7, karachi 9.7, kolkata 21.9, lahore 15.4, mumbai 16.3

### 2-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 28.7 | 48.8 | 65% | 39.6 |
| Model without occasion features | 28.7 | 48.9 | 65% | 36.7 |
| Persistence (today's AQI) | 35.4 | 61.5 | 60% | 39.8 |
| 7-day mean | 37.4 | 64.2 | 59% | 42.8 |

Per city (model, MAE): delhi 68.2, dhaka 15.8, karachi 10.9, kolkata 34.0, lahore 19.6, mumbai 23.9

### 3-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 31.0 | 52.3 | 61% | 42.0 |
| Model without occasion features | 31.2 | 53.1 | 62% | 44.1 |
| Persistence (today's AQI) | 40.8 | 69.7 | 58% | 48.5 |
| 7-day mean | 39.1 | 67.1 | 57% | 44.3 |

Per city (model, MAE): delhi 72.3, dhaka 17.2, karachi 11.8, kolkata 37.4, lahore 21.8, mumbai 25.6
