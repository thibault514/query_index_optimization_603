**QUERY A**:

Final query: no change

EXPLAIN (ANALYZE, BUFFERS)  
SELECT s.song\_id, s.title, COUNT(\*) AS play\_count  
FROM   plays p  
JOIN   songs s ON s.song\_id \= p.track\_id  
WHERE  p.user\_id \= 1  
  AND  p.played\_at \>= '2025-01-01'  
  AND  p.played\_at \<  '2026-01-01'  
GROUP  BY s.song\_id, s.title  
ORDER  BY play\_count DESC, s.song\_id ASC  
limit 20;

The query was improved by adding indexes

| Starting Point | cost \= 45,385 |
| :---- | :---- |
| *Created two individual indexes:* CREATE INDEX idx\_plays\_user\_id ON plays USING HASH (user\_id); CREATE INDEX idx\_plays\_track\_id ON plays USING HASH (track\_id); | cost \= 23,515                       2x faster than original |
| *Create a composite index, with the track\_id attribute:* CREATE INDEX idx\_plays\_user\_and\_date\_includ\_track ON plays (user\_id, played\_at) INCLUDE (track\_id); | cost \= 542                             9x faster than original |

How I made the performance faster:

* Before any changes:  
  * Parallel Seq Scan on plays p  
    * 3,346 rows and 3 loops which seems inefficient  
    * forcing the two indices on plays  
  * Seq Scan on songs s was only on 27 rows, which is fine  
* After adding the 2 indices  
  * Bitmap Heap Scan on plays p  
    * Still not an index-only scan  
  * Bitmap Index Scan on idx\_plays\_user\_id  
    * getting somewhere\!  
* After adding the composite index  
  * Index Only Scan using idx\_plays\_user\_and\_date\_includ\_track on plays p   
  * Seq Scan on songs s  
    * On only 27 rows with 1 loop → this sequential scan is efficient\!

Summary:

* The two first indexes did improve performance, but the presence of a Heap Scan instead of an index-only scan suggested there was still room for improvement.  
* Adding a composite index on user\_id and played\_at, with an INCLUDE term, increased performance 9x relative to the initial benchmark and generated an index only scan and a very efficient sequential scan on 27 rows.
