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

