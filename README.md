---
title: "1.7 SQL pour la Data - Sous-requêtes et vues"
description: "Structure tes requêtes SQL complexes grâce aux sous-requêtes, à la clause WITH et aux vues."
show_toc: true
---

## Introduction

Tu as déjà appris à créer des bases de données, à les interroger avec des requêtes simples et à utiliser les jointures. Lorsque tes requêtes deviennent complexes, les sous-requêtes et les vues sont des outils essentiels pour maintenir ton code SQL lisible et efficace.

**Analogie** :  
Si les requêtes SQL simples sont comme des phrases, les sous-requêtes et les vues sont comme des paragraphes et des chapitres bien organisés qui rendent ton histoire SQL plus claire et plus facile à comprendre.
{:.alert-info}

Avec toutes les connaissances que tu as acquises sur SQL à ce stade, tu maîtrises déjà bien comment sélectionner, agréger, filtrer, ordonner et effectuer des jointures. Très souvent, pour récupérer des informations dans une base de données, tu devras écrire des requêtes qui enchaînent plusieurs instructions au point d'arriver à quelque chose de très long et très complexe.

**POINT IMPORTANT !** :  
**Des requêtes SQL trop longues et mal structurées deviennent rapidement difficiles à lire, à comprendre et à maintenir, même pour leur auteur quelques semaines plus tard !**
{:.alert-warning}

Pour éviter ce problème, il est essentiel de structurer tes requêtes en blocs logiques clairement identifiables. Les sous-requêtes et les vues sont deux outils puissants qui te permettent d'y parvenir.

## Objectifs

- ✅ Comprendre et utiliser les sous-requêtes pour structurer tes requêtes complexes
- ✅ Comprendre et utiliser les vues pour créer des tables virtuelles réutilisables
- ✅ Améliorer la lisibilité et la maintenance de tes requêtes SQL

## Pré-requis

Avoir validé la ressource suivante :

