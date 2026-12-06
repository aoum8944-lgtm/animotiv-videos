# 09 — theHarvester : OSINT sur votre propre domaine, à partir de sources publiques

**Catégorie :** OSINT / reconnaissance passive · **Paquet Kali :** `theharvester` · **Licence :** GPLv3 (open source)

## ملخص بالعربية
theHarvester يجمع معلومات منشورة علناً عن نطاق تملكه: عناوين بريد، نطاقات فرعية، عناوين IP. به تعرف ما الذي يعرفه العالم عن موقعك، قبل أن يستغله أحد.

## ⚠️ Avertissement légal — à lire avant toute commande
theHarvester ne collecte que des informations **publiques**, et ne s'utilise **que sur un domaine que vous possédez ou que vous êtes autorisé par écrit à auditer**. Ne l'utilisez pas pour harceler, surveiller ou profiler une personne, et ne publiez jamais les adresses e-mail collectées. L'OSINT s'arrête là où commence la vie privée.

## Ce que fait l'outil
theHarvester interroge des sources publiques (moteurs de recherche, certificats, DNS, réseaux sociaux professionnels) pour retrouver, sur un domaine donné : des adresses e-mail, des sous-domaines, des adresses IP, des noms d'hôtes et des URLs. C'est de la reconnaissance **passive** : on ne touche jamais directement à la cible, on lit ce qui est déjà public.

## Pour qui ?
- Débutants en OSINT : le premier outil à apprendre, sans risque pour la cible.
- Administrateurs : découvrir les adresses e-mail exposées de leur organisation.
- Auditeurs : préparer la phase de reconnaissance d'un audit autorisé.

## Pourquoi le mettre en favori (star) ?
theHarvester est léger, gratuit, et c'est la porte d'entrée de l'OSINT — le domaine qui attire le plus de débutants en cybersécurité. Un guide francophone, avec un exemple sur son propre domaine, est très recherché.

## Installation sur Kali
```bash
sudo apt update && sudo apt install -y theharvester
theHarvester -h | head -20
```

## Démarrage rapide en 2 minutes (votre propre domaine uniquement)
```bash
# 1. Collecter les e-mails et sous-domaines de VOTRE domaine
#    (remplacez exemple-dz.com par un domaine qui vous appartient)
theHarvester -d exemple-dz.com -b duckduckgo -l 100

# 2. Chercher les sous-domaines via les certificats publics
theHarvester -d exemple-dz.com -b crtsh -l 100

# 3. Enregistrer le résultat dans un fichier
theHarvester -d exemple-dz.com -b duckduckgo -l 100 -f resultat-osint.html
```

## Exemple de sortie
```
[*] Target: exemple-dz.com

[*] Emails found:
contact@exemple-dz.com
admin@exemple-dz.com

[*] Hosts found:
www.exemple-dz.com
mail.exemple-dz.com
```

## Astuces
- Une adresse e-mail exposée = une cible de phishing : retirez les adresses inutiles de votre site.
- Un sous-domaine oublié (`old.exemple-dz.com`) est souvent la porte d'entrée : faites l'inventaire.
- Combinez avec `crtsh` (certificats) : il révèle des sous-domaines que le DNS ne montre pas.
- Ne lancez pas de collecte massive : quelques sources suffisent, et les moteurs bloquent vite.
- Conservez le rapport : c'est la base de la phase de reconnaissance d'un audit.

## Limites
- theHarvester ne voit que ce qui est public : il ne « pirate » rien.
- Les résultats dépendent des sources : un moteur peut ne rien renvoyer un jour donné.
- Il ne vérifie pas si une adresse e-mail est encore valide.

## Feuille de route
- Ajouter un exercice : comparer les résultats de deux sources sur votre domaine.
- Ajouter une fiche : retirer ses adresses e-mail des pages publiques.
- Ajouter une comparaison theHarvester / Maltego / Amass.

## Contribuer
Proposez une source utile ou un exercice de labo par pull request. Aucune collecte sur une personne ou une organisation tierce ne sera acceptée comme exemple.

## Sources
- Catalogue officiel des outils Kali : https://www.kali.org/tools/
- Documentation theHarvester : https://github.com/laramies/theHarvester
