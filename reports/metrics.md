# Evaluation

Test period: 2025-11-25 → 2026-11-25 (trained only on earlier data)

### 1-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 21.6 | 38.3 | 73% | 25.5 |
| Model without occasion features | 21.6 | 38.6 | 73% | 26.4 |
| Persistence (today's AQI) | 23.9 | 43.4 | 70% | 24.2 |
| 7-day mean | 33.2 | 57.6 | 62% | 39.2 |

Per city (model, MAE): delhi 55.6, dhaka 11.7, karachi 9.5, kolkata 22.8, lahore 14.8, mumbai 15.4

### 2-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 28.7 | 49.5 | 65% | 38.4 |
| Model without occasion features | 28.4 | 48.9 | 65% | 38.4 |
| Persistence (today's AQI) | 34.8 | 60.4 | 61% | 39.8 |
| 7-day mean | 36.2 | 62.9 | 60% | 42.8 |

Per city (model, MAE): delhi 69.5, dhaka 15.3, karachi 11.1, kolkata 35.1, lahore 18.9, mumbai 22.5

### 3-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 31.0 | 52.1 | 62% | 42.5 |
| Model without occasion features | 30.1 | 50.9 | 63% | 41.9 |
| Persistence (today's AQI) | 40.1 | 68.3 | 58% | 48.5 |
| 7-day mean | 38.0 | 65.8 | 58% | 44.3 |

Per city (model, MAE): delhi 73.4, dhaka 16.9, karachi 11.9, kolkata 39.4, lahore 20.3, mumbai 24.1
