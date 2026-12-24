# SENTINEL AI – Enterprise Infrastructure Intelligence Platform

**An infrastructure monitoring and incident intelligence MVP built using Databricks, PySpark and Delta Lake.**

## 1. Project Overview

SENTINEL AI is a prototype designed to analyse infrastructure telemetry, detect abnormal system behaviour and identify potential downstream impacts across interconnected infrastructure components.

The platform processes infrastructure events, applies rule-based anomaly detection, analyses component dependencies and generates incident investigation summaries.

The project demonstrates how data engineering and infrastructure intelligence concepts can be combined to support incident investigation and operational visibility.

## 2. Business Problem

Infrastructure environments consist of interconnected servers, databases, applications and storage systems.

When one component experiences degradation, dependent components may also be affected. Identifying unusual behaviour and understanding potential downstream impact can help infrastructure teams investigate incidents more efficiently.

SENTINEL AI addresses this problem through:

- Infrastructure event processing.
- Threshold-based anomaly detection.
- Component dependency analysis.
- Time-based response degradation analysis.
- Incident summaries and investigation reports.
- Infrastructure health visualisations.

## 3. Architecture

```text
Infrastructure Event Simulator
             |
             v
       Python Events
             |
             v
      Databricks / PySpark
             |
             v
     Bronze Delta Layer
             |
             v
      Silver Delta Layer
     (Cleaning and Transformation)
             |
             v
       Gold Delta Layer
      (Aggregated Metrics)
             |
      +------+-------+
      |              |
      v              v
Anomaly Detection  Dependency Analysis
      |              |
      +------+-------+
             |
             v
     Incident Intelligence
             |
             v
  Investigation Reports
             |
             v
     Databricks Dashboard
```

## 4. Technology Stack

| Category | Technologies |
|---|---|
| Cloud/Data Platform | Databricks |
| Programming | Python |
| Data Processing | PySpark, Spark SQL |
| Storage | Delta Lake |
| Data Architecture | Medallion Architecture |
| Orchestration | Databricks Workflows |
| Visualisation | Databricks Dashboards |
| Version Control | Git, GitHub |

## 5. Key Features

### Infrastructure Event Simulation
- Generated 100 synthetic infrastructure events.
- Simulated five components: two Linux servers, a database, an application server and storage.
- Captured CPU, memory, disk latency, response time and status metrics.

### Medallion Data Processing
- **Bronze:** Stored raw infrastructure events.
- **Silver:** Cleaned, deduplicated and transformed event records.
- **Gold:** Generated component-level infrastructure summaries and aggregated metrics.

### Anomaly Detection
Implemented threshold-based detection for:
- CPU usage ≥ 85%.
- Memory usage ≥ 85%.
- Disk latency ≥ 100 ms.
- Response time ≥ 1500 ms.

Events were classified according to the number of detected anomalies.

### Infrastructure Dependency Analysis
Created a dependency map connecting storage, database, application and Linux server components.

Identified potential downstream impacts associated with critical upstream anomalies.

### Time-Based Correlation
Used PySpark window functions and lag operations to compare consecutive response-time observations for each component.

Flagged significant response-time increases of 500 ms or more.

### Incident Intelligence
Generated incident summaries and investigation reports with severity classifications and investigation priorities.

### Controlled Failure Simulation
Developed a separate simulation with phased storage, database and application degradation.

Detected the simulated degradation sequence and validated the expected order of events.

### Workflow Orchestration
Created a Databricks Workflow with four tasks:
1. SENTINEL_AI_MVP
2. SENTINEL_AI_VALIDATION
3. SENTINEL_INCIDENT_REPORT
4. SENTINEL_FAILURE_SIMULATOR

## 6. Project Notebooks

| Notebook | Description |
|---|---|
| `SENTINEL_AI_MVP.ipynb` | Main event processing, anomaly detection, dependency analysis and dashboard datasets |
| `SENTINEL_AI_VALIDATION.ipynb` | Pipeline and validation activities |
| `SENTINEL_INCIDENT_REPORT.ipynb` | Incident investigation report generation |
| `SENTINEL_FAILURE_SIMULATOR.ipynb` | Controlled infrastructure degradation simulation |

## 7. Dashboard

The Databricks dashboard provides visual insights into:

- Infrastructure health status.
- Average CPU and memory usage.
- Disk latency.
- Response time by component.
- Incident severity.
- Total incidents by component.

## 8. Key Learning Outcomes

- Implementing Bronze, Silver and Gold Delta Lake data layers.
- Building PySpark data transformation pipelines.
- Applying rule-based anomaly detection.
- Using window functions for time-based analysis.
- Modelling infrastructure dependencies.
- Generating incident investigation reports.
- Orchestrating notebook workflows in Databricks.
- Building infrastructure monitoring visualisations.

## 9. Project Scope and Limitations

This is a portfolio MVP developed using synthetic infrastructure telemetry in Databricks Free Edition.

Anomaly detection is threshold-based. Dependency analysis identifies potential downstream impact based on configured relationships; it does not establish proven root cause or actual production incidents.

The project demonstrates a foundation for infrastructure incident intelligence and can be extended with real telemetry sources, machine learning and automated incident integrations.

## 10. Author

**Manasi Janardhanan**

GitHub: https://github.com/ManasiAanand

LinkedIn: https://www.linkedin.com/in/manasi-janardhanan-a2172a156/
