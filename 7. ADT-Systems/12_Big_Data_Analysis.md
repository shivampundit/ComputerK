# [Back to Index](README.md)

# 📦 BIG DATA ANALYSIS — Comprehensive Revision Notes

**Target Exam:** Assistant Director (Systems) — Income Tax Department  
**Level:** Graduate/Advanced | **Negative Marking:** −1/3  
**Format:** Theory → Tables → Diagrams → Section MCQs with Explanations

---

## 📚 TABLE OF CONTENTS
1. Big Data Fundamentals & 5Vs
2. Hadoop Ecosystem
3. MapReduce Programming Model
4. Apache Spark
5. NoSQL Databases
6. Big Data Storage & File Systems
7. Stream Processing
8. Big Data Tools & Cloud Platforms

---

# 📊 MODULE 1: BIG DATA FUNDAMENTALS & 5Vs

## 1.1 What is Big Data?
- Data that is too large, fast, or complex for traditional database systems to handle.
- Coined by Doug Laney (Gartner) with 3Vs → expanded to 5Vs.

## 1.2 The 5Vs of Big Data

| V | Description | Challenge |
|---|-------------|-----------|
| **Volume** | Enormous amount of data (PB, ZB scale) | Storage and processing |
| **Velocity** | Speed of data generation and processing | Real-time requirements |
| **Variety** | Structured, semi-structured, unstructured | Integration and parsing |
| **Veracity** | Accuracy and trustworthiness of data | Quality control |
| **Value** | Business value extracted from data | ROI from analysis |

*(Some frameworks add 2 more: Variability and Visualization)*

## 1.3 Data Types in Big Data

| Type | Description | Examples |
|------|-------------|---------|
| **Structured** | Fixed schema; tables/rows | RDBMS, spreadsheets |
| **Semi-structured** | Flexible schema; tags/keys | JSON, XML, CSV |
| **Unstructured** | No predefined schema | Text, images, video, audio |

- ~80–90% of enterprise data is **unstructured**.

## 1.4 Big Data Sources

| Source | Example |
|--------|---------|
| Social Media | Facebook posts, Twitter feeds |
| Machine/Sensor Data | IoT, SCADA, server logs |
| Transactional Data | E-commerce, banking |
| Web/Clickstream | User behavior on websites |
| Healthcare | EHR, genomics data |
| Government | Tax records, census, satellite data |

---

### MCQs — Section 1

## Q1. Which V of Big Data refers to the trustworthiness and accuracy of the data?
A. Volume  
B. Velocity  
C. Variety  
D. Veracity

> **Correct Option: D**
> **Explanation:** Veracity refers to data quality, accuracy, and trustworthiness — uncertain or noisy data reduces analytical value.

## Q2. Approximately what percentage of enterprise data is unstructured?
A. 20–30%  
B. 40–50%  
C. 60–70%  
D. 80–90%

> **Correct Option: D**
> **Explanation:** Industry estimates suggest 80–90% of organizational data is unstructured (emails, social media, videos, images, logs).

---

# 🐘 MODULE 2: HADOOP ECOSYSTEM

## 2.1 What is Hadoop?
- **Hadoop:** Open-source framework for distributed storage and processing of large datasets.
- **Origin:** Based on Google's GFS (Google File System) and MapReduce papers (2003–2004).
- **Core Components:**

| Component | Purpose |
|-----------|---------|
| **HDFS** | Hadoop Distributed File System — storage |
| **MapReduce** | Batch processing framework |
| **YARN** | Yet Another Resource Negotiator — resource management |
| **Common** | Shared utilities and libraries |

## 2.2 HDFS Architecture
```
                    ┌──────────────┐
                    │  NameNode    │ ← Metadata (file names, block locations)
                    │  (Master)    │
                    └──────────────┘
                    /    |    |    \
            ┌──────┐ ┌──────┐ ┌──────┐ ...
            │DataNode│ │DataNode│ │DataNode│  ← Actual data blocks (128MB default)
            └──────┘ └──────┘ └──────┘
```

- **NameNode:** Stores metadata (directory tree, file-to-block mapping). Single point of failure — mitigated by Secondary NameNode / HA NameNode.
- **DataNode:** Stores actual data blocks; sends heartbeats to NameNode.
- **Block Size:** Default 128 MB (tunable).
- **Replication Factor:** Default 3 copies on different nodes (for fault tolerance).

## 2.3 Hadoop Ecosystem Components

