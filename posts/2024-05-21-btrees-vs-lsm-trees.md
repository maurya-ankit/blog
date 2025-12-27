---
title: "B-Trees vs. LSM-Trees: Visualizing the Battle for Storage"
description: "A deep dive into the two most popular data structures for database storage engines, with animated visualizations."
date: 2024-05-21
thumbnail: 'https://img.youtube.com/vi/I6jADWJva9c/maxresdefault.jpg'
layout: Post
authors:
  - Jules
categories:
  - guides-and-tutorials
  - engineering-culture
inlineJS: |
  (function() {
    // Styles
    const css = `
      .anim-container {
        font-family: 'Courier New', Courier, monospace;
        background: #f4f4f4;
        border-radius: 8px;
        padding: 20px;
        margin: 20px 0;
        position: relative;
        overflow: hidden;
        border: 1px solid #ddd;
        min-height: 250px;
        display: flex;
        flex-direction: column;
        align-items: center;
        justify-content: center;
      }
      .node {
        background: #fff;
        border: 2px solid #333;
        padding: 10px;
        margin: 5px;
        border-radius: 4px;
        text-align: center;
        transition: all 0.5s ease;
        box-shadow: 0 2px 5px rgba(0,0,0,0.1);
      }
      .btree-level {
        display: flex;
        justify-content: center;
        gap: 20px;
        margin-bottom: 20px;
      }
      .lsm-component {
        width: 80%;
        margin: 10px auto;
        padding: 10px;
        border: 2px solid #666;
        background: #fff;
        text-align: center;
        transition: all 0.5s ease;
      }
      .memtable { border-color: #e74c3c; color: #e74c3c; }
      .sstable { border-color: #3498db; color: #3498db; }
      .arrow-down {
        width: 0;
        height: 0;
        border-left: 10px solid transparent;
        border-right: 10px solid transparent;
        border-top: 10px solid #666;
        margin: 5px auto;
      }
      .highlight {
        background-color: #fffacd;
        transform: scale(1.05);
      }
      .anim-label {
        font-weight: bold;
        margin-bottom: 15px;
        color: #555;
      }
    `;
    const style = document.createElement('style');
    style.appendChild(document.createTextNode(css));
    document.head.appendChild(style);

    // B-Tree Animation
    function startBTreeAnimation() {
       const container = document.getElementById('btree-anim');
       if(!container) return;

       let step = 0;
       const steps = [
         () => {
           container.innerHTML = '<div class="anim-label">Step 1: Insert [10, 20]</div><div class="btree-level"><div class="node">[ 10, 20 ]</div></div>';
         },
         () => {
           container.innerHTML = '<div class="anim-label">Step 2: Insert [30] -> Node Full</div><div class="btree-level"><div class="node highlight">[ 10, 20, 30 ]</div></div>';
         },
         () => {
            container.innerHTML = '<div class="anim-label">Step 3: Split! Promote [20]</div><div class="btree-level"><div class="node highlight">[ 20 ]</div></div><div class="btree-level"><div class="node">[ 10 ]</div><div class="node">[ 30 ]</div></div>';
         },
         () => {
            container.innerHTML = '<div class="anim-label">Step 4: Insert [40, 50]</div><div class="btree-level"><div class="node">[ 20 ]</div></div><div class="btree-level"><div class="node">[ 10 ]</div><div class="node">[ 30, 40, 50 ]</div></div>';
         },
         () => {
            container.innerHTML = '<div class="anim-label">Step 5: Node [30, 40, 50] Full -> Split again</div><div class="btree-level"><div class="node highlight">[ 20, 40 ]</div></div><div class="btree-level"><div class="node">[ 10 ]</div><div class="node">[ 30 ]</div><div class="node">[ 50 ]</div></div>';
         }
       ];

       setInterval(() => {
          steps[step]();
          step = (step + 1) % steps.length;
       }, 2000);
       steps[0]();
    }

    // LSM Animation
    function startLSMAnimation() {
        const container = document.getElementById('lsm-anim');
        if(!container) return;

        let step = 0;
        const steps = [
          () => {
             container.innerHTML = '<div class="anim-label">Writes go to MemTable (RAM)</div><div class="lsm-component memtable highlight">MemTable: [ Key: A, Val: 1 ]</div><div class="arrow-down"></div><div class="lsm-component sstable">Disk (SSTables): Empty</div>';
          },
          () => {
             container.innerHTML = '<div class="anim-label">MemTable fills up...</div><div class="lsm-component memtable highlight">MemTable: [ A:1, B:2, C:3 ] (FULL)</div><div class="arrow-down"></div><div class="lsm-component sstable">Disk (SSTables): Empty</div>';
          },
          () => {
             container.innerHTML = '<div class="anim-label">Flush to Disk (Immutable SSTable)</div><div class="lsm-component memtable">MemTable: (Empty)</div><div class="arrow-down"></div><div class="lsm-component sstable highlight">Level 0: [ A:1, B:2, C:3 ]</div>';
          },
          () => {
             container.innerHTML = '<div class="anim-label">More writes & flushes create more SSTables</div><div class="lsm-component memtable">MemTable: [ D:4 ]</div><div class="arrow-down"></div><div class="lsm-component sstable">Level 0: [ A:1, B:2, C:3 ]</div><div class="lsm-component sstable highlight">Level 0: [ D:4, E:5, F:6 ]</div>';
          },
          () => {
             container.innerHTML = '<div class="anim-label">Compaction: Merge & Sort background process</div><div class="lsm-component memtable">MemTable: [ G:7 ]</div><div class="arrow-down"></div><div class="lsm-component sstable highlight" style="border-color:purple; color:purple;">Level 1: [ A:1, B:2, C:3, D:4, E:5, F:6 ]</div>';
          }
        ];

        setInterval(() => {
            steps[step]();
            step = (step + 1) % steps.length;
        }, 2500);
        steps[0]();
    }

    if (document.readyState === 'loading') {
        document.addEventListener('DOMContentLoaded', () => {
            startBTreeAnimation();
            startLSMAnimation();
        });
    } else {
        startBTreeAnimation();
        startLSMAnimation();
    }
  })();
