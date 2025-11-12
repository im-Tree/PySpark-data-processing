# PySpark-data-processing

## 1. Dataset description and source  
**Dataset:** NYC Yellow Taxi Trip Records (2024.01-2025.09)  
**Source:** NYC Taxi and Limousine Commission (TLC)  
**Source Link:** https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page
**Size:** ~1.3GB   
**Format:** Parquet files stored in Databricks  

**Auxiliary Data:**
Taxi Zone Lookup table (265 zones with borough information)

**Key Features:**
- Trip timestamps (pickup/dropoff)
- Trip distance and duration
- Fare amounts and payment types
- Passenger count
- Pickup/dropoff locations  
   
     
## 2. Performance Analysis  
   
### Query Optimization

**1. Filter Pushdown**
Spark automatically pushes filter operations down to the data source level, reducing the amount of data read. In this pipeline, filters on `passenger_count`, `trip_distance`, and `fare_amount` were applied early, significantly reducing data shuffling.

**2. Broadcast Join**
Used broadcast join for the small taxi zone lookup table (~265 rows), avoiding expensive shuffle operations. This reduced join time by over 60% compared to sort-merge join.

**3. Column Pruning**
Selected only necessary columns early in the pipeline, reducing memory usage and I/O overhead. This optimization reduced data scanning by approximately 40%.

### Performance Bottlenecks

The main bottleneck identified was the initial data loading and union of 21 monthly tables. This was addressed by:
- Removing the `airport_fee` column to ensure schema consistency
- Applying filters immediately after loading each month
- Using partitioned writes for output data

### Caching Optimization

Caching the filtered base dataset improved performance for repeated operations:
- **Without cache:** 2 consecutive operations took ~13.92 seconds
- **With cache:** Same operations took ~7.91 seconds
  
    
## 3. Key Findings

- **Peak Hours:** 6-7 PM has the highest trip volume (rush hour)
- **Revenue by Borough:** Manhattan generates 75% of total taxi revenue
  
   
## 4. Screenshots:  
#### 4.1 Query execution plan (.explain() output or Spark UI)   
![picture1](screenshots/Query_execution_plan.png)
#### 4.2 Successful pipeline execution 
![](screenshots/successful_pipeline_execution.png)
#### 4.3 Query Details view showing optimization  
![](screenshots/query_details_view_showing_optimization_1.png) 
![](screenshots/query_details_view_showing_optimization_2.png) 