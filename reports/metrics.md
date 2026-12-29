# Evaluation

Test period: 2025-12-23 → 2026-12-23 (trained only on earlier data)

### 1-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 21.7 | 38.9 | 73% | 24.6 |
| Model without occasion features | 22.1 | 39.9 | 72% | 25.5 |
| Persistence (today's AQI) | 24.2 | 44.2 | 70% | 24.2 |
| 7-day mean | 34.2 | 58.8 | 61% | 39.2 |

Per city (model, MAE): delhi 56.5, dhaka 11.7, karachi 9.4, kolkata 20.8, lahore 15.1, mumbai 16.4

### 2-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 28.9 | 48.8 | 65% | 37.6 |
| Model without occasion features | 28.7 | 49.0 | 65% | 37.3 |
| Persistence (today's AQI) | 35.3 | 61.2 | 60% | 39.8 |
| 7-day mean | 37.3 | 64.1 | 60% | 42.8 |

Per city (model, MAE): delhi 67.7, dhaka 16.0, karachi 11.0, kolkata 34.4, lahore 20.3, mumbai 23.7

### 3-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 30.7 | 51.6 | 62% | 41.9 |
| Model without occasion features | 30.8 | 52.2 | 62% | 41.2 |
| Persistence (today's AQI) | 40.9 | 69.7 | 58% | 48.5 |
| 7-day mean | 39.2 | 67.2 | 57% | 44.3 |

Per city (model, MAE): delhi 72.9, dhaka 17.0, karachi 11.9, kolkata 35.7, lahore 21.0, mumbai 25.7
