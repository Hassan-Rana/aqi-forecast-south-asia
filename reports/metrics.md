# Evaluation

Test period: 2025-12-27 → 2026-12-27 (trained only on earlier data)

### 1-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 22.1 | 39.3 | 71% | 25.6 |
| Model without occasion features | 22.2 | 39.4 | 72% | 27.1 |
| Persistence (today's AQI) | 24.3 | 44.3 | 69% | 24.2 |
| 7-day mean | 34.2 | 58.8 | 61% | 39.2 |

Per city (model, MAE): delhi 56.3, dhaka 12.0, karachi 9.3, kolkata 22.2, lahore 16.3, mumbai 16.2

### 2-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 28.8 | 48.8 | 64% | 38.7 |
| Model without occasion features | 28.4 | 48.7 | 64% | 37.6 |
| Persistence (today's AQI) | 35.5 | 61.5 | 60% | 39.8 |
| 7-day mean | 37.4 | 64.3 | 59% | 42.8 |

Per city (model, MAE): delhi 67.9, dhaka 15.7, karachi 10.7, kolkata 33.6, lahore 21.1, mumbai 23.9

### 3-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 31.5 | 53.4 | 61% | 44.9 |
| Model without occasion features | 30.4 | 51.0 | 62% | 41.2 |
| Persistence (today's AQI) | 40.9 | 69.8 | 58% | 48.5 |
| 7-day mean | 39.3 | 67.4 | 57% | 44.3 |

Per city (model, MAE): delhi 73.2, dhaka 17.2, karachi 11.5, kolkata 39.5, lahore 21.9, mumbai 25.7