| Tool | Purpose |
|------|---------|
| **Hive** | SQL-like queries (HQL) on HDFS data |
| **Pig** | Dataflow scripting language (Pig Latin) |
| **HBase** | NoSQL database on HDFS; real-time access |
| **Sqoop** | Transfer data between RDBMS and Hadoop |
| **Flume** | Ingest log/event data into HDFS |
| **Kafka** | Distributed message queue / event streaming |
| **Zookeeper** | Distributed coordination service |
| **Oozie** | Workflow scheduler for Hadoop jobs |
| **Mahout** | Machine learning on Hadoop |
| **Spark** | In-memory fast processing engine |

---

### MCQs — Section 2

## Q3. In HDFS, the NameNode stores:
A. Actual data blocks  
B. Metadata about files and block locations  
C. User authentication information  
D. Query execution plans

> **Correct Option: B**
> **Explanation:** NameNode maintains filesystem metadata: directory tree, file-to-block mapping, and DataNode block locations. DataNodes store actual data.

## Q4. Default replication factor in HDFS is:
A. 1  
B. 2  
C. 3  
D. 5

> **Correct Option: C**
> **Explanation:** HDFS replicates each block 3 times across different DataNodes by default for fault tolerance.

---

# 🔄 MODULE 3: MAPREDUCE PROGRAMMING MODEL

## 3.1 MapReduce Concept
- **Divide and conquer** for batch processing on distributed data.
- **Phases:**

```
Input Data
    ↓ Split into chunks
Map Phase: (key1, value1) → list(key2, value2)
    ↓ Shuffle & Sort (intermediate key-value pairs sorted by key)
Reduce Phase: (key2, list(value2)) → list(key3, value3)
    ↓
Output Data
```

## 3.2 Word Count Example (Classic MapReduce)
```
Input: "Hello World Hello"

Map Output:
(Hello, 1), (World, 1), (Hello, 1)

After Shuffle/Sort:
(Hello, [1, 1]), (World, [1])

Reduce Output:
(Hello, 2), (World, 1)
```

## 3.3 MapReduce Components

| Component | Role |
|-----------|------|
| **JobTracker / ResourceManager (YARN)** | Master: schedules and monitors jobs |
| **TaskTracker / NodeManager (YARN)** | Worker: executes Map/Reduce tasks |
| **Mapper** | User-defined function: processes input splits |
| **Reducer** | User-defined function: aggregates mapper output |
| **Combiner** | Mini-reducer on mapper output (local aggregation) |
| **Partitioner** | Routes intermediate keys to appropriate reducer |

## 3.4 MapReduce Limitations
- Disk I/O for every MapReduce step (slow for iterative algorithms).
- Not suitable for real-time/streaming data.
- Complex multi-step workflows are cumbersome.
- → Led to development of **Apache Spark**.

---

### MCQs — Section 3

## Q5. In MapReduce, the Combiner is used to:
A. Split input data into blocks  
B. Perform local aggregation to reduce data sent to reducers  
C. Sort the final output  
D. Authenticate job submissions

> **Correct Option: B**
> **Explanation:** Combiner = local/mini-reducer that aggregates mapper output on the same node before network transfer, reducing shuffle data volume.

---

# ⚡ MODULE 4: APACHE SPARK

## 4.1 Spark Overview
- **Spark:** In-memory distributed data processing engine; up to **100× faster** than Hadoop MapReduce for in-memory ops, **10× faster** on disk.
- **Key advantage:** Keeps intermediate data in RAM instead of writing to HDFS.

## 4.2 Core Concepts

| Concept | Description |
|---------|-------------|
| **RDD (Resilient Distributed Dataset)** | Immutable, fault-tolerant, distributed collection — fundamental abstraction |
| **DataFrame** | RDD with named columns; optimized by Catalyst optimizer |
| **Dataset** | Type-safe DataFrame (Scala/Java) |
| **Spark SQL** | SQL queries on DataFrames |
| **Lazy Evaluation** | Transformations not executed until action is called |

## 4.3 RDD Operations

| Type | Examples | When Executed |
|------|---------|---------------|
| **Transformations** | map, filter, flatMap, groupByKey, reduceByKey | Lazily (builds DAG) |
| **Actions** | collect, count, save, reduce, take | Triggers execution |

## 4.4 Spark Ecosystem

| Component | Purpose |
|-----------|---------|
| **Spark Core** | Base; RDD, scheduling, memory management |
| **Spark SQL** | SQL + DataFrames |
| **Spark Streaming / Structured Streaming** | Real-time stream processing |
| **MLlib** | Machine learning library |
| **GraphX** | Graph processing |
| **SparkR** | R language integration |

