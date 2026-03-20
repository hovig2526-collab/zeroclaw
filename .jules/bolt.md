## 2025-03-20 - [Zero-Allocation SQLite Vector Search]
**Learning:** SQLite's `row.get::<_, Vec<u8>>(idx)` is a major allocation bottleneck in search loops. Using `row.get_ref(idx)?.as_blob()?` allows reading directly from SQLite's memory buffers, which, combined with a custom similarity function that accepts `&[u8]`, eliminates $2N$ heap allocations per scan.
**Action:** Always prefer `get_ref().as_blob()` for BLOB columns in performance-critical loops.
