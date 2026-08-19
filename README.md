# Olist E-Commerce SQL Analysis — Findings

**Q1: Top sellers by revenue**
Top seller generated $229,472.63 in total revenue, with the top 10 sellers ranging $150k-$230k.

**Q2: Monthly order trend**
Orders grew from just 4 in Sep 2016 to 2,000+/month by early 2017, showing strong platform growth.

**Q3: Delivery time by state**
Roraima (RR) has the slowest average delivery at ~29 days; likely a remote-region logistics bottleneck worth investigating.



## AI-Augmented Workflow

Learned SQL from scratch for this project, using Claude as a tutor to explain concepts (joins, GROUP BY, subqueries, CASE statements) as each new query required them, and to troubleshoot errors along the way.

Every query was written, executed, and debugged independently in DB Browser for SQLite, with outputs manually checked against the raw data before being accepted. Business interpretations of the results (e.g. the delivery-time vs review-score correlation) were derived from validating the actual returned values.

For example, when queries first failed with "no such table" errors, I identified that DB Browser had imported the CSVs using their original filenames
