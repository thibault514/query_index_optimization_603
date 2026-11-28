**QUERY B:**

Final Query:  
EXPLAIN (ANALYZE, BUFFERS)  
SELECT a.account\_id, a.name,  
       ROUND(SUM(p.play\_duration\_seconds) / 60.0, 1\) AS minutes  
FROM   accounts a  
JOIN   plays p ON p.user\_id \= a.account\_id  
WHERE  p.played\_at BETWEEN '2025-12-01' AND '2025-12-31'  
GROUP  BY a.account\_id, a.name  
ORDER  BY minutes DESC NULLS LAST, a.account\_id ASC  
LIMIT  20;

*The performance was improved by modifying the query (removing the function) AND adding an index:*

| Starting Point | cost \= 51,860 |
| :---- | :---- |
| *Removed the Date function* WHERE  DATE(p.played\_at) BETWEEN '2025-12-01' AND '2025-12-31' was simply adjusted to WHERE  p.played\_at BETWEEN '2025-12-01' AND '2025-12-31'  | cost \= 31,079                       1.65x faster than original |
| *Create a composite index, with the track\_id attribute:* CREATE INDEX idx\_plays\_played\_include\_seconds ON plays (played\_at) INCLUDE (user\_id, play\_duration\_seconds); | cost \= 9031                             6x faster than original |

How I knew where to improve performance

* Before any changes  
  * Parallel Seq Scan on plays p  
    * with \~41,000 rows and 3 loops  
  * Seq Scan on accounts a  
    * with \~50,000 rows and 3 loops  
* After removing the data function that bypasses the index  
  * Bitmap Heap Scan on plays p  
  * Bitmap Index Scan on idx\_plays\_played\_at   
  * Seq Scan on accounts a  
    * on 50,000 rows  
* Adding create an index with includes the user\_id and the duration as attributes  
  * Index Only Scan using idx\_plays\_played\_include\_seconds on plays p  
  * Seq Scan on accounts a   
    * still on 50,000 rows  
    * but since we’re RANKING accounts, not looking them up directly, there’s no way to avoid this unfortunately

## Reasoning and Summary
* The function Date() on played_at completely side-steps the initial indexes that were created on Played At.
  * Simply removing that improves performance
* By "improving" an existence index on Played_at with the "included attributes" of user_id and the duration-in-seconds, we improved performance 6x relative to the first pass!


--------- APPENDIX QUERY B ---------------------------------------------


**PART B**  
**Before any changes**  
"Limit  (cost=51860.35..51860.40 rows=20 width=50) (actual time=454.485..454.604 rows=20.00 loops=1)"  
"  Buffers: shared hit=13202 read=10292"  
"  \-\>  Sort  (cost=51860.35..51897.86 rows=15001 width=50) (actual time=454.480..454.597 rows=20.00 loops=1)"  
"        Sort Key: (round(((sum(p.play\_duration\_seconds))::numeric / 60.0), 1)) DESC NULLS LAST, a.account\_id"  
"        Sort Method: top-N heapsort  Memory: 27kB"  
"        Buffers: shared hit=13202 read=10292"  
"        \-\>  HashAggregate  (cost=51198.66..51461.18 rows=15001 width=50) (actual time=414.364..438.126 rows=41767.00 loops=1)"  
"              Group Key: a.account\_id"  
"              Batches: 1  Memory Usage: 3353kB"  
"              Buffers: shared hit=13202 read=10292"  
"              \-\>  Gather  (cost=2632.27..51123.66 rows=15001 width=22) (actual time=86.428..353.266 rows=122930.00 loops=1)"  
"                    Workers Planned: 2"  
"                    Workers Launched: 2"  
"                    Buffers: shared hit=13202 read=10292"  
"                    \-\>  Hash Join  (cost=1632.27..48623.56 rows=6250 width=22) (actual time=47.694..291.701 rows=40976.67 loops=3)"  
"                          Hash Cond: (p.user\_id \= a.account\_id)"  
"                          Buffers: shared hit=13202 read=10292"  
"                          \-\>  Parallel Seq Scan on plays p  (cost=0.00..46974.88 rows=6250 width=8) (actual time=0.969..219.391 rows=40976.67 loops=3)"  
"                                Filter: ((date(played\_at) \>= '2025-12-01'::date) AND (date(played\_at) \<= '2025-12-31'::date))"  
"                                Rows Removed by Filter: 959099"  
"                                Buffers: shared hit=11681 read=10292"  
"                          \-\>  Hash  (cost=1007.12..1007.12 rows=50012 width=18) (actual time=46.388..46.389 rows=50012.00 loops=3)"  
"                                Buckets: 65536  Batches: 1  Memory Usage: 2994kB"  
"                                Buffers: shared hit=1521"  
"                                \-\>  Seq Scan on accounts a  (cost=0.00..1007.12 rows=50012 width=18) (actual time=0.621..19.897 rows=50012.00 loops=3)"  
"                                      Buffers: shared hit=1521"  
"Planning:"  
"  Buffers: shared hit=14"  
"Planning Time: 1.600 ms"  
"Execution Time: 456.293 ms"

