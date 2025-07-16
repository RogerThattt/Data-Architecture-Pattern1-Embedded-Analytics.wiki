<img width="2827" height="1078" alt="image" src="https://github.com/user-attachments/assets/5a0fb29f-1d63-442b-9a4a-eacd9c9df9dc" />
1. The application makes requests via an API or web tier,
depending on whether API management is required to
enforce an SLA.
2. An OLTP (SQL or NoSQL) database supports the
transaction workloads of the app.
3. Snowflake Hybrid Tables natively support operational
and lightweight transactional workloads within
Snowflake, without the need for another external
OLTP database.
4. Snowflake ingests historical transaction data via ETL
infrastructure to support analytical workloads. Thirdparty
partners like FiveTran, Matillion, dbt and HVR
provide data integration and native connectivity to
Snowflake.
5. Snowflake stores all historical data and supports
queries by the application and by business intelligence
(BI) tools. Virtual warehouses isolate workloads
and autoscale compute resources to deliver high
performance queries and unlimited concurrency.
6. Embedded BI tools or open-source charting libraries
support analytics from within the application. Custom
applications can also be built directly on Snowflake
with Streamlit in Snowflake or embedded BI tools.