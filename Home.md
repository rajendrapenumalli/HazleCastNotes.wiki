### Cahing Importance in Applications
![Cahe_Db](https://github.com/rajendrapenumalli/HazleCastNotes/blob/master/Cahe_Db.jpeg)

### HazleCast: IMDG (In Memory Data Grid)
* Written in Java
* Helps to access data faster from memory instead of DB (improves application response time utlimately improves customer experience)
* Distributed Architecture works via Client API (via tcp/ip or multicast)
* Supports in Java, C++,NodeJS..etc for client Interface 
* Can work with spring boot
* In-memory data grid (IMDG), which is a distributed system that can store and process data in memory to build high-speed applications, has provisions for IMDB capabilities
* Data structures in IMDGs known as “maps” are basically key-value stores that can be used as an IMDB.
* In-memory caching systems are used to speed up access to slow databases (especially disk-based), essentially emulating the performance of IMDBs.
* these caches are not true IMDBs since they do not store data long term, they work in conjunction with disk-based databases as a (mostly) functional equivalent to IMDBs. 
* The IMDBs temporarily store frequently-accessed data that reside in the underlying database to deliver that data faster to applications
* Hazelcast IMDG is often used as a caching system for speeding up access to data that resides in disk-based databases.

#### Types of DB's
* Disk based databases
* In memory databases

##### Use cases
* When an application data intensive type then in memory db is the best choice
* Ecommerce
* Analytics 

#### Keywords
* In momory DB
* Disk Based DB
* IMDG
* IMDB
* Cahing

#### 
* Hazle (in the past)cat cannot hold bid jvm heaps may (rarely)cause many clients disconnections from cluster(this needs to be handled  via code by implementing try mechanisms)  

#### IMDB
* H2
* SQLite
* Redis
* Hazle Cast
* SAP HANA


### References:
* https://en.wikipedia.org/wiki/List_of_in-memory_databases
 