**– after changing the date function in the query**  
"Limit  (cost=31079.07..31079.12 rows=20 width=50) (actual time=406.008..406.015 rows=20.00 loops=1)"  
"  Buffers: shared hit=603 read=22149"  
"  \-\>  Sort  (cost=31079.07..31204.10 rows=50012 width=50) (actual time=406.004..406.008 rows=20.00 loops=1)"  
"        Sort Key: (round(((sum(p.play\_duration\_seconds))::numeric / 60.0), 1)) DESC NULLS LAST, a.account\_id"  
"        Sort Method: top-N heapsort  Memory: 27kB"  
"        Buffers: shared hit=603 read=22149"  
"        \-\>  HashAggregate  (cost=28873.06..29748.27 rows=50012 width=50) (actual time=370.205..394.958 rows=41767.00 loops=1)"  
"              Group Key: a.account\_id"  
"              Batches: 1  Memory Usage: 3353kB"  
"              Buffers: shared hit=603 read=22149"  
"              \-\>  Hash Join  (cost=4183.43..28272.70 rows=120071 width=22) (actual time=89.268..297.458 rows=122930.00 loops=1)"  
"                    Hash Cond: (p.user\_id \= a.account\_id)"  
"                    Buffers: shared hit=603 read=22149"  
"                    \-\>  Bitmap Heap Scan on plays p  (cost=2551.16..26325.22 rows=120071 width=8) (actual time=37.904..150.199 rows=122930.00 loops=1)"  
"                          Recheck Cond: ((played\_at \>= '2025-12-01 00:00:00'::timestamp without time zone) AND (played\_at \<= '2025-12-31 00:00:00'::timestamp without time zone))"  
"                          Heap Blocks: exact=21906"  
"                          Buffers: shared hit=96 read=22149"  
"                          \-\>  Bitmap Index Scan on idx\_plays\_played\_at  (cost=0.00..2521.14 rows=120071 width=0) (actual time=30.373..30.373 rows=122930.00 loops=1)"  
"                                Index Cond: ((played\_at \>= '2025-12-01 00:00:00'::timestamp without time zone) AND (played\_at \<= '2025-12-31 00:00:00'::timestamp without time zone))"  
"                                Index Searches: 1"  
"                                Buffers: shared hit=2 read=337"  
"                    \-\>  Hash  (cost=1007.12..1007.12 rows=50012 width=18) (actual time=50.849..50.850 rows=50012.00 loops=1)"  
"                          Buckets: 65536  Batches: 1  Memory Usage: 2994kB"  
"                          Buffers: shared hit=507"  
"                          \-\>  Seq Scan on accounts a  (cost=0.00..1007.12 rows=50012 width=18) (actual time=0.095..20.558 rows=50012.00 loops=1)"  
"                                Buffers: shared hit=507"  
"Planning:"  
"  Buffers: shared hit=21"  
"Planning Time: 2.325 ms"  
"Execution Time: 409.297 ms"

**– after adding an index with an  INCLUDES on user\_id and duration**

CREATE INDEX idx\_plays\_played\_include\_seconds  
ON plays (played\_at)  
INCLUDE (user\_id, play\_duration\_seconds);

"Limit  (cost=9031.69..9031.74 rows=20 width=50) (actual time=210.112..210.121 rows=20.00 loops=1)"  
"  Buffers: shared hit=510 read=479"  
"  \-\>  Sort  (cost=9031.69..9156.72 rows=50012 width=50) (actual time=210.109..210.116 rows=20.00 loops=1)"  
"        Sort Key: (round(((sum(p.play\_duration\_seconds))::numeric / 60.0), 1)) DESC NULLS LAST, a.account\_id"  
"        Sort Method: top-N heapsort  Memory: 27kB"  
"        Buffers: shared hit=510 read=479"  
"        \-\>  HashAggregate  (cost=6825.68..7700.89 rows=50012 width=50) (actual time=162.877..196.544 rows=41767.00 loops=1)"  
"              Group Key: a.account\_id"  
"              Batches: 1  Memory Usage: 3353kB"  
"              Buffers: shared hit=510 read=479"  
"              \-\>  Hash Join  (cost=1632.70..6225.33 rows=120071 width=22) (actual time=14.417..109.904 rows=122930.00 loops=1)"  
"                    Hash Cond: (p.user\_id \= a.account\_id)"  
"                    Buffers: shared hit=510 read=479"  
"                    \-\>  Index Only Scan using idx\_plays\_played\_include\_seconds on plays p  (cost=0.43..4277.85 rows=120071 width=8) (actual time=0.438..34.358 rows=122930.00 loops=1)"  
"                          Index Cond: ((played\_at \>= '2025-12-01 00:00:00'::timestamp without time zone) AND (played\_at \<= '2025-12-31 00:00:00'::timestamp without time zone))"  
"                          Heap Fetches: 0"  
"                          Index Searches: 1"  
"                          Buffers: shared hit=3 read=479"  
"                    \-\>  Hash  (cost=1007.12..1007.12 rows=50012 width=18) (actual time=13.847..13.850 rows=50012.00 loops=1)"  
"                          Buckets: 65536  Batches: 1  Memory Usage: 2994kB"  
"                          Buffers: shared hit=507"  
"                          \-\>  Seq Scan on accounts a  (cost=0.00..1007.12 rows=50012 width=18) (actual time=0.017..5.586 rows=50012.00 loops=1)"  
"                                Buffers: shared hit=507"  
"Planning:"  
"  Buffers: shared hit=34 read=9"  
"Planning Time: 3.309 ms"  
"Execution Time: 211.691 ms"  
