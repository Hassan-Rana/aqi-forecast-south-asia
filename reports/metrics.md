# Evaluation

Test period: 2025-12-25 → 2026-12-25 (trained only on earlier data)

### 1-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 22.2 | 39.8 | 73% | 25.0 |
| Model without occasion features | 22.2 | 39.7 | 72% | 25.0 |
| Persistence (today's AQI) | 24.3 | 44.3 | 70% | 24.2 |
| 7-day mean | 34.1 | 58.7 | 61% | 39.2 |

Per city (model, MAE): delhi 58.3, dhaka 11.8, karachi 9.2, kolkata 21.1, lahore 16.1, mumbai 16.5

### 2-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 28.6 | 49.3 | 65% | 38.3 |
| Model without occasion features | 28.4 | 48.9 | 65% | 36.8 |
| Persistence (today's AQI) | 35.4 | 61.3 | 60% | 39.8 |
| 7-day mean | 37.3 | 64.2 | 60% | 42.8 |

Per city (model, MAE): delhi 68.7, dhaka 15.5, karachi 10.6, kolkata 32.7, lahore 20.5, mumbai 23.6

### 3-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 31.1 | 53.4 | 62% | 45.9 |
| Model without occasion features | 31.3 | 53.6 | 62% | 45.4 |
| Persistence (today's AQI) | 40.9 | 69.7 | 58% | 48.5 |
| 7-day mean | 39.3 | 67.3 | 57% | 44.3 |

Per city (model, MAE): delhi 75.0, dhaka 17.3, karachi 11.5, kolkata 35.9, lahore 21.6, mumbai 25.5
