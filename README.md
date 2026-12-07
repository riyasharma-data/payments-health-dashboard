# Payments Health Dashboard (Power BI)

A Power BI dashboard that shows how healthy digital payments are: which payments fail, why, and how long settlements take.

## The problem
Finance teams often see failed and delayed UPI and card payments only the next day, in manual Excel reports.

## What I built
- A Power BI dashboard on a **public sample dataset of 1.2 million UPI and card transactions**.
- Tracks **success rate**, **failure reasons** and **settlement delay**, by **bank** and by **hour of the day**.
- Data modelled in **SQL (MySQL)**, measures in **DAX**, cleaning in **Power Query**.

## A problem I solved
The report refreshed slowly as the data grew. I set up **incremental refresh**, so only new data loads each time.

## Tools
SQL (MySQL) · Power BI · DAX · Power Query

## About
Built by Riya Sharma, Data Analyst. Part of my portfolio.
