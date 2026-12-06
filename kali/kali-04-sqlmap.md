# 04 — SQLMap : tester l'injection SQL sur votre propre application

**Catégorie :** Sécurité web / bases de données · **Paquet Kali :** `sqlmap` (préinstallé) · **Version vérifiée :** 1.10.10 sur Kali 2026.3 · **Licence :** GPLv2 (open source)

## ملخص بالعربية
SQLMap يكتشف تلقائياً ثغرات حقن SQL في تطبيق ويب تملكه، ويبيّن لك قاعدة البيانات المتأثرة. استعمله فقط على مختبرك (DVWA) لتتعلم كيف تحمي موقعك من هذه الثغرة الشهيرة.

## ⚠️ Avertissement légal — à lire avant toute commande
SQLMap ne s'utilise **que sur une application que vous possédez ou que vous êtes autorisé par écrit à tester** (labo DVWA / Juice Shop en local). Lancer SQLMap contre un site réel sans autorisation est illégal : c'est une tentative d'accès non autorisé à une base de données, punie par la loi. Ce guide n'utilise que `http://127.0.0.1`.

## Ce que fait l'outil
SQLMap automatise la détection et l'exploitation des injections SQL : il repère les paramètres vulnérables d'une URL, identifie le système de base de données (MySQL, PostgreSQL…), liste les tables et montre quelles données seraient exposées. C'est l'outil de référence pour cette vulnérabilité, classée dans l'OWASP Top 10.

## Pour qui ?
- Débutants en sécurité web : comprendre concrètement ce qu'est une injection SQL.
- Développeurs : vérifier que leurs requêtes utilisent bien des paramètres préparés.
- Auditeurs : prouver l'impact d'une faille dans un rapport.

## Pourquoi le mettre en favori (star) ?
SQLMap est dans le `kali-tools-top10` officiel et c'est l'outil le plus cité quand on parle d'injection SQL. Un guide francophone, orienté labo et défense, est très recherché.

## Installation sur Kali
```bash
sudo apt update && sudo apt install -y sqlmap
sqlmap --version
```

## Démarrage rapide en 2 minutes (labo DVWA en local uniquement)
```bash
# Prérequis : DVWA installé en local, niveau de sécurité réglé sur "low",
# et vous êtes connecté dans le navigateur (récupérez le cookie PHPSESSID).

# 1. Tester si un paramètre est vulnérable (lecture seule)
sqlmap -u "http://127.0.0.1/dvwa/vulnerabilities/sqli/?id=1&Submit=Submit" \
  --cookie="PHPSESSID=abc123; security=low" --batch

# 2. Identifier la base de données
sqlmap -u "http://127.0.0.1/dvwa/vulnerabilities/sqli/?id=1&Submit=Submit" \
  --cookie="PHPSESSID=abc123; security=low" --dbs --batch

# 3. Lister les tables d'une base de votre labo
sqlmap -u "http://127.0.0.1/dvwa/vulnerabilities/sqli/?id=1&Submit=Submit" \
  --cookie="PHPSESSID=abc123; security=low" -D dvwa --tables --batch
```

## Exemple de sortie
```
[INFO] testing connection to the target URL
[INFO] the back-end DBMS is MySQL
[INFO] fetching database names
available databases [2]:
[*] dvwa
[*] information_schema
```

## Astuces
- `--batch` répond « oui » aux questions : parfait pour un premier test.
- `--risk=1 --level=1` : test prudent pour commencer ; augmentez seulement en labo.
- `--dump` : **à éviter** sauf pour prouver l'impact avec des données factices de labo ; ne copiez jamais de vraies données.
- La vraie correction côté développeur : requêtes préparées (prepared statements), jamais de concaténation de SQL.
- Après le test, remettez DVWA en niveau « impossible » et vérifiez que l'injection disparaît.

## Limites
- SQLMap ne trouve que les injections SQL : il ne teste ni XSS ni les failles d'authentification.
- Un pare-feu applicatif (WAF) peut bloquer les tests : en labo, désactivez-le pour apprendre.
- L'outil ne corrige rien : il prouve, le développeur corrige.

## Feuille de route
- Ajouter un exercice : comparer le résultat entre les niveaux « low » et « impossible » de DVWA.
- Ajouter une fiche : comment écrire une requête préparée en PHP et en Python.
- Ajouter une comparaison SQLMap / test manuel dans Burp Repeater.

## Contribuer
Proposez un exercice de labo ou une fiche de correction par pull request. Aucune cible réelle ne sera acceptée comme exemple.

## Sources
- Catalogue officiel des outils Kali : https://www.kali.org/tools/
- Documentation SQLMap : https://sqlmap.org/
- OWASP Top 10 : https://owasp.org/www-project-top-ten/