[Voir la ressource "1.6 SQL pour la Data - Les jointures"](https://simplonco.github.io/data-1-6-sql-pour-la-data-les-jointures/)

## Les Sous-requêtes : Des requêtes dans les requêtes

### Définition et caractéristiques

Une sous-requête (ou requête imbriquée) est une requête SQL exécutée à l'intérieur d'une autre requête SQL.  
C'est comme si tu demandais à SQL de résoudre un problème avant d'utiliser sa solution dans un problème plus large.

**Exemple** :

![](images/schema-sous-requete.png)

**Caractéristiques des sous-requêtes** :
{:.alert-info}

- Elles sont toujours délimitées par des parenthèses
- Elles commencent généralement par une instruction SELECT
- Elles sont exécutées en premier, avant la requête principale
- Leur résultat est utilisé dans la requête principale
{:.alert-info}

**Exemple de base** :  
Imaginons que nous voulons trouver les noms de tous les clients qui ont acheté un produit dont le prix est supérieur à 500€ dans notre base de données `sales_db` :

```sql
SELECT 
   firstname, 
   lastname
FROM 
   customer
WHERE 
   id IN ( -- 3. requête principale avec la condition que id de la table customer soit identique à customer_id de la table sale.
          SELECT customer_id
          FROM sale
          WHERE id IN ( -- 2. renvoie les sale_id de la table sale_product en fonction de product_id (première sous-requête).
                  SELECT 
                     sale_id
                  FROM 
                     sale_product
                  WHERE 
                     product_id IN ( -- 1. retourne les id de la table product dont le prix est strictement supérieur à 500. 
                                SELECT 
                                   id
                                FROM 
                                   product
                                WHERE 
                                   price > 500
                                   )
                    )                    
);
```

Cette requête illustre l'imbrication de plusieurs sous-requêtes pour obtenir un résultat complexe.

Résultat de la requête :

![](images/resultat-clients-produits-plus-500.png)

**Pourquoi utiliser des sous-requêtes ?**
{:.alert-info}

- Pour **structurer** des requêtes complexes pour qu’elles soient plus lisibles.
- Pour **calculer des résultats intermédiaires** (comme des agrégats) avant de filtrer ou de sélectionner dans la requête principale.
- Parfois, pour **remplacer des jointures** dans des cas spécifiques (même si, côté performances, une jointure est souvent plus rapide).
{:.alert-info}

### Les différents types de sous-requêtes

Les sous-requêtes peuvent retourner différents types de résultats :

#### 1. Sous-requête scalaire (une seule valeur)

**Sous-requête scalaire** :
{:.alert-info}

- Retourne exactement une valeur (une ligne, une colonne)
- souvent utilisée avec des opérateurs de comparaison `=`, `<`, `>` : renvoie une unique valeur pour une comparaison directe.
{:.alert-info}

**Exemple** : Trouver le client qui a fait le premier achat

```sql
SELECT 
   firstname, 
   lastname
FROM 
   customer
WHERE 
   id = (
         SELECT 
            customer_id
         FROM 
            sale
         ORDER BY 
            sale_date ASC
         LIMIT 1
);
```

Résultat attendu :

![](images/resultat-sous-requete-scalaire.png)

#### 2. Sous-requête colonne (plusieurs valeurs)

**Sous-requête colonne** :
{:.alert-info}

- Retourne plusieurs valeurs d'une même colonne
- opérateurs couramment utilisés `IN`, `NOT IN`, `ANY`, `ALL` : pour vérifier qu'une valeur appartient à l'ensemble des résultats d'une sous-requête qui renvoie plusieurs valeurs
- `EXISTS` : pour déterminer si la sous-requête renvoie au moins une ligne.
{:.alert-info}

**Exemple** : Trouver tous les clients qui ont acheté des produits de la catégorie "Composants PC"

```sql
SELECT 
   firstname, 
   lastname
FROM 
   customer
WHERE 
   id IN (
      SELECT 
         customer_id
      FROM 
         sale
      WHERE 
         id IN (
            SELECT 
               sale_id
            FROM 
               sale_product
            WHERE 
               product_id IN (
                          SELECT 
                             id
                          FROM 
                             product
                          WHERE 
                             category_id = (
                                        SELECT 
                                           id
                                        FROM 
                                           category
                                        WHERE 
                                           category_name = 'Composants PC'
                                          )
                            )
               )
);
```

Résultat :

![](images/resultat-sous-requete-colonne.png)

#### 3. Sous-requête table (plusieurs colonnes)

**Sous-requête table** :
{:.alert-info}

- Retourne plusieurs colonnes et plusieurs lignes
- Utilisée dans la clause FROM comme source de données
{:.alert-info}

**Exemple** : Calculer le montant total des achats par client

```sql
SELECT 
   c.firstname, 
   c.lastname, 
   t.total_spent
FROM 
   customer c
JOIN (
      SELECT 
         s.customer_id, 
         SUM(p.price * sp.quantity) AS total_spent
      FROM 
         sale s
      JOIN 
         sale_product sp 
            ON s.id = sp.sale_id
      JOIN 
         product p 
            ON sp.product_id = p.id
      GROUP BY 
         s.customer_id
) t 
   ON c.id = t.customer_id
ORDER BY t.total_spent DESC;
```

Résultat de la sous-requête table

![](images/resultat-sous-requete-table.png)

### Sous-requêtes vs Jointures

Les sous-requêtes et les jointures peuvent souvent résoudre les mêmes problèmes, mais de façons différentes. Cependant les jointures sont en général plus rapides à exécuter par la machine.

**Version avec jointure** :

```sql
SELECT 
   DISTINCT p.product_name AS product_name
FROM 
   product p
JOIN 
   sale_product sp 
      ON p.id = sp.product_id
WHERE 
   sp.quantity > 3
ORDER BY 
   product_name;
```

**Version avec sous-requête** :

```sql
SELECT 
   product_name
FROM 
   product
WHERE 
   id IN (
          SELECT 
             product_id
          FROM 
             sale_product
          WHERE 
             quantity > 3
        )
ORDER BY
   product_name;
```

Résultat identique quelle que soit la version :

![](images/resultat-jointure-vs-sous-requete.png)

**Exemples de sous-requêtes bien expliqués**

[https://www.sqltutorial.org/sql-subquery](https://www.sqltutorial.org/sql-subquery)
{:.alert-info}

### La clause `WITH` : Nommer tes sous-requêtes

La clause `WITH` (aussi appelée Common Table Expression ou CTE) est une fonctionnalité puissante de SQL qui te permet de définir et de nommer des sous-requêtes temporaires. Ces sous-requêtes peuvent ensuite être référencées plusieurs fois dans ta requête principale, ce qui améliore la lisibilité et la maintenabilité de ton code. Elle agit comme une vue temporaire accessible uniquement dans le contexte de la requête qui la définit.

![](images/requete-avec-with.png)

La sous-requête `WITH` retourne tous les produits distincts.  
Quant à la principale, elle ne sélectionne que les produits distincts dont le prix unitaire est supérieur à 500.

Même requête sans utiliser le `WITH`, la sous-requête se trouve imbriquée dans la principale

![](images/requete-sans-with.png)

**Quand choisir les sous-requêtes ?**
{:.alert-warning}

- Les jointures sont généralement plus performantes pour de grands volumes de données
- Les sous-requêtes peuvent être plus lisibles pour certaines logiques complexes
- Le plan d'exécution est optimisé par le SGBD, donc les performances peuvent varier
{:.alert-warning}

**Dans quelles clauses peut-on utiliser les sous-requêtes ?**
{:.alert-warning}

- Les sous-requêtes sont souvent présentes dans la clause WHERE, mais on peut également les placer dans les clauses `SELECT`, `FROM`, et `HAVING`.
{:.alert-warning}

**Nommer des sous-requêtes avec la clause WITH**

[https://learnsql.com/blog/what-is-with-clause-sql](https://learnsql.com/blog/what-is-with-clause-sql)
{:.alert-info}

## Les Vues : Des tables virtuelles

Tout comme les sous-requêtes, les vues permettent d'organiser et structurer les requêtes. Toutefois, la particularité des vues c'est qu'elles permettent de créer des tables virtuelles qu'on va ensuite pouvoir utiliser dans une autre requête. Elle ne stocke pas physiquement les données, mais permet d'y accéder comme s'il s'agissait d'une table réelle.

**Analogie** :  
Une vue est comme une liste de lecture dans un service de streaming musical. Elle ne contient pas réellement les chansons, mais offre un accès organisé à une sélection de chansons qui répondent à certains critères.
{:.alert-info}

### Définition et caractéristiques

Une vue est une table virtuelle basée sur le résultat d'une requête SQL.  
Elle n'existe pas physiquement dans la base de données mais se comporte comme une table normale dans les requêtes.

**Syntaxe de base** :

```sql
CREATE VIEW nom_de_la_vue AS (
                              SELECT ...
                              FROM ...
                              WHERE ...
);
```

**Caractéristiques des vues** :
{:.alert-info}

- Elles stockent une requête, pas des données
- Elles sont recalculées à chaque utilisation (données toujours à jour)
- Elles peuvent être utilisées comme des tables normales dans les requêtes
- Elles simplifient les requêtes complexes et répétitives
{:.alert-info}

### Création et utilisation de la vue

Pour créer une vue, on utilise la commande `CREATE VIEW` suivie du nom souhaité pour la vue, puis `AS` suivi de la requête SQL qui définit la vue.

Exemple : Créer une vue qui liste tous les produits en rupture de stock (moins de 30 unités)

![](images/vue-produits-rupture-stock.png)

### Vues avec jointures

Les vues peuvent inclure des jointures, des agrégations et d'autres opérations complexes.

Exemple : Créer une vue qui montre le total des ventes par catégorie de produit

```sql
CREATE VIEW sales_by_category AS (
                                  SELECT 
                                     c.category_name,
                                     SUM(p.price * sp.quantity) AS total_sales,
                                     COUNT(DISTINCT s.id) AS number_of_orders
                                  FROM 
                                     category c
                                  JOIN 
                                     product p 
                                        ON c.id = p.category_id
                                  JOIN 
                                     sale_product sp ON p.id = sp.product_id
                                  JOIN 
                                     sale s ON sp.sale_id = s.id
                                  GROUP BY 
                                     c.id, c.category_name
);

-- Utilisation de la vue
SELECT 
   * 
FROM 
   sales_by_category
ORDER BY 
   total_sales DESC;
```

Résultat :

![](images/resultat-vue-ventes-par-categorie.png)

**À QUOI SERVENT LES VUES ?**
{:.alert-info}

Les vues offrent plusieurs avantages :
{:.alert-info}

- **Simplification** : Elles permettent de masquer la complexité des requêtes
- **Sécurité** : Elles peuvent limiter l'accès à certaines colonnes ou lignes
- **Cohérence** : Elles garantissent que tous les utilisateurs travaillent avec les mêmes définitions
- **Réutilisabilité** : Une vue complexe peut être réutilisée facilement
{:.alert-info}

## Différences entre sous-requêtes et vues

Bien que similaires en apparence, les vues et les sous-requêtes ont des usages différents :

**Vues vs Sous-requêtes** :
{:.alert-warning}

- Une vue est stockée dans la base de données et réutilisable
- Une sous-requête est définie à l'intérieur d'une requête spécifique
- Une vue peut être utilisée comme une table dans n'importe quelle requête
- Une sous-requête est limitée à la requête dans laquelle elle est définie
{:.alert-warning}

## Quiz

{% capture quiz_data %}
[{"question": "Quelle affirmation est correcte concernant les sous-requêtes ?", "options": ["Une sous-requête est toujours exécutée après la requête principale", "Une sous-requête peut être utilisée dans les clauses SELECT, FROM et WHERE", "Une sous-requête est toujours plus rapide qu'une jointure", "Une sous-requête ne peut retourner qu'une seule colonne"], "correct": 1}, {"question": "Quel est l'avantage principal d'une vue par rapport à une sous-requête ?", "options": ["Les vues sont toujours plus rapides que les sous-requêtes", "Les vues permettent de modifier les données sous-jacentes", "Les vues sont stockées dans la base de données et peuvent être réutilisées dans plusieurs requêtes", "Les vues créent des copies physiques des données pour un accès plus rapide"], "correct": 2}, {"question": "Quelle commande SQL permet de créer une vue ?", "options": ["MAKE VIEW", "INSERT VIEW", "CREATE VIEW", "DEFINE VIEW"], "correct": 2}, {"question": "Quand une sous-requête retourne plusieurs lignes, quel opérateur ne peut PAS être utilisé ?", "options": ["IN", "ANY", "ALL", "="], "correct": 3}, {"question": "Quelle affirmation est FAUSSE concernant les vues ?", "options": ["Les vues peuvent être basées sur d'autres vues", "Les vues sont mises à jour automatiquement quand les données des tables sous-jacentes changent", "Les vues créent une copie physique des données dans la base de données", "Les vues peuvent être supprimées avec la commande DROP VIEW"], "correct": 2}, {"question": "Quelle est la différence entre une Common Table Expression (WITH) et une vue ?", "options": ["Il n'y a aucune différence", "Les vues sont toujours plus performantes", "Une CTE existe uniquement pendant l'exécution de la requête, tandis qu'une vue persiste dans la base de données", "Une CTE peut utiliser des jointures mais pas une vue"], "correct": 2}, {"question": "Quelle clause SQL est incorrecte dans la définition d'une vue ?", "options": ["SELECT", "FROM", "WHERE", "VALUES"], "correct": 3}, {"question": "Dans quel cas utiliseriez-vous plutôt une sous-requête qu'une jointure ?", "options": ["Quand vous avez besoin de données provenant de plusieurs tables", "Quand vous travaillez avec de très grandes tables", "Quand vous avez besoin de filtrer les résultats basés sur des calculs agrégés (comme trouver des éléments au-dessus de la moyenne)", "Dans tous les cas, les jointures sont toujours préférables"], "correct": 2}, {"question": "Quel type de sous-requête retourne une seule valeur (une ligne, une colonne) ?", "options": ["Sous-requête scalaire", "Sous-requête de ligne", "Sous-requête de table", "Sous-requête vectorielle"], "correct": 0}, {"question": "Comment peut-on modifier une vue existante ?", "options": ["ALTER VIEW", "MODIFY VIEW", "CREATE OR REPLACE VIEW", "UPDATE VIEW"], "correct": 2}]
{% endcapture %}
{% include quiz.html data=quiz_data %}

**FÉLICITATIONS !** 🎉
{:.alert-info}

Tu as maintenant appris à structurer tes requêtes SQL complexes grâce aux sous-requêtes et aux vues.
{:.alert-info}

Ces compétences sont essentielles pour :
{:.alert-info}

- Rendre ton code SQL plus lisible et maintenable
- Structurer tes analyses de données de manière logique
- Créer des blocs réutilisables pour éviter la répétition
- Simplifier l'accès aux données pour tes collègues
{:.alert-info}

Ces concepts avancés font partie de l'arsenal de tout bon Data Analyst et te seront très utiles dans tes futurs projets d'analyse de données.
{:.alert-info}

## Challenge : Utilisation des sous-requêtes et des vues

Dans ce challenge, tu vas travailler sur une base de données de films au format SQLite. Voici comment procéder :

1. Installe [DBeaver](https://dbeaver.io/download/), un outil de gestion de bases de données multi-plateformes
2. Télécharge la base [movies.sqlite](movies.sqlite)
3. Connecte-toi à cette base via DBeaver

**Utilise des sous-requêtes pour répondre aux questions 1 à 4**

- **1.** Affiche les titres et années de sortie des films qui ont une note supérieure à la note moyenne de tous les films.
- **2.** Affiche les titres des films réalisés par des directeurs qui ont dirigé plus de 3 films.
- **3.** Affiche les titres, années de sortie et directeurs des films sortis la même année que 'The Dark Knight'.
- **4. BONUS** : Utilise la clause `WITH` pour répondre à la question 3.

**Utilise des vues pour répondre aux questions 5 et 6**

- **5.** Crée une vue qui affiche pour chaque directeur, son nom, le nombre de films qu'il a réalisés et la note moyenne de ses films.
- **6.** Utilise la vue créée précédemment pour afficher les 3 directeurs ayant la meilleure note moyenne pour leurs films (avec au moins 3 films réalisés).

Pour rendre tes solutions encore meilleures :
{:.alert-info}

- Essaie d'utiliser les deux approches (sous-requêtes et jointures) pour chaque problème
- Compare la lisibilité et la performance de chaque solution
- Pense à nommer tes sous-requêtes avec WITH pour rendre ton code plus lisible
{:.alert-info}

### Critères de réussite

- Chacune de tes requêtes permet d'obtenir le résultat attendu
- Tu comprends la différence entre sous-requêtes et vues, et tu sais quand utiliser l'une ou l'autre

---

[Voir la solution](solution){:.alert-info}
