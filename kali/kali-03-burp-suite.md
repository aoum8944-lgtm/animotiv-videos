# 03 — Burp Suite : tester la sécurité d'une application web (la vôtre)

**Catégorie :** Sécurité web · **Paquet Kali :** `burpsuite` (préinstallé, édition Community gratuite) · **Version vérifiée :** 2026.10.1 sur Kali 2026.3 · **Licence :** Community gratuite / Pro payante

## ملخص بالعربية
Burp Suite أداة تعترض حركة المتصفح وتتيح فحص تطبيقات الويب الخاصة بك. بها تكتشف ثغرات مثل ضعف الجلسات أو الحقول غير المحمية، قبل أن يستغلها أحد.

## ⚠️ Avertissement légal — à lire avant toute utilisation
Burp Suite ne s'utilise **que sur des applications web que vous possédez ou que vous êtes autorisé par écrit à tester** : votre propre site, un labo local (DVWA, Juice Shop en local), ou un programme de bug bounty avec un périmètre écrit. Tester un site réel sans autorisation est illégal, même « juste pour regarder ».

## Ce que fait l'outil
Burp Suite est un proxy d'interception : il se place entre votre navigateur et le site testé. Vous voyez chaque requête, vous pouvez la modifier, la rejouer, et observer la réponse. C'est l'outil standard des testeurs d'applications web dans le monde entier.

## Pour qui ?
- Débutants en sécurité web : comprendre les requêtes HTTP en les voyant passer.
- Futurs bug bounty hunters : l'outil de base du métier.
- Développeurs : vérifier que leur propre application ne fuit pas de données.

## Pourquoi le mettre en favori (star) ?
Burp Suite est dans le `kali-tools-top10` officiel. C'est l'outil le plus cité dans les offres d'emploi en sécurité web, et l'édition Community gratuite suffit pour apprendre.

## Installation sur Kali
```bash
sudo apt update && sudo apt install -y burpsuite
burpsuite &
```

## Démarrage rapide en 2 minutes (labo uniquement)
```bash
# 1. Lancez Burp Suite, créez un projet temporaire
# 2. Dans l'onglet Proxy > Options, vérifiez que le proxy écoute sur 127.0.0.1:8080
# 3. Dans Firefox (Kali), ouvrez les paramètres réseau et mettez le proxy
#    manuel : 127.0.0.1, port 8080 (ou utilisez l'extension FoxyProxy)
# 4. Visitez votre labo local, par exemple :
#    http://127.0.0.1:8080/dvwa/   (DVWA installé en local uniquement)
# 5. Dans Burp, onglet Proxy > HTTP history : vous voyez chaque requête.
# 6. Clic droit sur une requête > Send to Repeater : modifiez un paramètre
#    (par exemple un prix ou un identifiant) et cliquez sur Send pour voir
#    si le serveur accepte la valeur modifiée.
```

## Exemple de sortie
```
GET /dvwa/vulnerabilities/sqli/?id=1&Submit=Submit HTTP/1.1
Host: 127.0.0.1
Cookie: PHPSESSID=abc123; security=low
→ Réponse : 200 OK, la page renvoie les données de l'utilisateur n°1.
```

## Astuces
- **Intercept is on** : fige chaque requête pour la modifier avant envoi ; pensez à le remettre sur off.
- **Repeater** : rejoue une requête modifiée, idéal pour tester un paramètre.
- **Intruder** (Community : limité) : envoie plusieurs valeurs sur un paramètre, par exemple pour tester la robustesse d'un champ.
- Installez le certificat CA de Burp dans Firefox pour inspecter le HTTPS **de votre labo uniquement**.
- Notez tout dans un fichier : une observation sans preuve ne sert à rien dans un rapport.

## Limites
- L'édition Community n'a pas le scanner automatique : le test est manuel.
- Burp ne corrige rien : il montre le problème, c'est au développeur de le corriger.
- Sans le certificat CA, le trafic HTTPS de votre labo reste illisible.

## Feuille de route
- Ajouter un exercice pas à pas : modifier un paramètre dans Repeater sur DVWA.
- Ajouter une fiche : les 5 en-têtes de sécurité à vérifier sur son propre site.
- Ajouter une comparaison Burp Suite / OWASP ZAP (gratuit, open source).

## Contribuer
Proposez un exercice de labo ou une astuce de configuration par pull request. Aucun test sur un site réel ne sera accepté comme exemple.

## Sources
- Catalogue officiel des outils Kali : https://www.kali.org/tools/
- Documentation PortSwigger (Burp Suite) : https://portswigger.net/burp/documentation
