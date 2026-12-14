# distributed-data-storage
Distributed data storage and retrieval service using gRPC, MySQL, HDFS, PyArrow, and Docker.

# Distributed Data Storage and Retrieval System

**Python | gRPC | MySQL | HDFS | PyArrow | Parquet | Docker**

Academic Project — CS544: Big Data Systems  
University of Wisconsin–Madison | Fall 2026

## Project Overview

Developed a distributed data storage and retrieval system for processing and analyzing large-scale mortgage lending data. The system integrates MySQL for relational data storage, Hadoop Distributed File System (HDFS) for distributed storage, and gRPC for efficient client-server communication.

The project focuses on distributed data processing, columnar storage, remote procedure calls, data replication, and storage reliability.

## System Architecture

```mermaid
flowchart TD
    A["Client"] <-->|gRPC| B["Python gRPC Server"]
    C["MySQL - Mortgage Lending Data"] --> B
    B --> D["PyArrow - Data Transformation"]
    D --> E["Parquet Dataset"]
    E --> F["HDFS Cluster"]

    F --- G["NameNode - Metadata Management"]
    F --- H["DataNode 1"]
    F --- I["DataNode 2"]

    H <-.->|Block Replication| I
```

The system consists of four primary components:

1. **Client-Server Communication:** A gRPC interface enables clients to interact with the distributed storage service.
2. **Data Extraction:** Mortgage lending records are retrieved from a MySQL relational database.
3. **Data Transformation:** Records are processed and converted into columnar Parquet format using PyArrow.
4. **Distributed Storage:** Processed datasets are stored in HDFS, leveraging block replication for data reliability.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend service development and data processing |
| gRPC | Remote procedure calls and client-server communication |
| Protocol Buffers | Structured request and response serialization |
| MySQL | Relational data storage and SQL queries |
| Apache Hadoop (HDFS) | Distributed file storage and replication |
| PyArrow | Data transformation and filesystem integration |
| Apache Parquet | Columnar storage for analytical workloads |
| Docker | Containerization and service isolation |
| Docker Compose | Multi-container orchestration |
| Linux | Development and deployment environment |

## Key Features

- **gRPC Backend Service:** Provides a remote interface for distributed data storage and retrieval operations.
- **Relational Database Integration:** Extracts and processes mortgage lending records from MySQL.
- **Columnar Data Storage:** Converts relational data into Parquet format for analytical workloads.
- **Distributed File Storage:** Stores processed datasets across an HDFS cluster.
- **Block Replication:** Leverages HDFS replication to improve data availability and reliability.
- **Containerized Infrastructure:** Integrates database, backend, and distributed storage services within a multi-container environment.

## Engineering Challenges

### Distributed Service Integration

Integrated multiple independent services, including MySQL, a Python gRPC server, and HDFS, within a containerized environment.

### Data Transformation and Storage

Processed large-scale relational datasets and converted them into columnar Parquet files suitable for downstream analytical workloads.

### Storage Reliability

Worked with HDFS block distribution and replication to understand how distributed file systems maintain data availability across storage nodes.

### Remote Procedure Calls

Developed a gRPC-based backend service using structured request and response messages to enable communication between independent system components.

## Results

- Successfully integrated MySQL, gRPC, and HDFS into a distributed data storage and retrieval system.
- Worked with hundreds of thousands of mortgage lending records.
- Generated and stored a Parquet dataset of approximately 13.1 MB in HDFS.
- Verified distributed storage with a replication factor of two.
- Validated data storage, retrieval, and distributed filesystem operations.

## Skills Demonstrated

- Distributed Systems
- Backend Engineering
- Remote Procedure Calls
- Relational Databases
- SQL
- Data Engineering
- Columnar Data Storage
- Distributed File Systems
- Data Replication
- Containerization

## Academic Integrity

This repository serves as a portfolio showcase of an academic project completed for CS544: Big Data Systems at the University of Wisconsin–Madison.

Source code, course-provided materials, and assignment solutions are intentionally excluded to respect academic integrity.

## Author

**Meha Porwal**  
Computer Science & Physics  
University of Wisconsin–Madison

- [GitHub](https://github.com/mehaporwal)
- [LinkedIn](https://www.linkedin.com/in/meha-porwal-843b75258)
