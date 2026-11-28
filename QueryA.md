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
  * Index Only Scan using idx\_plays\_user\_and\_date\_includ\_track on plays p   >> Correct Result!
  * Seq Scan on songs s  
    * On only 27 rows with 1 loop → this sequential scan is efficient\!

Reasoning:
* The sequential scan on plays suggested we needed an index.
* The nature of query: User_id first, then played_at --> suggested a composite query in that query
* Including the track makes the join on song faster, as that attribute is "coming along with the query"

Summary:

* The two first indexes did improve performance, but the presence of a Heap Scan instead of an index-only scan suggested there was still room for improvement.  
* Adding a composite index on user\_id and played\_at, with an INCLUDE term, increased performance 9x relative to the initial benchmark and generated an index only scan for one part of the query, and a very efficient sequential scan on 27 rows for the second part of the query.


------------------------------------------- APPENDIX ---------------


**QUERY A** 

**BEFORE any changes**

"Sort  (cost=45384.18..45385.23 rows=420 width=158) (actual time=309.755..316.994 rows=27.00 loops=1)"  
"  Sort Key: (count(\*)) DESC, s.song\_id"  
"  Sort Method: quicksort  Memory: 26kB"  
"  Buffers: shared hit=15512 read=6475"  
"  \-\>  Finalize GroupAggregate  (cost=45146.55..45365.88 rows=420 width=158) (actual time=307.724..316.867 rows=27.00 loops=1)"  
"        Group Key: s.song\_id"  
"        Buffers: shared hit=15509 read=6475"  
"        \-\>  Gather Merge  (cost=45146.55..45356.64 rows=1008 width=158) (actual time=305.747..316.813 rows=81.00 loops=1)"  
"              Workers Planned: 2"  
"              Workers Launched: 2"  
"              Buffers: shared hit=15509 read=6475"  
"              \-\>  Partial GroupAggregate  (cost=44146.52..44240.26 rows=420 width=158) (actual time=199.975..201.720 rows=27.00 loops=3)"  
"                    Group Key: s.song\_id"  
"                    Buffers: shared hit=15509 read=6475"  
"                    \-\>  Merge Join  (cost=44146.52..44214.20 rows=4372 width=150) (actual time=199.801..201.032 rows=3346.67 loops=3)"  
"                          Merge Cond: (p.track\_id \= s.song\_id)"  
"                          Buffers: shared hit=15509 read=6475"  
"                          \-\>  Sort  (cost=44114.02..44124.95 rows=4372 width=4) (actual time=191.261..191.471 rows=3346.67 loops=3)"  
"                                Sort Key: p.track\_id"  
"                                Sort Method: quicksort  Memory: 193kB"  
"                                Buffers: shared hit=15507 read=6474"  
"                                Worker 0:  Sort Method: quicksort  Memory: 49kB"  
"                                Worker 1:  Sort Method: quicksort  Memory: 97kB"  
"                                \-\>  Parallel Seq Scan on plays p  (cost=0.00..43849.65 rows=4372 width=4) (actual time=0.696..190.509 rows=3346.67 loops=3)"  
"                                      Filter: ((played\_at \>= '2025-01-01 00:00:00'::timestamp without time zone) AND (played\_at \< '2026-01-01 00:00:00'::timestamp without time zone) AND (user\_id \= 1))"  
"                                      Rows Removed by Filter: 996729"  
"                                      Buffers: shared hit=15499 read=6474"  
"                          \-\>  Sort  (cost=32.50..33.55 rows=420 width=150) (actual time=8.534..8.538 rows=27.00 loops=3)"  
"                                Sort Key: s.song\_id"  
"                                Sort Method: quicksort  Memory: 25kB"  
"                                Buffers: shared hit=2 read=1"  
"                                Worker 0:  Sort Method: quicksort  Memory: 25kB"  
"                                Worker 1:  Sort Method: quicksort  Memory: 25kB"  
"                                \-\>  Seq Scan on songs s  (cost=0.00..14.20 rows=420 width=150) (actual time=8.506..8.512 rows=27.00 loops=3)"  
"                                      Buffers: shared hit=2 read=1"  
"Planning:"  
"  Buffers: shared hit=86 read=9"  
"Planning Time: 20.315 ms"  
"Execution Time: 318.487 ms"

**AFTER 2 indices**

CREATE INDEX idx\_plays\_user\_id ON plays USING HASH (user\_id);

CREATE INDEX idx\_plays\_track\_id ON plays USING HASH (track\_id);

