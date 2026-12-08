# Evaluation

Test period: 2025-12-02 → 2026-12-02 (trained only on earlier data)

### 1-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 21.5 | 38.2 | 73% | 24.6 |
| Model without occasion features | 21.6 | 38.3 | 73% | 24.3 |
| Persistence (today's AQI) | 23.9 | 43.4 | 70% | 24.2 |
| 7-day mean | 33.4 | 57.7 | 62% | 39.2 |

Per city (model, MAE): delhi 53.9, dhaka 11.6, karachi 9.5, kolkata 23.7, lahore 15.2, mumbai 15.4

### 2-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 29.7 | 50.7 | 63% | 38.9 |
| Model without occasion features | 28.3 | 48.2 | 65% | 35.9 |
| Persistence (today's AQI) | 35.0 | 60.7 | 61% | 39.8 |
| 7-day mean | 36.4 | 63.0 | 60% | 42.8 |

Per city (model, MAE): delhi 69.9, dhaka 15.8, karachi 11.6, kolkata 36.3, lahore 20.6, mumbai 23.8

### 3-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 31.9 | 54.0 | 61% | 45.6 |
| Model without occasion features | 30.7 | 51.4 | 62% | 42.2 |
| Persistence (today's AQI) | 40.5 | 69.0 | 58% | 48.5 |
| 7-day mean | 38.2 | 65.9 | 58% | 44.3 |

Per city (model, MAE): delhi 74.0, dhaka 16.9, karachi 11.3, kolkata 41.9, lahore 21.4, mumbai 26.0
