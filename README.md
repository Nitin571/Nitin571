## Hi, I'm Nitin

I'm a Computer Science student at BMS Institute of Technology and Management, Bengaluru (2024 to 2028).
I mostly write Java, and the part I enjoy most is the backend: how data gets stored, what happens
when a process crashes halfway through a write, and how to prove with tests that it still works.

Right now I'm looking for backend engineering roles and internships.

### Things I've built

**[WAL-KV-STORE](https://github.com/Nitin571/WAL-KV-STORE)**
A key-value store I wrote from scratch on top of a write-ahead log. Every write is checksummed and
flushed to disk before it's acknowledged, so nothing is lost if the process dies. It also does log
compaction, recovers from half-written records, and has a small Spring Boot API in front of it.
Covered by 50 tests.

**[DriftGuard](https://github.com/Nitin571/DriftGuard)**
Give it an OpenAPI spec and a HAR file of real traffic, and it tells you where the API has stopped
matching its documentation. The backend is Spring Boot with PostgreSQL.

### What I work with

Java, Spring Boot, REST APIs, JDBC, MySQL, Git, Docker, Postman and IntelliJ for most things.
I also know some Python and C, the usual web basics (HTML, CSS, JavaScript, PHP), and I've put
together a few automations with n8n and Telegram bots.

### Elsewhere

I practise DSA on [LeetCode](https://leetcode.com/u/NITIN699/), 428 problems so far, mostly in Java.
If you want to get in touch, email me at nitiny81688@gmail.com.
