# Geospatial Dam Risk Lakehouse

## Introduction

The Geospatial Dam Risk Lakehouse helps assessment teams decide **which of 2,702 Virginia dams to review first**. It brings together three kinds of information that are more useful when viewed together: dam inventory records identify each dam, flood exposure data describes the flooding it may be exposed to, and vulnerability data helps characterize how susceptible it may be to those conditions.

I built a Databricks lakehouse on AWS to combine and validate these sources. I used PySpark and Apache Sedona to join dam locations with geospatial flood data, and Databricks Lakeflow to check the resulting records across sources. A rule-based scoring model assigned each dam a **risk score from 0 to 100** using consistent criteria, giving assessment teams a way to compare dams and prioritize follow-up.

The project identified **244 high-priority dams**, narrowing the initial assessment scope by **91%**. Reviewers could explore the results through a Power BI map and ask questions about the governed data through Databricks Genie. An Amazon Bedrock workflow also drafted inspection summaries for human review, helping reviewers understand the available evidence before deciding what to assess next.

## Table of Contents

- [Features and workflow](#features-and-workflow)
- [Technologies used](#technologies-used)
- [Results](#results)
- [Repository contents](#repository-contents)

## Features and workflow
- Built a medallion lakehouse with Databricks on AWS, Amazon S3, Delta Lake, and Unity Catalog.
- Used PySpark and Apache Sedona to integrate geospatial and inventory data.
- Implemented cross-source validation in Lakeflow and a deterministic 0–100 risk score.
- Built an event-driven workflow with EventBridge, Step Functions, Lambda, and Amazon Bedrock to draft inspection summaries for human review.
- Delivered geospatial reporting through Power BI and Databricks Genie.

## Technologies used

Databricks, PySpark, Apache Sedona, Delta Lake, Unity Catalog, Lakeflow, Amazon S3, EventBridge, Step Functions, Lambda, Amazon Bedrock, Power BI, Databricks Genie.

## Results
Identified 244 high-priority dams, narrowing initial assessment scope by 91%. Presented the project at the STAR-TIDES Annual Conference.

## Repository contents

This repository currently contains the project write-up. Source code, datasets, and setup instructions have yet to be added.