---

# B-Trees vs. LSM-Trees: The Battle for Database Storage

When building or choosing a database, the single most important decision is often the choice of the underlying storage engine. While there are many variations, two dominant data structures power the vast majority of modern databases: **B-Trees** and **Log-Structured Merge-Trees (LSM-Trees)**.

Understanding the difference between these two is critical for system design, as they represent a fundamental trade-off between read performance and write throughput.

## B-Trees: The Read-Optimized Veteran

B-Trees (and their ubiquitous variant, B+ Trees) have been the industry standard for decades. They power traditional relational databases like **MySQL (InnoDB)**, **PostgreSQL**, and **Oracle**.

### How B-Trees Work

A B-Tree is a self-balancing tree data structure that maintains sorted data and allows for searches, sequential access, insertions, and deletions in logarithmic time. The key characteristic of a B-Tree is that it organizes data into fixed-size "pages" (typically 4KB or 8KB) that map directly to disk blocks.

When you insert data, the algorithm traverses down the tree to find the correct leaf node. If the node has space, the data is inserted. If the node is full, it **splits** into two nodes, and the middle key is promoted to the parent node. This keeps the tree balanced but requires random I/O operations.

<div id="btree-anim" class="anim-container">
  <em>Loading B-Tree Visualization...</em>
</div>

### Pros & Cons

*   **✅ Fast Reads:** B-Trees are optimized for reads. Looking up a key involves traversing a shallow tree, which means a predictable and low number of disk seeks.
*   **✅ Range Queries:** Since data is stored in sorted order in the leaf nodes (in B+ Trees), scanning a range of keys is very efficient.
*   **❌ Write Amplification:** Random writes can be expensive. Changing a single row might require rewriting an entire 4KB page to disk.
*   **❌ Space Fragmentation:** Pages might not be 100% full, leading to wasted disk space.

---

## LSM-Trees: The Write-Optimized Contender

LSM-Trees were popularized by Google's BigTable paper and are now the backbone of modern NoSQL and NewSQL databases like **Cassandra**, **RocksDB**, **LevelDB**, and **CockroachDB**. They are designed specifically to handle massive write throughput.

### How LSM-Trees Work

LSM-Trees fundamentally change how data is written to disk. Instead of modifying existing pages, LSM-Trees treat storage as **append-only**.

1.  **MemTable (Memory):** Writes initially go into an in-memory structure called a MemTable (often a small tree itself).
2.  **SSTable (Disk):** When the MemTable reaches a certain size, it is flushed to disk as an immutable **SSTable** (Sorted String Table).
3.  **Compaction:** Over time, many SSTables accumulate on disk. A background process merges these tables, discarding deleted or overwritten data, to keep read performance acceptable.

<div id="lsm-anim" class="anim-container">
  <em>Loading LSM Visualization...</em>
</div>

### Pros & Cons

*   **✅ High Write Throughput:** Since writes are just appended to the end of a file (sequential I/O), LSM-trees can ingest data incredibly fast. This makes them ideal for logging, time-series data, and high-velocity applications.
*   **✅ Compression:** Because SSTables are immutable, they can be compressed very efficiently.
*   **❌ Read Amplification:** To find a key, the database may need to check the MemTable and then potentially multiple SSTables on disk, which is slower than a B-Tree lookup. Bloom filters are often used to mitigate this.
*   **❌ Compaction Overhead:** The background compaction process consumes CPU and I/O, which can sometimes cause performance jitter (latency spikes).

## Conclusion: Which one should you choose?

The choice between B-Trees and LSM-Trees often comes down to your workload's read/write ratio.

| Feature | B-Trees (MySQL, Postgres) | LSM-Trees (Cassandra, RocksDB) |
| :--- | :--- | :--- |
| **Primary Goal** | Read Performance | Write Performance |
| **Write Pattern** | Random I/O (Update in place) | Sequential I/O (Append only) |
| **Space Efficiency** | Lower (Fragmentation) | Higher (Compression) |
| **Best For** | General purpose, Read-heavy, Transactions | Write-heavy, Logging, Big Data |

In the era of "Serverless" and cloud-native databases, we are seeing a shift. Many modern cloud databases abstract this choice away or use hybrid approaches, but knowing what's under the hood allows you to make better architectural decisions for your applications.
