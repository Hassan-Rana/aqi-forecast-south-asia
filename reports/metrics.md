# Evaluation

Test period: 2025-12-26 → 2026-12-26 (trained only on earlier data)

### 1-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 21.9 | 39.1 | 73% | 24.7 |
| Model without occasion features | 21.7 | 38.6 | 73% | 24.8 |
| Persistence (today's AQI) | 24.2 | 44.2 | 70% | 24.2 |
| 7-day mean | 34.2 | 58.8 | 61% | 39.2 |

Per city (model, MAE): delhi 56.8, dhaka 11.5, karachi 9.0, kolkata 22.0, lahore 15.8, mumbai 16.2

### 2-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 28.6 | 48.5 | 65% | 40.3 |
| Model without occasion features | 28.1 | 47.6 | 66% | 36.0 |
| Persistence (today's AQI) | 35.4 | 61.5 | 60% | 39.8 |
| 7-day mean | 37.4 | 64.3 | 59% | 42.8 |

Per city (model, MAE): delhi 65.8, dhaka 16.0, karachi 10.8, kolkata 34.5, lahore 20.2, mumbai 24.4

### 3-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 31.1 | 52.8 | 62% | 42.5 |
| Model without occasion features | 30.4 | 51.2 | 62% | 39.5 |
| Persistence (today's AQI) | 40.9 | 69.7 | 58% | 48.5 |
| 7-day mean | 39.3 | 67.3 | 57% | 44.3 |

Per city (model, MAE): delhi 74.2, dhaka 17.1, karachi 11.6, kolkata 35.7, lahore 22.2, mumbai 25.6
