# XFS Filesystem: Core Architecture Summary

This repository implements **XFS for FUSE**, a user-space driver for the high-performance XFS filesystem. This document provides a technical summary of the core architecture established in the foundational 1996 USENIX whitepaper [*"Scalability in the XFS File System"*](https://www.usenix.org/conference/usenix-1996-annual-technical-conference/scalability-xfs-file-system) by Silicon Graphics, Inc. (SGI), tailored for FUSE development reference.

---

## 🏗️ Core Architectural Concepts

The original XFS design focuses on overcoming multi-threaded scale bottlenecks and massive disk capacity limits through a decentralized, b-tree-centric infrastructure.

### 1. Allocation Groups (AGs)
XFS divides the aggregate volume capacity into independent sub-regions called **Allocation Groups (AGs)**.
* **Concurrency:** Each AG manages its own free space pools, inode structures, and block allocators completely independently. 
* **Lock Elimination:** Multiple host threads can perform asynchronous blocks and inode allocations concurrently without experiencing bottleneck constraints at a global filesystem level.
* **FUSE Architecture Tip:** Multi-threaded FUSE implementations can take advantage of AGs by processing read/write requests targeting different AGs simultaneously without broad user-space locks.

### 2. Pervasive Use of B⁺ Trees
To achieve $O(\log n)$ performance scalability instead of linear structural scanning ($O(n)$), XFS utilizes **B⁺ trees** across all core metadata formats:
* **Free Space Tracking:** Every single AG maintains two separate B⁺ trees: one sorted strictly by block number (`bnobt`) and one sorted by the physical size of contiguous free space blocks (`cntbt`).
* **Inode Management:** Inodes are dynamically allocated rather than statically positioned on disk. Their positions are tracked through a specialized dynamic internal B⁺ tree structure (`inobt`).
* **Directory Indexing:** Files inside large directory pathways map data blocks using a hash-indexed B⁺ tree, ensuring stable name lookup times regardless of directory size.

### 3. Extent-Based & Delayed Allocation
* **Extents:** Data blocks are managed via **extents**—variable-length descriptors detailing a starting file offset, a starting physical block address, and length.
* **Delayed Allocation (Delalloc):** Instead of calculating file storage block mappings during a standard application `write()` loop, blocks are buffered in virtual memory. Blocks are assigned contiguously when flushed to the device, minimizing disk fragmentation.

### 4. Logging & Metadata Journaling
To ensure rapid crash recovery independent of disk size, XFS relies on an **asynchronous write-ahead log (WAL)**. 
* Structural metadata adjustments are committed to a continuous logging area before being systematically flushed back to primary data sectors.
* Recovery requires replaying uncommitted log sequences, avoiding extensive filesystem structural checking passes.

---

## 📊 Technical Limits and Baseline Specifications

These technical constraints originate from the 64-bit architecture laid out in the foundational whitepaper and modern kernel enhancements:

| Characteristic | Specification Limit |
| :--- | :--- |
| **Max Volume Footprint** | **8 Exabytes (EiB)** minus 1 Byte |
| **Max File Asset Limit** | **8 Exabytes (EiB)** |
| **Space Manipulation** | Built natively for runtime expansion (`xfs_growfs`); volume reductions are not supported |
| **Format Extensions (v5)** | Metadata structural checksums (CRC32c) and post-Year-2038 timestamp support |

---

## 📚 Reference Documentation Links

For engineers developing the user-space FUSE parser or validating raw disk structures, consult the following comprehensive layout material:

* **Foundational Academic Design:** [SGI Scalability in the XFS File System (USENIX 1996)](https://www.usenix.org/conference/usenix-1996-annual-technical-conference/scalability-xfs-file-system)
* **On-Disk Internal Structures Layout:** Read the [Linux Kernel XFS Documentation](https://docs.kernel.org/filesystems/xfs/index.html) for detailed bytes specifications of the superblock, AG headers, and B⁺ tree structures.
* **XFS Design Deep Dives:** Refer to the comprehensive [XFS Algorithms & Data Structures](https://www.kernel.org/pub/linux/utils/fs/xfs/docs/xfs_filesystem_structure.pdf) for detailed metadata field representations.
* **Userspace Command Implementations:** Review upstream source code implementations via the [SGI xfsprogs Git Repository](https://git.kernel.org/pub/scm/fs/xfs/xfsprogs-dev.git) for reference implementations of checking, parsing, and structural tools.
