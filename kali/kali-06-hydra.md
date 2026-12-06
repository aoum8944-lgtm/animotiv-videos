# 06 — Hydra : auditer la robustesse des mots de passe de vos propres services

**Catégorie :** Audit de mots de passe (en ligne) · **Paquet Kali :** `hydra` (préinstallé) · **Version vérifiée :** 9.7 sur Kali 2026.3 · **Licence :** AGPLv3 (open source)

## ملخص بالعربية
Hydra يختبر قوة كلمات المرور على خدمات تملكها (مثل SSH على جهازك التجريبي). به تكتشف إن كانت كلمة مرور ضعيفة مثل "admin123" ما زالت مستعملة، فتغيّرها قبل غيرك.

## ⚠️ Avertissement légal — à lire avant toute commande
Hydra ne s'utilise **que sur des services que vous possédez ou que vous êtes autorisé par écrit à tester** : le SSH de votre machine virtuelle de labo, votre propre routeur, votre propre serveur. Tester les identifiants d'un service tiers (site, messagerie, serveur d'une entreprise) sans autorisation est illégal, même avec un seul mot de passe. Ce guide n'utilise que `127.0.0.1` et votre labo.

## Ce que fait l'outil
Hydra (THC-Hydra) teste des combinaisons identifiant / mot de passe contre un service réseau : SSH, FTP, HTTP, SMB… Il sert en audit à répondre à une question simple : « un mot de passe faible protège-t-il encore ce service ? » Si la réponse est oui, le correctif est immédiat : mot de passe fort + authentification à deux facteurs.

## Pour qui ?
- Auditeurs : vérifier la politique de mots de passe d'un système autorisé.
- Administrateurs : prouver à une équipe qu'un mot de passe faible est un risque réel.
- Débutants : comprendre pourquoi « 123456 » n'est pas un mot de passe.

## Pourquoi le mettre en favori (star) ?
Hydra est dans le `kali-tools-top10` officiel, rapide, et il rend visible en quelques secondes un risque que les gens sous-estiment. Un guide francophone, orienté labo et correction, est très utile.

## Installation sur Kali
```bash
sudo apt update && sudo apt install -y hydra
hydra -h | head -20
```

## Démarrage rapide en 2 minutes (labo uniquement)
```bash
# Prérequis : un serveur SSH sur votre machine de labo (127.0.0.1),
# avec un compte de test dont VOUS connaissez le mot de passe.

# 1. Créer une petite liste de mots de passe de test (votre labo uniquement)
printf 'password\n123456\nadmin123\nlabo2026\n' > mots-de-passe-labo.txt

# 2. Tester le SSH de votre propre machine de labo
hydra -l utilisateur-labo -P mots-de-passe-labo.txt ssh://127.0.0.1

# 3. Tester un formulaire web de votre labo (DVWA en local, méthode POST)
hydra -l admin -P mots-de-passe-labo.txt 127.0.0.1 http-post-form \
  "/dvwa/login.php:username=^USER^&password=^PASS^&Login=Login:Login failed"
```

## Exemple de sortie
```
[22][ssh] host: 127.0.0.1   login: utilisateur-labo   password: labo2026
1 of 1 target successfully completed, 1 valid password found
```

## Astuces
- Un mot de passe trouvé en labo = un mot de passe à changer immédiatement sur le vrai système.
- `-t 4` limite les tâches parallèles : plus doux pour un petit serveur de labo.
- Combinez avec une politique : 12 caractères minimum, gestionnaire de mots de passe, 2FA.
- Hydra ne « casse » pas un mot de passe fort : il teste une liste ; un mot de passe long et unique résiste.
- Après l'audit, supprimez le fichier de mots de passe de test.

## Limites
- Hydra teste en ligne : un service bien configuré bloque après quelques tentatives (fail2ban, verrouillage).
- Il ne devine que ce qui est dans votre liste : un mot de passe absent de la liste n'est pas trouvé.
- Il ne faut jamais l'utiliser pour « récupérer » un compte qui n'est pas le vôtre.

## Feuille de route
- Ajouter un exercice : configurer fail2ban sur le labo et montrer que Hydra est bloqué.
- Ajouter une fiche : créer un mot de passe fort avec un gestionnaire (KeePassXC).
- Ajouter une comparaison Hydra / John the Ripper (en ligne vs hors ligne).

## Contribuer
Proposez un exercice de labo ou une fiche de correction par pull request. Aucune liste de mots de passe réels ne sera acceptée.

## Sources
- Catalogue officiel des outils Kali : https://www.kali.org/tools/
- Documentation Hydra : https://github.com/vanhauser-thc/thc-hydra
