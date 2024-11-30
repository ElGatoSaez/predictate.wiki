Borrar duplicados:
```
DELETE FROM records WHERE id NOT IN (     SELECT MIN(id)     FROM (SELECT * FROM records) AS temp     GROUP BY award_category_id, film_id, person_id, type, source );
```