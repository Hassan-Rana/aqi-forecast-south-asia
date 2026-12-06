# Evaluation

Test period: 2025-11-30 → 2026-11-30 (trained only on earlier data)

### 1-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 22.0 | 39.0 | 73% | 26.6 |
| Model without occasion features | 21.9 | 39.0 | 72% | 27.4 |
| Persistence (today's AQI) | 23.8 | 43.5 | 70% | 24.2 |
| 7-day mean | 33.3 | 57.7 | 62% | 39.2 |

Per city (model, MAE): delhi 56.1, dhaka 11.7, karachi 9.4, kolkata 23.7, lahore 14.9, mumbai 16.0

### 2-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 28.6 | 49.2 | 64% | 37.4 |
| Model without occasion features | 28.3 | 48.6 | 65% | 37.6 |
| Persistence (today's AQI) | 34.9 | 60.7 | 61% | 39.8 |
| 7-day mean | 36.3 | 62.9 | 60% | 42.8 |

Per city (model, MAE): delhi 67.6, dhaka 15.3, karachi 11.2, kolkata 35.5, lahore 19.5, mumbai 22.5

### 3-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 32.1 | 54.7 | 61% | 45.0 |
| Model without occasion features | 31.3 | 53.4 | 62% | 44.7 |
| Persistence (today's AQI) | 40.5 | 68.9 | 58% | 48.5 |
| 7-day mean | 38.0 | 65.7 | 58% | 44.3 |

Per city (model, MAE): delhi 77.0, dhaka 17.0, karachi 11.6, kolkata 40.2, lahore 21.3, mumbai 25.3
