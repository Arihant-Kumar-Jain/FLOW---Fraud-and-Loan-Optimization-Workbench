# Report Module

The `report` module handles downstream actions, alerting, and compliance reporting when fraudulent activity is detected.

## Overview

When the Detector flags a transaction as fraudulent, the Report module takes over to provide actionable intelligence:
- **Alert Subscription:** Listens to the `fraud.alerts` NATS topic for any flagged transactions.
- **Investigation Reporting:** Decodes fraud indicators triggered by the model or rules and generates comprehensive, bank-grade PDF investigation reports.
- **Risk Assessment:** Provides detailed risk assessment breakdowns and suggests investigation protocols for security analysts.
- **Pattern Tracking:** Tracks unique fraud patterns and exports structured data to the `fraud.reports` topic or external sinks.

## Key Files
- `pathway_nats_report.py`: The core reporting engine that ingests alerts via Pathway, calculates risk profiles, matches triggered rules, and orchestrates the creation of final investigation reports.
