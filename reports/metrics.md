# Evaluation

Test period: 2025-12-14 → 2026-12-14 (trained only on earlier data)

### 1-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 22.3 | 39.9 | 72% | 25.0 |
| Model without occasion features | 22.1 | 39.7 | 73% | 25.1 |
| Persistence (today's AQI) | 24.2 | 44.1 | 70% | 24.2 |
| 7-day mean | 34.1 | 58.6 | 61% | 39.2 |

Per city (model, MAE): delhi 57.0, dhaka 11.9, karachi 9.6, kolkata 23.4, lahore 15.3, mumbai 16.3

### 2-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 29.0 | 49.4 | 65% | 37.3 |
| Model without occasion features | 28.4 | 48.1 | 64% | 35.5 |
| Persistence (today's AQI) | 35.3 | 61.3 | 60% | 39.8 |
| 7-day mean | 37.2 | 63.9 | 59% | 42.8 |

Per city (model, MAE): delhi 67.3, dhaka 16.4, karachi 11.2, kolkata 35.3, lahore 20.0, mumbai 23.6

### 3-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 31.6 | 54.1 | 61% | 45.9 |
| Model without occasion features | 31.0 | 52.9 | 62% | 44.6 |
| Persistence (today's AQI) | 40.9 | 69.6 | 58% | 48.5 |
| 7-day mean | 39.0 | 66.9 | 57% | 44.3 |

Per city (model, MAE): delhi 75.9, dhaka 17.6, karachi 11.8, kolkata 37.8, lahore 21.6, mumbai 24.8
