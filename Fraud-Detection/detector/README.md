# Detector Module

The `detector` module serves as the real-time inference engine of the Fraud Detection pipeline.

## Overview

This module is responsible for:
- **Consuming Transactions:** Subscribes to and reads live transaction streams from the `fraud.transactions` NATS topic.
- **Fraud Inference:** Evaluates each transaction using a hybrid approach combining static business rules and a dynamically updated Machine Learning model (online learning via River).
- **Publishing Results & Alerts:** 
  - Writes all inference results to the `fraud.results` NATS topic.
  - Generates alerts for transactions identified as fraudulent and pushes them to the `fraud.alerts` topic for further processing and reporting.
- **Latency Tracking:** Calculates and records the latency between the publisher timestamp and the detector timestamp.

## Key Files
- `detector_ronly.py`: The read-only node that performs rule-based and ML model-based fraud detection without modifying the underlying model.
- `detector_stats_upd.py`: A variant of the detector that may include logic for updating statistics and handling specific node tracking requirements.
