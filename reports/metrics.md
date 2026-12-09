# Evaluation

Test period: 2025-12-03 → 2026-12-03 (trained only on earlier data)

### 1-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 22.0 | 39.4 | 72% | 26.2 |
| Model without occasion features | 21.8 | 38.9 | 73% | 26.0 |
| Persistence (today's AQI) | 23.9 | 43.6 | 70% | 24.2 |
| 7-day mean | 33.5 | 57.9 | 62% | 39.2 |

Per city (model, MAE): delhi 56.3, dhaka 11.5, karachi 9.4, kolkata 23.8, lahore 15.3, mumbai 15.9

### 2-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 29.1 | 50.0 | 65% | 38.8 |
| Model without occasion features | 28.5 | 49.0 | 64% | 37.6 |
| Persistence (today's AQI) | 35.1 | 60.9 | 61% | 39.8 |
| 7-day mean | 36.5 | 63.1 | 60% | 42.8 |

Per city (model, MAE): delhi 68.0, dhaka 15.3, karachi 11.1, kolkata 36.8, lahore 20.0, mumbai 23.4

### 3-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 31.7 | 53.8 | 61% | 44.2 |
| Model without occasion features | 31.2 | 52.7 | 61% | 43.5 |
| Persistence (today's AQI) | 40.6 | 69.2 | 58% | 48.5 |
| 7-day mean | 38.3 | 65.9 | 58% | 44.3 |

Per city (model, MAE): delhi 74.6, dhaka 17.1, karachi 11.7, kolkata 39.6, lahore 22.1, mumbai 25.3
