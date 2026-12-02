---
title: "1.7 SQL pour la Data - Sous-requêtes et vues - Solution"
description: "Structure tes requêtes SQL complexes grâce aux sous-requêtes, à la clause WITH et aux vues."
show_toc: true
parent: "1.7 SQL pour la Data - Sous-requêtes et vues"
---

Voici une solution pour chaque question du challenge, à exécuter sur la base `movies.sqlite`. Ce n'est pas la seule possible : si ta requête produit le même résultat, elle est tout aussi valable !

## Méthodologie

Pour chaque question, nous allons suivre une approche en trois étapes :

- **Partie 1** : extraire les informations de base nécessaires pour répondre à la question, en effectuant des sélections simples des données ;
- **Partie 2** : affiner ces résultats ou ajouter des calculs supplémentaires pour rendre l'information plus précise et pertinente ;
- **Partie 3** : combiner les deux premières étapes pour créer la requête finale qui répond directement à la question posée.

Cette dernière étape regroupe les résultats obtenus et présente la solution complète de manière concise et efficace.

## Q1

> Affiche les titres et années de sortie des films qui ont une note supérieure à la note moyenne de tous les films.

```sql
-- Partie 1 : Afficher les titres et les dates de sortie des films
SELECT original_title, release_date, vote_average
FROM movies;

-- Partie 2 : Afficher la moyenne des notes de tous les films
SELECT AVG(vote_average) AS average_all_movies
FROM movies;

-- Partie 3 : Code final : combiner les deux requêtes avec une sous-requête
SELECT original_title, release_date
FROM movies
WHERE vote_average > (
    SELECT AVG(vote_average)
    FROM movies
);
```

La sous-requête est **scalaire** : elle renvoie une seule valeur (la note moyenne, environ 6,1), que l'on compare avec `>`.

## Q2

> Affiche les titres des films réalisés par des directeurs qui ont dirigé plus de 3 films.

```sql
-- Partie 1 : Afficher les id des directeurs ayant plus que 3 films
SELECT director_id
FROM movies
GROUP BY director_id
HAVING COUNT(original_title) > 3;

-- Partie 2 : Liste des films
SELECT original_title
FROM movies;

-- Partie 3 : Code final : utilisation d'une sous-requête pour obtenir les films des directeurs ayant réalisé plus de 3 films
SELECT original_title
FROM movies
WHERE director_id IN (
    SELECT director_id
    FROM movies
    GROUP BY director_id
    HAVING COUNT(original_title) > 3
);
```

Cette fois, la sous-requête renvoie **plusieurs valeurs** (une colonne d'identifiants) : on utilise donc `IN` et non `=`.

## Q3

> Affiche les titres, années de sortie et directeurs des films sortis la même année que 'The Dark Knight'.

```sql
-- Partie 1 : Obtenir l'année de sortie de "The Dark Knight"
SELECT strftime('%Y', release_date) AS year_dark_knight
FROM movies
WHERE original_title = 'The Dark Knight';

-- Partie 2 : Afficher les films et leurs directeurs
SELECT original_title, release_date, directors.name
FROM movies
INNER JOIN directors ON movies.director_id = directors.id;

-- Partie 3 : Code final : méthode avec sous-requête
SELECT original_title, release_date, directors.name
FROM movies
INNER JOIN directors ON movies.director_id = directors.id
WHERE strftime('%Y', release_date) = (
    SELECT strftime('%Y', release_date)
    FROM movies
    WHERE original_title = 'The Dark Knight'
);
```

`strftime('%Y', release_date)` extrait l'année d'une date avec SQLite (avec MySQL, on utiliserait `YEAR(release_date)`).

## Q4 BONUS

> Utilise la clause `WITH` pour répondre à la question 3.

```sql
WITH darknight_year AS (
    -- CTE pour obtenir l'année de "The Dark Knight"
    SELECT strftime('%Y', release_date) AS year_dark_knight
    FROM movies
    WHERE original_title = 'The Dark Knight'
),
movie_info AS (
    -- CTE pour lister les films et leurs directeurs
    SELECT original_title, release_date, directors.name
    FROM movies
    INNER JOIN directors ON movies.director_id = directors.id
)
-- Sélectionner les films sortis la même année que "The Dark Knight"
SELECT original_title, release_date, name
FROM darknight_year, movie_info
WHERE year_dark_knight = strftime('%Y', release_date);
```

Pour t'entraîner, voici aussi les questions 1 et 2 réécrites avec `WITH` :

```sql
-- Q1 avec CTE
WITH avg_movie AS (
    -- Calculer la moyenne des notes des films
    SELECT AVG(vote_average) AS average_all_movies
    FROM movies
)
SELECT original_title, release_date
FROM movies, avg_movie
WHERE vote_average > avg_movie.average_all_movies;

-- Q2 avec CTE
WITH director_top_nbr_movie AS (
    -- CTE pour les directeurs ayant réalisé plus de 3 films
    SELECT directors.id, directors.name, COUNT(original_title) AS nbr_movie
    FROM movies
    INNER JOIN directors ON movies.director_id = directors.id
    GROUP BY directors.id, directors.name
    HAVING nbr_movie > 3
),
movie_director AS (
    -- CTE pour lister tous les films et leurs directeurs
    SELECT original_title, directors.id, directors.name
    FROM movies
    INNER JOIN directors ON movies.director_id = directors.id
)
-- Afficher les films réalisés par des directeurs ayant plus de 3 films
SELECT original_title
FROM movie_director
INNER JOIN director_top_nbr_movie
    ON movie_director.id = director_top_nbr_movie.id;
```

## Q5

> Crée une vue qui affiche pour chaque directeur, son nom, le nombre de films qu'il a réalisés et la note moyenne de ses films.

```sql
CREATE VIEW IF NOT EXISTS statistics_directors AS
SELECT directors.name, COUNT(original_title) AS nbr_movie, AVG(vote_average) AS movies_votes_average
FROM movies
INNER JOIN directors ON movies.director_id = directors.id
GROUP BY directors.name;

-- Sélectionner tous les résultats de la vue
SELECT * FROM statistics_directors;
```

`IF NOT EXISTS` évite une erreur si tu exécutes la requête une deuxième fois : la vue est déjà enregistrée dans la base.

## Q6

> Utilise la vue créée précédemment pour afficher les 3 directeurs ayant la meilleure note moyenne pour leurs films (avec au moins 3 films réalisés).

```sql
SELECT *
FROM statistics_directors
WHERE nbr_movie >= 3
ORDER BY movies_votes_average DESC
LIMIT 3;
```

Résultat : Hayao Miyazaki (8,05), Sergio Leone (8,0) et Christopher Nolan (7,8).
