Schema Agnostic in Azure CosmosDB 
<img width="394" height="224" alt="image" src="https://github.com/user-attachments/assets/b23e865f-8bfd-42f5-b2cc-559cc53444fb" />


Main Points:
Cosmos DB is schema-agnostic, meaning you don’t need to define a rigid schema upfront.
However, a well-thought-out schema leads to faster queries and lower RU (Request Unit) cost.
Favor denormalized and embedded models over normalized (relational-style) designs.
•  Use nested structures (JSON) and arrays to model one-to-many or many-to-many relationships