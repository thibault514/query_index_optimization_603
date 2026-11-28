
** QUERY A:

Final query: no change

EXPLAIN (ANALYZE, BUFFERS)
SELECT s.song_id, s.title, COUNT(*) AS play_count
FROM   plays p
JOIN   songs s ON s.song_id = p.track_id
WHERE  p.user_id = 1
  AND  p.played_at >= '2025-01-01'
  AND  p.played_at <  '2026-01-01'
GROUP  BY s.song_id, s.title
ORDER  BY play_count DESC, s.song_id ASC
limit 20;

** The query was improved by adding indexes
Starting Point
  cost = 45,385

Created two individual indexes:
  CREATE INDEX idx_plays_user_id ON plays USING HASH (user_id);
  CREATE INDEX idx_plays_track_id ON plays USING HASH (track_id);
cost = 23,515                       2x faster than original

Create a composite index, with the track_id attribute:
  CREATE INDEX idx_plays_user_and_date_includ_track
  ON plays (user_id, played_at) 
  INCLUDE (track_id);
cost = 542                             9x faster than original


** How I made the performance faster:
Before any changes:
- Parallel Seq Scan on plays p
  - 3,346 rows and 3 loops which seems inefficient forcing the two indices on plays
  - Seq Scan on songs s was only on 27 rows, which is fine

After adding the 2 indices
- Bitmap Heap Scan on plays p
  - Still not an index-only scan
- Bitmap Index Scan on idx_plays_user_id > getting somewhere!

After adding the composite index
- Index Only Scan using idx_plays_user_and_date_includ_track on plays p > CORRECT Result
- Seq Scan on songs s
  - On only 27 rows with 1 loop → this sequential scan is efficient!

*** Summary:
The two first indexes did improve performance, but the presence of a Heap Scan instead of an index-only scan suggested there was still room for improvement.

Adding a composite index on user_id and played_at, with an INCLUDE term, increased performance 9x relative to the initial benchmark and generated an index only scan and a very efficient sequential scan on 27 rows.
