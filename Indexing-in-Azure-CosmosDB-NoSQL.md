By default, Azure Cosmos DB automatically indexes every property for all items in your container without having to define any schema or configure secondary indexes.

<img width="613" height="250" alt="image" src="https://github.com/user-attachments/assets/18bdfe41-d809-462e-9aa1-34b15917e281" />


indexingMode: "consistent"
Consistent indexing ensures that the index is always kept up-to-date with writes (inserts, updates, deletes).
Other modes:
lazy: index updates are deferred, potentially reducing write latency.
none: indexing is disabled
automatic: true
This means Cosmos DB automatically indexes all documents upon insertion or update.
Set to false for manual control over indexing per document using _ts and indexing directives
includedPaths
"/*" means index everything (every property in all documents)
fullTextIndexes
Currently empty ([]). This is a placeholder for full-text search indexing, not yet natively supported in Cosmos DB NoSQL API as of the latest versions.


PoC

<img width="738" height="184" alt="image" src="https://github.com/user-attachments/assets/484d23d0-0843-4e58-9373-8753a0ff3b09" />
<img width="489" height="290" alt="image" src="https://github.com/user-attachments/assets/2e1c0f48-00e9-4ba2-9f7a-78ab50d86c1d" />




Index Hit Ratio = Index Hit Count / Retrieved Document Count
                = 1 / 1
                = 100%

✅ Conclusion: Perfect index utilization — your query was able to retrieve 
the document directly from the index, without scanning other fields or using the 
full document body.
•  RUs Used = Low (3–5 for indexed queries)
Only use 2,82 RUs




Scenario Setup: (No Index Hit)
<img width="402" height="126" alt="image" src="https://github.com/user-attachments/assets/845a59d9-2ee9-4505-a5b7-d308cd31c224" />

<img width="219" height="93" alt="image" src="https://github.com/user-attachments/assets/cdefb0d3-944d-4a5c-9421-da61ad7c2dae" />

<img width="575" height="366" alt="image" src="https://github.com/user-attachments/assets/f877aa5c-42f8-4330-bd24-10b1040dc695" />



Summary
Index Hit Ratio 50%
Lookup time 0 ms (but incomplete hit)




Composite Index

<img width="218" height="143" alt="image" src="https://github.com/user-attachments/assets/ec4ad129-dc4d-4b62-b8f0-8941de91fcb0" />


<img width="613" height="294" alt="image" src="https://github.com/user-attachments/assets/28bbaafe-4188-4897-aec7-ec7728f57446" />


with Result : 
<img width="319" height="154" alt="image" src="https://github.com/user-attachments/assets/739a1861-1d03-46cd-9643-667d6475788e" />
<img width="322" height="72" alt="image" src="https://github.com/user-attachments/assets/9e4c5263-4d0b-4b3f-ab62-7db784c2e08c" />




Composite Index part 2 :


<img width="218" height="143" alt="image" src="https://github.com/user-attachments/assets/09425b39-c44c-4a95-9e25-d832a15376ee" />


Result : 

<img width="500" height="375" alt="image" src="https://github.com/user-attachments/assets/99125f67-392a-416c-b33a-762acf3a924d" />

<img width="390" height="104" alt="image" src="https://github.com/user-attachments/assets/0f0319ad-a0a0-4869-aee8-d2c9fbcb2e02" />

