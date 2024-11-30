# award_categories
```mysql> SELECT * FROM award_categories;
+----+----------+-------------+
| id | award_id | category_id |
+----+----------+-------------+
|  1 |        1 |           2 |
|  2 |        1 |          19 |
|  3 |        1 |          20 |
|  4 |        1 |           1 |
+----+----------+-------------+
```

# awards
```mysql> SELECT * FROM awards;
+----+---------------+------+-------------+
| id | name          | year | description |
+----+---------------+------+-------------+
|  1 | Gotham Awards | 2025 | NULL        |
+----+---------------+------+-------------+
1 row in set (0.00 sec)
```
# categories
Las primeras 24 categorías corresponden a las categorías de los Academy Awards.
Si se añaden más corresponderán a aquellas propias de los premios. 
TODO: saber cuáles son oscars

```mysql> SELECT * FROM categories;
+----+---------------------------------+
| id | name                            |
+----+---------------------------------+
|  1 | Best Picture                    |
|  2 | Best Director                   |
|  3 | Best Actor                      |
|  4 | Best Actress                    |
|  5 | Best Cinematography             |
|  6 | Best Production Design          |
|  7 | Best Adapted Screenplay         |
|  8 | Best Sound                      |
|  9 | Best Animated Short Film        |
| 10 | Best Live Action Short Film     |
| 11 | Best Film Editing               |
| 12 | Best Original Score             |
| 13 | Best Original Song              |
| 14 | Best Supporting Actor           |
| 15 | Best Supporting Actress         |
| 16 | Best Visual Effects             |
| 17 | Best Original Screenplay        |
| 18 | Best Documentary Short Film     |
| 19 | Best Documentary Feature Film   |
| 20 | Best International Feature Film |
| 21 | Best Costume Design             |
| 22 | Best Makeup and Hairstyling     |
| 23 | Best Animated Feature Film      |
| 24 | Best Casting                    |
+----+---------------------------------+
24 rows in set (0.00 sec)
```
# films
```mysql> SELECT * FROM films;
+----+--------------------------------+
| id | title                          |
+----+--------------------------------+
|  1 | Anora                          |
|  2 | All We Imagine as Light        |
+----+--------------------------------+
```
# people
```mysql> SELECT * FROM people;
+----+-----------------+----------+
| id | name            | role     |
+----+-----------------+----------+
|  1 | Sean Baker      | director |
|  2 | Payal Kapadia   | director |
|  3 | Guan Hu         | director |
|  4 | Jane Schoenbrun | director |
|  5 | RaMell Ross     | director |
+----+-----------------+----------+
5 rows in set (0.00 sec)

mysql> DESCRIBE people;
+-------+--------------------------------------------+------+-----+---------+----------------+
| Field | Type                                       | Null | Key | Default | Extra          |
+-------+--------------------------------------------+------+-----+---------+----------------+
| id    | int                                        | NO   | PRI | NULL    | auto_increment |
| name  | varchar(255)                               | NO   |     | NULL    |                |
| role  | enum('director','actor','actress','other') | NO   |     | NULL    |                |
+-------+--------------------------------------------+------+-----+---------+----------------+
3 rows in set (0.00 sec)
```
# records
```
mysql> SELECT * FROM records;
+----+-------------------+---------+-----------+------------+---------------+-----------+----------------+
| id | award_category_id | film_id | person_id | type       | source        | predice_a | predicted_rank |
+----+-------------------+---------+-----------+------------+---------------+-----------+----------------+
|  1 |                 1 |       1 |         1 | nomination | Gotham Awards |      NULL |           NULL |
|  2 |                 1 |       2 |         2 | nomination | Gotham Awards |      NULL |           NULL |
|  4 |                 1 |       3 |         3 | nomination | Gotham Awards |      NULL |           NULL |
|  5 |                 1 |       4 |         4 | nomination | Gotham Awards |      NULL |           NULL |
|  6 |                 1 |       5 |         5 | nomination | Gotham Awards |      NULL |           NULL |
| 17 |                 2 |       6 |      NULL | nomination | Gotham Awards |      NULL |           NULL |
| 18 |                 2 |       7 |      NULL | nomination | Gotham Awards |      NULL |           NULL |

mysql> DESCRIBE records;
+-------------------+------------------------------------------+------+-----+---------+----------------+
| Field             | Type                                     | Null | Key | Default | Extra          |
+-------------------+------------------------------------------+------+-----+---------+----------------+
| id                | int                                      | NO   | PRI | NULL    | auto_increment |
| award_category_id | int                                      | NO   | MUL | NULL    |                |
| film_id           | int                                      | YES  | MUL | NULL    |                |
| person_id         | int                                      | YES  | MUL | NULL    |                |
| type              | enum('nomination','winner','prediction') | NO   |     | NULL    |                |
| source            | varchar(255)                             | NO   |     | NULL    |                |
| predice_a         | int                                      | YES  | MUL | NULL    |                |
| predicted_rank    | tinyint                                  | YES  |     | NULL    |                |
+-------------------+------------------------------------------+------+-----+---------+----------------+
8 rows in set (0.00 sec)
```

## Utilidades
```SELECT 
    r.id,
    c.name AS category_name,
    f.title AS film_title,
    p.name AS person_name,
    r.type,
    r.source,
    a.name AS predicted_award_name,
    r.predicted_rank
FROM records r
LEFT JOIN award_categories ac ON r.award_category_id = ac.id
LEFT JOIN categories c ON ac.category_id = c.id
LEFT JOIN films f ON r.film_id = f.id
LEFT JOIN people p ON r.person_id = p.id
LEFT JOIN awards a ON r.predice_a = a.id;
```
traduce a
```
+----+---------------------------------+--------------------------------+-----------------+------------+---------------+----------------------+----------------+
| id | category_name                   | film_title                     | person_name     | type       | source        | predicted_award_name | predicted_rank |
+----+---------------------------------+--------------------------------+-----------------+------------+---------------+----------------------+----------------+
|  1 | Best Director                   | Anora                          | Sean Baker      | nomination | Gotham Awards | NULL                 |           NULL |
|  2 | Best Director                   | All We Imagine as Light        | Payal Kapadia   | nomination | Gotham Awards | NULL                 |           NULL |
|  4 | Best Director                   | Black Dog                      | Guan Hu         | nomination | Gotham Awards | NULL                 |           NULL |
|  5 | Best Director                   | I Saw the TV Glow              | Jane Schoenbrun | nomination | Gotham Awards | NULL                 |           NULL |
|  6 | Best Director                   | Nickel Boys                    | RaMell Ross     | nomination | Gotham Awards | NULL                 |           NULL |
| 17 | Best Documentary Feature Film   | Dahomey                        | NULL            | nomination | Gotham Awards | NULL                 |           NULL |
| 18 | Best Documentary Feature Film   | Intercepted                    | NULL            | nomination | Gotham Awards | NULL  
```