## 4.5 Spark vs MapReduce

| Feature | MapReduce | Spark |
|---------|-----------|-------|
| Processing | Disk-based | In-memory |
| Speed | Slow | Up to 100× faster |
| Iterative algorithms | Poor | Excellent (ML, graphs) |
| Real-time | ❌ | ✅ (Streaming) |
| Ease of use | Verbose Java | Concise Python/Scala |
| Fault tolerance | Disk replication | RDD lineage |

---

### MCQs — Section 4

## Q6. Apache Spark is faster than Hadoop MapReduce primarily because:
A. It uses more CPU cores  
B. It processes data in-memory instead of reading/writing to disk each step  
C. It has a better programming model  
D. It supports Python programming

> **Correct Option: B**
> **Explanation:** Spark keeps intermediate data in RAM across processing steps, avoiding slow HDFS disk I/O between Map and Reduce phases.

## Q7. In Spark, a Transformation is:
A. An action that immediately executes the computation  
B. A lazy operation that builds the computation DAG  
C. A way to write data to HDFS  
D. A partitioning strategy

> **Correct Option: B**
> **Explanation:** Spark transformations (map, filter, etc.) are lazy — they just define the computation DAG. Actual execution only happens when an Action (collect, count, save) is called.

---

# 🗃️ MODULE 5: NOSQL DATABASES

## 5.1 Why NoSQL?
- Traditional RDBMS struggles with Big Data characteristics.
- **NoSQL = Not Only SQL** (not a replacement, but complementary).
- **Advantages:** Horizontal scalability, flexible schema, high availability, handle large-scale data.

## 5.2 NoSQL Categories

| Type | Data Model | Examples | Best For |
|------|-----------|---------|---------|
| **Key-Value** | Key→Value pairs | Redis, DynamoDB, Riak | Session data, cache, shopping cart |
| **Document** | JSON/BSON documents | MongoDB, CouchDB, Elasticsearch | Catalogs, user profiles, CMS |
| **Column-Family** | Column families (rows have variable columns) | Cassandra, HBase, BigTable | IoT, time-series, wide-column analytics |
| **Graph** | Nodes and edges | Neo4j, Amazon Neptune, JanusGraph | Social networks, recommendation engines |

## 5.3 NoSQL vs RDBMS

| Feature | RDBMS | NoSQL |
|---------|-------|-------|
| Schema | Fixed (strict) | Flexible (dynamic) |
| Scalability | Vertical (scale up) | Horizontal (scale out) |
| ACID | Full ACID | BASE (mostly) |
| Relationships | Complex joins | Denormalized |
| Query Language | SQL | Varies (no standard) |
| Consistency | Strong | Eventual (usually) |

## 5.4 BASE Properties (NoSQL)
- **BA**sically Available: System is always accessible (with possible partial failures).
- **S**oft State: State may change over time even without input.
- **E**ventually Consistent: System will become consistent after a period of time.

---

### MCQs — Section 5

## Q8. Which NoSQL database type is best suited for social network applications?
A. Key-Value store  
B. Document store  
C. Graph database  
D. Column-family store

> **Correct Option: C**
> **Explanation:** Graph databases model entities as nodes and relationships as edges — ideal for social networks where relationship traversal (friends of friends) is key.

## Q9. BASE in NoSQL stands for:
A. Basic, Atomic, Secure, Efficient  
B. Basically Available, Soft State, Eventual Consistency  
C. Batch, Aggregate, Stream, Extract  
D. Binary, Atomic, Scalable, Extensible

> **Correct Option: B**
> **Explanation:** BASE = Basically Available, Soft State, Eventually Consistent — the relaxed consistency model used by many NoSQL systems.

---

# 📁 MODULE 6: BIG DATA STORAGE & FILE SYSTEMS

## 6.1 Distributed File Systems

| System | By | Key Feature |
|--------|-----|-------------|
| **HDFS** | Apache/Hadoop | Write-once, read-many; large blocks |
| **Google GFS** | Google | Original distributed FS; inspired HDFS |
| **Amazon S3** | AWS | Object storage; infinite scalability |
| **Azure Blob Storage** | Microsoft | Object storage cloud |
| **Ceph** | Open source | Unified block/object/file storage |

## 6.2 Data Formats for Big Data

