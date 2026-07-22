# Publisher Module

The `publisher` module simulates real-world transaction streams by publishing data to the system's event bus (NATS).

## Overview

To test and run the fraud detection pipeline, this module feeds data into the system at a configurable Transactions Per Second (TPS) rate. It mimics a production environment where payment gateways or point-of-sale systems continuously stream transactions.
- **Transaction Publishing:** Streams anonymized/mocked CSV transaction data into the `fraud.transactions` topic.
- **Latency Tracking Setup:** Injects Unix timestamps (`publish_timestamp_ms`) into the data stream so downstream components can accurately calculate pipeline latency.
- **Feedback Publishing:** Simulates post-transaction feedback (e.g., chargebacks or manual reviews) by publishing to the `fraud.feedback` topic.

## Key Files
- `pub_common.py`: Shared utilities and configurations for publishers, setting up NATS connections and generic publishing logic.
- `pub_det.py`: The detector stream publisher. It continuously publishes transaction records *without* the `is_fraud` label to `fraud.transactions` for the inference engine to evaluate.
- `pub_feed.py`: The feedback stream publisher. It publishes records *with* ground truth labels to `fraud.feedback` for the online machine learning model to learn from.
