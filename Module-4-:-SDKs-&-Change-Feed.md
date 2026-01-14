An SDK (Software Development Kit) in Cosmos DB is a set of libraries that help you interact with your Cosmos DB database in different programming languages (like C#, Java, Python, Node.js, etc.).
It's like Oracle’s SQL*Net or JDBC for Cosmos DB. Instead of manually writing HTTP requests to interact with Cosmos DB, the SDK handles the complexity for you.

With the Cosmos DB SDK, you perform operations like:
Create, Read, Update, Delete (CRUD) on your data (similar to Oracle’s SQL queries).
Query the data using SQL-like syntax (Cosmos uses a SQL API, but it's different from traditional relational SQL).
Manage containers and databases (just like managing tables and schemas in Oracle).
Leverage Change Feed to track data changes (like Oracle's Streams).



The two available connectivity modes are:
. Gateway mode
• Direct mode


<img width="456" height="226" alt="image" src="https://github.com/user-attachments/assets/f9211770-a3ee-40dd-96fa-adf555b3693c" />
<img width="390" height="138" alt="image" src="https://github.com/user-attachments/assets/4c91774c-5690-41c6-ada4-9f35805f3ff0" />
<img width="463" height="152" alt="image" src="https://github.com/user-attachments/assets/0e4b6335-8320-470b-9787-d3fe83d57ddd" />


Source : https://learn.microsoft.com/en-us/azure/cosmos-db/nosql/sdk-connection-modes



Change feed in CosmosDB

Change Feed is a feature in Azure Cosmos DB that automatically tracks changes (inserts and updates) to items in a container.
What does it capture?
New items (inserts)
Updates to existing items
You can use Change Feed to:
Feed data into another system (e.g., analytics, downstream DBs)
Trigger business processes (like event-driven microservices)
Maintain materialized views or audit logs




Consept rdbms x CosmosDB
<img width="402" height="114" alt="image" src="https://github.com/user-attachments/assets/0e7c2128-0508-436c-9db3-f63d09eb68c4" />
Source : https://learn.microsoft.com/en-us/azure/cosmos-db/change-feed