| Format | Type | Key Feature |
|--------|------|-------------|
| **CSV** | Row-based | Simple; not efficient for analytics |
| **JSON** | Document | Human-readable; flexible schema |
| **Avro** | Row-based binary | Schema evolution; Kafka serialization |
| **Parquet** | Columnar | Efficient for analytical queries; compression |
| **ORC** | Columnar | Hive optimized; high compression |
| **Protobuf** | Binary | Google's compact serialization |

- **Columnar formats (Parquet, ORC)** are preferred for analytics — read only needed columns.

---

### MCQs — Section 6

## Q10. For analytical queries on Big Data (e.g., compute aggregate of one column), which file format is most efficient?
A. CSV  
B. JSON  
C. Avro  
D. Parquet

> **Correct Option: D**
> **Explanation:** Parquet is a columnar format — only the queried columns are read from disk, drastically reducing I/O for analytics.

---

# 🌊 MODULE 7: STREAM PROCESSING

## 7.1 Batch vs Stream Processing

| Aspect | Batch Processing | Stream Processing |
|--------|-----------------|------------------|
| Data | Static, bounded dataset | Continuous, unbounded stream |
| Latency | Hours to days | Milliseconds to seconds |
| Tools | MapReduce, Hive | Kafka Streams, Spark Streaming, Flink |
| Use Cases | Monthly reports, ETL | Fraud detection, real-time alerts |

## 7.2 Apache Kafka
- **Distributed event streaming platform.**
- **Core concepts:**
  - **Topic:** Named category of events.
  - **Partition:** Topic divided into partitions for parallelism.
  - **Producer:** Publishes events to topics.
  - **Consumer:** Subscribes and reads events.
  - **Broker:** Kafka server storing messages.
  - **Offset:** Position of consumer in partition.
- **Retention:** Messages retained for configurable duration.

## 7.3 Stream Processing Frameworks

| Framework | By | Key Feature |
|-----------|-----|-------------|
| **Kafka Streams** | Confluent/Apache | Library inside application |
| **Apache Flink** | Apache | True stream-first; low latency; state management |
| **Spark Streaming** | Apache | Micro-batch (near real-time) |
| **Apache Storm** | Apache | True streaming; older |
| **AWS Kinesis** | Amazon | Managed stream processing |

---

### MCQs — Section 7

## Q11. Apache Kafka is primarily used for:
A. Batch data processing  
B. SQL queries on Big Data  
C. Distributed event streaming and message queuing  
D. Machine learning model training

> **Correct Option: C**
> **Explanation:** Kafka is a distributed event streaming platform used for high-throughput, fault-tolerant, real-time data pipelines and event-driven architectures.

---

# ☁️ MODULE 8: BIG DATA TOOLS & CLOUD PLATFORMS

## 8.1 Major Big Data Cloud Services

| Cloud | Service | Purpose |
|-------|---------|---------|
| **AWS** | EMR | Managed Hadoop/Spark |
| **AWS** | Redshift | Cloud data warehouse |
| **AWS** | Kinesis | Real-time streaming |
| **GCP** | BigQuery | Serverless data warehouse |
| **GCP** | Dataflow | Apache Beam managed |
| **GCP** | Pub/Sub | Message queue |
| **Azure** | HDInsight | Managed Hadoop |
| **Azure** | Synapse Analytics | Unified analytics |
| **Azure** | Data Factory | ETL/ELT pipeline |

## 8.2 Lambda Architecture
```
Data Source
    ↓
    ├── Batch Layer (HDFS + MapReduce/Spark) → Batch views
    │         (Historical, complete, accurate)
    └── Speed Layer (Kafka + Spark Streaming) → Real-time views
                (Low latency, recent data only)
                        ↓
               Serving Layer (merges views)
                        ↓
                    Query / API
```

## 8.3 Kappa Architecture
- Simplified Lambda: **Only one stream layer** (event streaming).
- All processing done as streaming; batch = replay of historical events.
- Simpler but requires powerful streaming engine.

---

### MCQs — Section 8

## Q12. Lambda Architecture uses which two processing layers?
A. Map layer and Reduce layer  
B. Batch layer and Speed (streaming) layer  
C. Storage layer and Compute layer  
D. SQL layer and NoSQL layer

> **Correct Option: B**
> **Explanation:** Lambda Architecture: Batch layer for historical accurate results + Speed layer for real-time results. A Serving layer merges both for queries.

---

*End of Topic 12 — Big Data Analysis*  
*[← Back to Index](README.md)*
