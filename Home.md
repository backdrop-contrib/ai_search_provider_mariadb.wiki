## AI Search Provider MariaDB

Store AI Search embeddings in MariaDB and search them by similarity. Use this backend when Backdrop’s active database connection uses MariaDB 11.7 or later.

## Requirements and setup

1. Use PHP 8.2 or later and MariaDB 11.7 or later with native `VECTOR` and `VECTOR INDEX` support. MariaDB 11.8 LTS is recommended. This backend uses the active Backdrop database connection through `db_query()`. The Search API server form has no separate database credentials. MySQL lacks the required MariaDB vector functions.
2. Enable AI Search and this module. [Backdrop module installation guide](https://backdropcms.org/user-guide/modules)
3. Go to **Configuration → Search and Metadata → Search API** (`admin/config/search/search_api`). Add a server and select **MariaDB Vector**. Set **Embeddings Engine** and verify the dimension.
4. Choose **Metric Type** (`COSINE` or `L2`) and **HNSW M** (default `6`). Higher values of M increase graph connectivity, which can improve retrieval at the cost of more storage.
5. Leave **Table name (optional)** blank to create a per-index table named `search_vector_<index machine name>`. Give each Search API index a unique custom table if you override the name. Create an index on this server, configure its **Embeddings** fields, and index content.

## Test and troubleshoot

Query a known page through [AI Search Explorer](https://github.com/backdrop-contrib/ai_search/wiki/AI-Search-Explorer). For errors involving `VECTOR`, `VEC_FromText()`, or `VEC_DISTANCE_*`, confirm the active connection is on a compatible MariaDB server. If the stored vector width differs from the embedding dimension, rebuild the vector table and reindex. Changing the metric also requires rebuilding the table because MariaDB stores it in the vector index. The backend supports cosine and Euclidean distance.

## Developer notes

The backend uses an InnoDB table with a primary key, Backdrop entity identifiers, content, optional metadata, and a fixed-width `VECTOR` column. It creates a native `VECTOR INDEX` using the configured metric and M. Indexing upserts vectors with `VEC_FromText()`. Search orders results by the configured distance function, such as `VEC_DISTANCE_COSINE()`, and limits the result count. `deleteItems()` accepts raw IDs and canonical IDs for non-node entity types. Validate with a MariaDB 11.7 or later instance.
