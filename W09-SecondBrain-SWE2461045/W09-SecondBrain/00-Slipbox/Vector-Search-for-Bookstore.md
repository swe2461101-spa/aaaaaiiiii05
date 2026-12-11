---
type: permanent-note
status: approved
tags:
  - database
  - vector-search
  - knowledge
---

# Vector Search for Online Bookstore

## Core Idea
An online bookstore can offer both keyword search and semantic search. These approaches solve related but different search problems.

## Keyword Search
SQL `LIKE` can find records that match a specified text pattern.

```sql
SELECT *
FROM books
WHERE title LIKE '%database%';
```

## Semantic Search
Vector Search represents text using embeddings and retrieves results according to vector similarity. It can help find books whose meaning is related to a user's query even when the exact words differ.

## Important Distinction
Keyword matching and semantic similarity are different retrieval approaches. Their performance should be evaluated with suitable test queries and relevant data.

## Related Knowledge
- [[Vector-Search|Vector Search]]
- [[RAG]]

## Application
This concept may be used to improve the Online Bookstore search feature.

## Open Questions
- Which embedding model should be used?
- How should search quality be measured?
- Should keyword and vector search be combined?
