# Evaluation

Test period: 2025-11-29 → 2026-11-29 (trained only on earlier data)

### 1-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 21.6 | 38.1 | 73% | 25.1 |
| Model without occasion features | 21.6 | 38.1 | 73% | 25.6 |
| Persistence (today's AQI) | 23.8 | 43.4 | 70% | 24.2 |
| 7-day mean | 33.3 | 57.7 | 62% | 39.2 |

Per city (model, MAE): delhi 54.3, dhaka 11.7, karachi 9.4, kolkata 23.1, lahore 15.3, mumbai 15.6

### 2-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 28.5 | 48.3 | 64% | 37.8 |
| Model without occasion features | 27.9 | 47.4 | 65% | 36.4 |
| Persistence (today's AQI) | 34.9 | 60.6 | 61% | 39.8 |
| 7-day mean | 36.3 | 62.9 | 60% | 42.8 |

Per city (model, MAE): delhi 66.4, dhaka 15.0, karachi 11.0, kolkata 36.1, lahore 19.5, mumbai 22.9

### 3-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 31.7 | 53.9 | 61% | 45.2 |
| Model without occasion features | 30.8 | 51.8 | 62% | 46.3 |
| Persistence (today's AQI) | 40.4 | 68.8 | 58% | 48.5 |
| 7-day mean | 38.0 | 65.7 | 58% | 44.3 |

Per city (model, MAE): delhi 75.6, dhaka 16.6, karachi 12.1, kolkata 40.5, lahore 20.5, mumbai 25.1
