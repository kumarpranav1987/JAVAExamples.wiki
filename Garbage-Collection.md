Typically, when tuning a Java application, the focus is on one of two main goals: responsiveness or throughput. We will refer back to these concepts as the tutorial progresses.  
### Responsiveness
Responsiveness refers to how quickly an application or system responds with a requested piece of data. Examples include:

How quickly a desktop UI responds to an event
How fast a website returns a page
How fast a database query is returned
For applications that focus on responsiveness, large pause times are not acceptable. The focus is on responding in short periods of time.

### Throughput
Throughput focuses on maximizing the amount of work by an application in a specific period of time. Examples of how throughput might be measured include:

The number of transactions completed in a given time.
The number of jobs that a batch program can complete in an hour.
The number of database queries that can be completed in an hour.
High pause times are acceptable for applications that focus on throughput. Since high throughput applications focus on benchmarks over longer periods of time, quick response time is not a consideration


Switch	Description  
-Xms	Sets the initial heap size for when the JVM starts.  
-Xmx	Sets the maximum heap size.  
-Xmn	Sets the size of the Young Generation.  
-XX:PermSize	Sets the starting size of the Permanent Generation.  
-XX:MaxPermSize	Sets the maximum size of the Permanent Generation  


### What is inside PermGem ?  
https://blogs.oracle.com/jonthecollector/presenting-the-permanent-generation

Really Good - https://www.oracle.com/webfolder/technetwork/tutorials/obe/java/gc01/index.html   
### Awesome : https://blogs.msdn.microsoft.com/abhinaba/2009/01/25/back-to-basic-series-on-dynamic-memory-management/
### G1 GC - https://www.oracle.com/technetwork/tutorials/tutorials-1876574.html  
https://docs.oracle.com/javase/8/docs/technotes/guides/vm/gctuning/index.html

