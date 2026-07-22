# Feedback Module

The `feedback` module is responsible for managing the continuous learning loop of the fraud detection system.

## Overview

In an adaptive fraud detection system, it's crucial to learn from verified outcomes. This module acts as the feedback loop:
- **Alert Processing:** Subscribes to the `fraud.alerts` NATS topic to track and analyze flagged transactions.
- **Model Performance Tracking:** Monitors how well the deployed ML model is performing and records training samples.
- **Online Learning:** Employs the `river` ML library to facilitate online training, updating the model weights dynamically based on true positive and false positive feedback.
- **Feedback Writing:** Publishes structured feedback and ground truth data back into the `fraud.feedback` topic to trigger subsequent model updates across nodes.

## Key Files
- `feedback_writer.py`: Main node that processes alerts, tracks model performance, calculates weight deltas, and updates the shared model store.
- `negative_collector.py`: Collects negative samples (non-fraudulent transactions) to ensure the model maintains a balanced learning context and avoids bias.
