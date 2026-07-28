# Business Answers

Candidate name:Manoj M P
Date:28-07-2026

---

## Q1. Which region has the worst on-time delivery performance, and what's actually driving it?

Answer:From my analysis, the Central region has the highest delivery delay rate. The dashboard also shows that some carriers perform worse than others, which suggests that carrier performance is one of the main reasons for the delays. Monitoring these carriers regularly can help improve delivery performance.

How you checked it (query/method):I grouped the shipment data by region, calculated the delay percentage using Python, and verified the results using Power BI charts.

---

## Q2. Is there a relationship between freight cost and distance? Which carrier(s) deviate, and by how much?

Answer:Yes, freight cost generally increases as the shipment distance increases. However, CARR_07 stands out because it has a much higher freight cost than the other carriers, even when compared with similar shipment distances. This carrier should be reviewed for pricing or operational reasons.

How you checked it (query/method):I used correlation analysis in Python and verified the relationship with the scatter plot and treemap in the Power BI dashboard.

---

## Q3. Which customer(s) are experiencing the most delivery delays? Carrier-driven, region-driven, or something else?

Answer:The customers with higher shipment volumes naturally experienced more delays. From the analysis, it appears that delays are mainly influenced by the carrier and the region, rather than by any specific customer. Improving carrier performance would reduce delays for most customers.

How you checked it (query/method):I analyzed shipment counts by customer and compared them with delayed shipments by carrier and region using Python and Power BI.

---

## Q4. What data quality issues did you find, and how did you handle them?

Answer:The dataset contained duplicate records and missing values in some date columns. I removed duplicate rows, formatted the date columns correctly, and kept missing delivery dates for in-transit shipments because those deliveries were still pending. I also created an is_delayed column to simplify the delay analysis.

---

## Q5. If you could track exactly one metric weekly to catch delivery problems early, what would it be and why?

Answer:I would track the On-Time Delivery Rate every week. It is a simple and effective KPI that quickly shows whether delivery performance is improving or getting worse. If the rate drops, the operations team can identify the affected carriers or regions and take action early.

---

## Anything else you'd flag if this were a real dataset at FreightFox?
I would closely monitor CARR_07 because it has the highest freight cost among all carriers. I would also focus on the Central region, where delays are higher than in other regions. A weekly dashboard with these KPIs would help identify issues early and improve decision-making.

