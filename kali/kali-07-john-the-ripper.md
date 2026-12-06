# 07 — John the Ripper : auditer vos propres hash de mots de passe (hors ligne)

**Catégorie :** Audit de mots de passe (hors ligne) · **Paquet Kali :** `john` (préinstallé) · **Version vérifiée :** 1.9.0-Jumbo-1 sur Kali 2026.3 · **Licence :** GPLv2 (open source)

## ملخص بالعربية
John the Ripper يختبر قوة كلمات المرور انطلاقاً من بصماتها (hash) الخاصة بك. به تعرف أي كلمات مرور في نظامك ضعيفة ويجب تغييرها، دون الاتصال بأي خدمة.

## ⚠️ Avertissement légal — à lire avant toute commande
John ne s'utilise **que sur des hash que vous possédez ou que vous êtes autorisé par écrit à auditer** : les hash de vos propres comptes de labo, créés par vous pour l'exercice. Casser le hash du mot de passe de quelqu'un d'autre, même s'il est « facile », est illégal. Ce guide crée ses propres hash de test et ne touche à aucun compte réel.

## Ce que fait l'outil
John the Ripper teste des mots de passe contre leurs empreintes cryptographiques (hash), hors ligne : il essaie des listes de mots, des variations et des règles, sans jamais contacter le service d'origine. En audit, il répond à la question : « si cette base de hash fuitait, combien de mots de passe seraient devinés en une heure ? »

## Pour qui ?
- Auditeurs : mesurer la robustesse réelle des mots de passe d'un système autorisé.
- Administrateurs : justifier une politique de mots de passe plus stricte.
- Débutants : comprendre la différence entre un mot de passe, un hash et un sel.

## Pourquoi le mettre en favori (star) ?
John est dans le `kali-tools-top10` officiel, c'est l'outil historique de l'audit de mots de passe, et il fonctionne sans GPU ni connexion. Un guide francophone clair sur les hash est rare.

## Installation sur Kali
```bash
sudo apt update && sudo apt install -y john
john --help | head -20
```

## Démarrage rapide en 2 minutes (hash créés par vous, labo uniquement)
```bash
# 1. Créer un hash de test de VOTRE propre mot de passe de labo
#    (exemple : mot de passe "labo2026", format SHA-512 crypt)
mkpasswd -m sha-512 "labo2026" > hash-labo.txt
cat hash-labo.txt

# 2. Créer une petite liste de mots de passe de test
printf 'password\n123456\nlabo2026\nsoleil\n' > mots-labo.txt

# 3. Lancer John sur votre propre hash
john --wordlist=mots-labo.txt --format=crypt hash-labo.txt

# 4. Voir le résultat
john --show --format=crypt hash-labo.txt
```

## Exemple de sortie
```
Loaded 1 password hash (crypt, generic crypt(3) [?/64])
labo2026         (?)
1g 0:00:00:00 DONE
Session completed.
```

## Astuces
- Un mot de passe trouvé en quelques secondes = un mot de passe à bannir de votre organisation.
- `--rules` applique des variations (majuscules, chiffres à la fin) : c'est là que les mots de passe « malins » tombent.
- La vraie protection : mot de passe long et unique + hachage moderne (bcrypt, Argon2) + sel unique par compte.
- Après l'exercice, supprimez `hash-labo.txt` et `mots-labo.txt`.
- Pour aller plus loin : Hashcat, la version accélérée par GPU, sur vos propres hash.

## Limites
- John ne retrouve que les mots de passe faibles ou présents dans la liste.
- Un hash moderne (bcrypt, Argon2) avec un mot de passe long résiste très longtemps.
- John ne donne pas accès à un compte : il prouve qu'un mot de passe est faible.

## Feuille de route
- Ajouter un exercice : comparer le temps de cassage d'un mot de passe de 6 et de 12 caractères.
- Ajouter une fiche : bcrypt vs Argon2, comment choisir en 2026.
- Ajouter une comparaison John the Ripper / Hashcat.

## Contribuer
Proposez un exercice de labo ou une fiche de correction par pull request. Aucun hash réel ne sera accepté.

## Sources
- Catalogue officiel des outils Kali : https://www.kali.org/tools/
- Documentation John the Ripper : https://www.openwall.com/john/
