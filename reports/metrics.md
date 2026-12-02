# Evaluation

Test period: 2025-11-26 → 2026-11-26 (trained only on earlier data)

### 1-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 21.8 | 38.3 | 73% | 25.5 |
| Model without occasion features | 21.7 | 38.4 | 74% | 24.2 |
| Persistence (today's AQI) | 23.9 | 43.4 | 70% | 24.2 |
| 7-day mean | 33.3 | 57.8 | 62% | 39.2 |

Per city (model, MAE): delhi 56.3, dhaka 11.8, karachi 9.5, kolkata 22.9, lahore 15.1, mumbai 15.2

### 2-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 28.3 | 48.6 | 65% | 38.5 |
| Model without occasion features | 28.0 | 48.2 | 66% | 38.9 |
| Persistence (today's AQI) | 34.9 | 60.6 | 61% | 39.8 |
| 7-day mean | 36.3 | 63.1 | 60% | 42.8 |

Per city (model, MAE): delhi 67.6, dhaka 14.6, karachi 11.2, kolkata 35.5, lahore 18.9, mumbai 22.1

### 3-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 31.7 | 53.4 | 61% | 45.7 |
| Model without occasion features | 30.3 | 50.6 | 62% | 41.8 |
| Persistence (today's AQI) | 40.3 | 68.6 | 58% | 48.5 |
| 7-day mean | 38.0 | 65.9 | 58% | 44.3 |

Per city (model, MAE): delhi 74.7, dhaka 17.0, karachi 12.2, kolkata 40.0, lahore 21.1, mumbai 25.0
