<div align="center">

# Sarvesh

### B.Tech · Mathematics & Scientific Computing

<p align="center">
  <a href="https://leetcode.com/u/CrimsonOptimal355">
    <img src="https://img.shields.io/badge/LeetCode-FFA116?style=flat&logo=leetcode&logoColor=white" alt="LeetCode"/>
  </a>
  <a href="mailto:sarvesh27171@gmail.com">
    <img src="https://img.shields.io/badge/Email-EA4335?style=flat&logo=gmail&logoColor=white" alt="Email"/>
  </a>
  <a href="https://github.com/CrimsonOptimal355">
    <img src="https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white" alt="GitHub"/>
  </a>
</p>

</div>

<br/>

## About

I'm a Mathematics & Scientific Computing student at ABV-IIITM Gwalior focused on systems programming, high-performance backend engineering, and low-latency architecture. My work centers on building engines and infrastructure from scratch in C++ and Go — with a first-principles approach to memory layout, concurrency, and algorithmic trade-offs.

Currently deepening my work in storage engines, distributed systems, and Linux/POSIX internals alongside competitive programming and open-source contributions.

<br/>

## Technical Skills

<table>
<tr>
<td valign="top" width="33%">

**Languages & Systems**

![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

</td>
<td valign="top" width="33%">

**Storage, Graphics & Tooling**

![SQLite](https://img.shields.io/badge/SQLite-07405E?style=flat-square&logo=sqlite&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white)
![SFML](https://img.shields.io/badge/SFML-8CC445?style=flat-square&logo=sfml&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

</td>
<td valign="top" width="33%">

**DSA & Competitive Programming**

![LeetCode](https://img.shields.io/badge/LeetCode-FFA116?style=flat-square&logo=leetcode&logoColor=white)
![Codeforces](https://img.shields.io/badge/Codeforces-1F8ACB?style=flat-square&logo=codeforces&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)

</td>
</tr>
</table>

<br/>

## Projects

<table>
<tr>
<td width="50%" valign="top">

<h3>In-Memory Key-Value Cache Server</h3>

A thread-safe, in-memory key-value cache server built strictly with the Go standard library (`net`, `sync`, `container/list`). Implements **O(1) LRU eviction**, dual TTL expiration (passive on-read checks and active background ticker), and `sync.RWMutex` synchronization across both raw TCP and HTTP REST endpoints — load tested to **366K+ req/s**.

<br/>

![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![TCP](https://img.shields.io/badge/TCP%20%2F%20HTTP-222222?style=flat-square)

<br/><br/>

**[View Repository →](https://github.com/CrimsonOptimal355/go-kv-cache)**

</td>
<td width="50%" valign="top">

<h3>KnightmareChess</h3>

A multithreaded C++17 chess engine and desktop GUI built from scratch with **SFML 3** and **CMake**. Features a dedicated worker thread for search, **Minimax with alpha-beta pruning**, quiescence search, move ordering, and piece-square tables alongside full legal move validation and algebraic notation history.

<br/>

![C++](https://img.shields.io/badge/C++17-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![SFML](https://img.shields.io/badge/SFML%203-8CC445?style=flat-square&logo=sfml&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white)

<br/><br/>

**[View Repository →](https://github.com/CrimsonOptimal355/KnightmareChess)**

</td>
</tr>
<tr>
<td width="50%" valign="top">

<h3>LSM-Tree Storage Engine</h3>

A log-structured merge-tree storage engine implemented in C++ to explore disk-backed key-value internals. Combines an in-memory **MemTable**, **Write-Ahead Log (WAL)** for crash durability, immutable **SSTables**, **Bloom filters** for fast negative lookups, and background compaction.

<br/>

![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white)

<br/><br/>

*In Progress*

</td>
<td width="50%" valign="top">

<h3>More on the way</h3>

Currently building out a **Limit Order Book & Matching Engine** in C++ and exploring distributed systems tooling in Go. New repositories and experiments are pushed regularly.

<br/><br/>

**[View All Repositories →](https://github.com/CrimsonOptimal355?tab=repositories)**

</td>
</tr>
</table>

<br/>

## Currently Learning

| Area | Focus |
|---|---|
| **Systems Programming** | Modern C++17/20/23, memory layout, and Linux/POSIX internals |
| **Storage & Databases** | LSM-trees, WAL durability, SSTables, and SQLite internals |
| **Concurrency & Networking** | Go concurrency primitives, network servers, and distributed systems |
| **Algorithms & Math** | Graph algorithms, dynamic programming, and core mathematical foundations |

<br/>

## GitHub Stats

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=CrimsonOptimal355&theme=tokyonight" height="165"/>
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=CrimsonOptimal355&theme=tokyonight" height="165"/>
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=CrimsonOptimal355&theme=tokyonight&hide_border=true" height="150"/>
</p>

### Contribution Graph

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=CrimsonOptimal355&bg_color=0d1117&color=6366f1&line=6366f1&point=ffffff&area=true&hide_border=true&theme=tokyo-night" />
</p>

<br/>

## Contact

- **LeetCode:** [leetcode.com/u/CrimsonOptimal355](https://leetcode.com/u/CrimsonOptimal355)
- **GitHub:** [github.com/CrimsonOptimal355](https://github.com/CrimsonOptimal355)
- **Email:** sarvesh27171@gmail.com

---
<br/>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=CrimsonOptimal355&style=flat-square&color=6366f1" alt="Profile views"/>
</p>
