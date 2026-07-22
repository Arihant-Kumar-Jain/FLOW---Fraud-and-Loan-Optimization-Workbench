# Shared Module

The `shared` module contains common utilities, schemas, and configurations that are used across all microservices in the Fraud Detection pipeline.

## Overview

Centralizing shared logic ensures consistency and reduces code duplication across the distributed system (Detector, Publisher, Feedback, Report).

## Key Components

- **Schemas (`schema.py`):** Defines the strict data schemas (e.g., `TransactionSchema`, `FeedBackSchema`) expected by Pathway for data processing and validation.
- **Metrics (`metrics.py`):** Provides a centralized Prometheus metrics registry to standardise latency, TPS, and fraud alert tracking across all nodes.
- **Model Storage (`model_store.py`):** Handles loading, saving, and serializing the River ML models used for real-time inference and online learning.
- **Rules Engine (`rules_loader.py` & `fraud_rules.json`):** Loads and parses the static business rules (JSON format) that complement the ML model (e.g., blocking high-risk countries or impossibly fast travel).
- **State Management (`redis_stats_store.py`, `redis_stats_store_metrics.py`, `stats_store.py`):** Provides an interface to Redis to store global state, track transaction counts, user statistics, and synchronise model weight updates between the feedback and detector nodes.