"Sort  (cost=23514.50..23515.55 rows=420 width=158) (actual time=462.734..462.738 rows=27.00 loops=1)"  
"  Sort Key: (count(\*)) DESC, s.song\_id"  
"  Sort Method: quicksort  Memory: 26kB"  
"  Buffers: shared hit=104 read=20004 written=10005"  
"  \-\>  HashAggregate  (cost=23492.00..23496.20 rows=420 width=158) (actual time=462.701..462.717 rows=27.00 loops=1)"  
"        Group Key: s.song\_id"  
"        Batches: 1  Memory Usage: 48kB"  
"        Buffers: shared hit=104 read=20004 written=10005"  
"        \-\>  Nested Loop  (cost=495.90..23442.38 rows=9923 width=150) (actual time=8.730..454.750 rows=10040.00 loops=1)"  
"              Buffers: shared hit=104 read=20004 written=10005"  
"              \-\>  Bitmap Heap Scan on plays p  (cost=495.74..23189.92 rows=9923 width=4) (actual time=8.541..439.399 rows=10040.00 loops=1)"  
"                    Recheck Cond: (user\_id \= 1)"  
"                    Filter: ((played\_at \>= '2025-01-01 00:00:00'::timestamp without time zone) AND (played\_at \< '2026-01-01 00:00:00'::timestamp without time zone))"  
"                    Rows Removed by Filter: 10015"  
"                    Heap Blocks: exact=20002"  
"                    Buffers: shared hit=52 read=20002 written=10005"  
"                    \-\>  Bitmap Index Scan on idx\_plays\_user\_id  (cost=0.00..493.26 rows=19901 width=0) (actual time=3.729..3.729 rows=20055.00 loops=1)"  
"                          Index Cond: (user\_id \= 1)"  
"                          Index Searches: 1"  
"                          Buffers: shared hit=52"  
"              \-\>  Memoize  (cost=0.16..0.18 rows=1 width=150) (actual time=0.001..0.001 rows=1.00 loops=10040)"  
"                    Cache Key: p.track\_id"  
"                    Cache Mode: logical"  
"                    Hits: 10013  Misses: 27  Evictions: 0  Overflows: 0  Memory Usage: 3kB"  
"                    Buffers: shared hit=52 read=2"  
"                    \-\>  Index Scan using songs\_pkey on songs s  (cost=0.15..0.17 rows=1 width=150) (actual time=0.009..0.009 rows=1.00 loops=27)"  
"                          Index Cond: (song\_id \= p.track\_id)"  
"                          Index Searches: 27"  
"                          Buffers: shared hit=52 read=2"  
"Planning:"  
"  Buffers: shared hit=33 read=9 dirtied=3"  
"Planning Time: 8.493 ms"  
"Execution Time: 465.355 ms"

**– AFTER COMPOSITE ON USERS AND DATE \+ INCLUDE**

CREATE INDEX idx\_plays\_user\_and\_date\_includ\_track  
ON plays (user\_id, played\_at)  
INCLUDE (track\_id);

"Sort  (cost=541.58..542.63 rows=420 width=158) (actual time=10.642..10.647 rows=27.00 loops=1)"  
"  Sort Key: (count(\*)) DESC, s.song\_id"  
"  Sort Method: quicksort  Memory: 26kB"  
"  Buffers: shared hit=2 read=52"  
"  \-\>  HashAggregate  (cost=519.08..523.28 rows=420 width=158) (actual time=10.607..10.620 rows=27.00 loops=1)"  
"        Group Key: s.song\_id"  
"        Batches: 1  Memory Usage: 48kB"  
"        Buffers: shared hit=2 read=52"  
"        \-\>  Hash Join  (cost=19.88..469.46 rows=9923 width=150) (actual time=0.290..7.731 rows=10040.00 loops=1)"  
"              Hash Cond: (p.track\_id \= s.song\_id)"  
"              Buffers: shared hit=2 read=52"  
"              \-\>  Index Only Scan using idx\_plays\_user\_and\_date\_includ\_track on plays p  (cost=0.43..423.70 rows=9923 width=4) (actual time=0.227..4.116 rows=10040.00 loops=1)"  
"                    Index Cond: ((user\_id \= 1\) AND (played\_at \>= '2025-01-01 00:00:00'::timestamp without time zone) AND (played\_at \< '2026-01-01 00:00:00'::timestamp without time zone))"  
"                    Heap Fetches: 0"  
"                    Index Searches: 1"  
"                    Buffers: shared hit=1 read=52"  
"              \-\>  Hash  (cost=14.20..14.20 rows=420 width=150) (actual time=0.047..0.049 rows=27.00 loops=1)"  
"                    Buckets: 1024  Batches: 1  Memory Usage: 10kB"  
"                    Buffers: shared hit=1"  
"                    \-\>  Seq Scan on songs s  (cost=0.00..14.20 rows=420 width=150) (actual time=0.025..0.032 rows=27.00 loops=1)"  
"                          Buffers: shared hit=1"  
"Planning:"  
"  Buffers: shared hit=25 read=4"  
"Planning Time: 4.769 ms"  
"Execution Time: 10.784 ms"
