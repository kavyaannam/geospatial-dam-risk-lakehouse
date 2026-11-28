# Geospatial Dam Risk Lakehouse

## Problem
Prioritize dam assessments by combining inventory, flood exposure, and vulnerability data across 2,702 Virginia dams.

## Approach
- Built a medallion lakehouse with Databricks on AWS, Amazon S3, Delta Lake, and Unity Catalog.
- Used PySpark and Apache Sedona to integrate geospatial and inventory data.
- Implemented cross-source validation in Lakeflow and a deterministic 0–100 risk score.
- Built an event-driven workflow with EventBridge, Step Functions, Lambda, and Amazon Bedrock to draft inspection summaries for human review.
- Delivered geospatial reporting through Power BI and Databricks Genie.

## Results
Identified 244 high-priority dams, narrowing initial assessment scope by 91%. Presented the project at the STAR-TIDES Annual Conference.
