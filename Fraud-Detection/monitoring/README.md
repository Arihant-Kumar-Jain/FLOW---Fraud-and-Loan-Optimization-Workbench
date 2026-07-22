# Monitoring Module

The `monitoring` module provides observability, alerting, and dashboarding capabilities for the entire Fraud Detection pipeline.

## Overview

The system uses industry-standard tools to track latency, throughput, fraud rates, and system health in real-time:
- **Prometheus:** Configured to scrape custom metrics exposed by the microservices (Detector, Feedback, Report, Publisher). It tracks pipeline latency, model updates, fraud detection rates, and processing times.
- **Grafana:** Visualizes the metrics collected by Prometheus, providing operational dashboards to monitor system health and detect anomalies at a glance.

## Key Files & Directories
- `grafana/`: Contains Grafana provisioning configuration and pre-built dashboard JSONs for visual monitoring.
- `prometheus.yml`: Standard Prometheus configuration defining scrape intervals, jobs, and targets across the local deployment.
- `prometheus-docker.yml`: Prometheus configuration tailored for Docker-based deployments, resolving service names within the Docker network.
