# Quiet Ward 2.0: Architecture & Benchmark Deck

Three slides exported from the project's Figma deck (5 Dec 2026). Every number maps to a row in [`CLAIMS.md`](../CLAIMS.md).

## 1. Architecture: isolated QNX processes and fail-open safety
![Architecture: isolated QNX 8.0 processes and fail-open safety](assets/architecture-failopen.png)

## 2. Benchmark: PhysioNet/CinC 2015 held-out set (n = 227) and its honest limit
![Benchmark on 227 held-out ICU alarms, with the Kill Rule disclosure](assets/comparison-matrix.png)

## 3. Verification: QNX 8.0 target soak, fault injection and demo replay
![QNX 8.0 target soak, fault injection and demo replay matrix](assets/qnx8-verification.png)

Research demo, not a medical device. `rules/alarm_rules.json` is `pending_signoff`.
