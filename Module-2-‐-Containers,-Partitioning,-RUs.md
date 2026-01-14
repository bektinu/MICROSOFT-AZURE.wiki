
<img width="505" height="84" alt="image" src="https://github.com/user-attachments/assets/d33263ab-6f3b-48ce-a384-f30cd1147b72" />


<img width="960" height="428" alt="image" src="https://github.com/user-attachments/assets/479188bf-938c-4b8c-9c3b-1703cf78ce41" />


Module 2 - Containers 

A container in Cosmos DB is a scalable unit of storage and throughput, and represents either 
a collection (SQL API), a graph (Gremlin API), or a table (Table API).
<img width="613" height="240" alt="image" src="https://github.com/user-attachments/assets/01c72095-5bc8-4662-b2d7-85b4e7bf5d18" />


Module 2 – Partitioning

Tujuan: Memungkinkan penskalaan horizontal untuk kinerja dan penyimpanan.
Mekanisme:
Data dalam kontainer didistribusikan ke partisi logis berdasarkan kunci partisi (misalnya, customerId).
Partisi logis dipetakan ke partisi fisik, yang menyimpan data aktual dan dikelola oleh Azure.
Kunci Partisi: Penting untuk mendistribusikan beban secara merata dan menghindari partisi panas.


<img width="403" height="188" alt="image" src="https://github.com/user-attachments/assets/48b3de25-e044-40c5-a4cb-b8415b33c449" />

<img width="346" height="136" alt="image" src="https://github.com/user-attachments/assets/203792af-cc8c-41c3-b5f3-1bdcac3aded4" />


Module 2 – RUs

The currency for throughput in Cosmos DB. Every operation (read, write, query) consumes RUs based on complexity.
RU/s (Request Units per second) can be:
Provisioned: Dedicated throughput.
Autoscale: Automatically adjusts RU/s.
Serverless: Pay-per-use with no provisioned RU/s.
Optimization Tip: Efficient partitioning and indexing strategies reduce RU costs


<img width="613" height="194" alt="image" src="https://github.com/user-attachments/assets/4fb07ff9-c645-455d-9104-88f4a5626d4b" />



1000 RU/s —> autoscale
400 RU/s —> manual 

Simulation : https://cosmos.azure.com/capacitycalculator/ -- cost estimation


Container 

<img width="613" height="294" alt="image" src="https://github.com/user-attachments/assets/5da14298-d979-4953-99d6-9bccc54d12de" />

