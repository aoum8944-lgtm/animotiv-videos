# 10 — Autopsy : l'enquête numérique (forensique) sur vos propres supports

**Catégorie :** Forensique numérique · **Paquet Kali :** `autopsy` (avec Sleuth Kit) · **Licence :** Apache 2.0 (open source)

## ملخص بالعربية
Autopsy أداة تحليل جنائي رقمي: تفحص نسخة من قرص أو بطاقة ذاكرة تملكها، وتسترجع الملفات المحذوفة، وتسجّل كل خطوة. بها تتعلم التحقيق الرقمي وتحمي أدلتك.

## ⚠️ Avertissement légal — à lire avant toute analyse
Autopsy ne s'utilise **que sur des supports que vous possédez ou que vous êtes autorisé par écrit à analyser** : votre propre disque, votre propre clé USB, une image de labo créée par vous. Analyser le disque, le téléphone ou l'ordinateur de quelqu'un d'autre sans autorisation est illégal et constitue une atteinte grave à la vie privée. En forensique, on travaille toujours sur une **copie**, jamais sur l'original.

## Ce que fait l'outil
Autopsy est l'interface graphique du Sleuth Kit : elle analyse des images disque, retrouve les fichiers supprimés, liste l'historique du navigateur, les e-mails, les métadonnées des photos, et produit un rapport horodaté. C'est l'outil standard des enquêteurs numériques et des équipes d'incident response.

## Pour qui ?
- Débutants en forensique : le premier outil à apprendre, avec une interface claire.
- Étudiants : comprendre ce qui reste sur un disque après une suppression.
- Analystes incident response : reconstituer ce qui s'est passé sur une machine compromise (la vôtre, en labo).

## Pourquoi le mettre en favori (star) ?
Autopsy est gratuit, open source, utilisé par les enquêteurs du monde entier, et la forensique est l'un des domaines de la cybersécurité qui recrute le plus. Un guide francophone, orienté labo, est rare.

## Installation sur Kali
```bash
sudo apt update && sudo apt install -y autopsy sleuth-kit
autopsy --version
# Autopsy se lance ensuite depuis le menu Kali, ou avec :
# sudo autopsy
```

## Démarrage rapide en 2 minutes (image de labo créée par vous)
```bash
# 1. Créer une image de test à partir d'une clé USB QUI VOUS APPARTIENT
#    (remplacez /dev/sdb par le bon périphérique — vérifiez avec lsblk !)
#    Travaillez TOUJOURS sur l'image, jamais sur le support original.
sudo dd if=/dev/sdb of=~/labo/image-usb-labo.dd bs=4M status=progress

# 2. Vérifier l'empreinte de l'image (preuve d'intégrité)
sha256sum ~/labo/image-usb-labo.dd > ~/labo/image-usb-labo.sha256
cat ~/labo/image-usb-labo.sha256

# 3. Lister les partitions de l'image, sans la modifier
mmls ~/labo/image-usb-labo.dd

# 4. Lister les fichiers, y compris supprimés (Sleuth Kit)
fls -r -p ~/labo/image-usb-labo.dd

# 5. Ouvrez ensuite l'image dans Autopsy (interface graphique) :
#    New Case > Add Data Source > Disk Image > image-usb-labo.dd
```

## Exemple de sortie
```
$ fls -r -p image-usb-labo.dd
r/r 5:  photo-vacances.jpg
r/r 12: document-ancien.docx
r/r 15: fichier-supprime.txt (deleted)
```

## Astuces
- **Règle n° 1** : on ne monte jamais le support original en écriture ; on travaille sur une copie vérifiée par hash.
- Le hash SHA-256 prouve que la copie est identique à l'original : recalculez-le avant chaque analyse.
- Les fichiers « supprimés » restent souvent récupérables : vider la corbeille ne suffit pas, il faut chiffrer le disque.
- Autopsy génère un rapport HTML : gardez-le, c'est la trace de votre enquête.
- En cas d'incident réel, ne touchez à rien et appelez un professionnel : chaque clic peut détruire une preuve.

## Limites
- Autopsy ne récupère pas ce qui a été écrasé plusieurs fois.
- Un disque chiffré sans la clé reste illisible, même pour un enquêteur.
- L'outil ne dit pas « qui » : il montre « quoi, quand et comment », l'interprétation reste humaine.

## Feuille de route
- Ajouter un exercice : créer une image de labo, supprimer un fichier, le retrouver.
- Ajouter une fiche : les 5 artefacts à vérifier en premier sur une machine Windows.
- Ajouter une comparaison Autopsy / Volatility (forensique mémoire).

## Contribuer
Proposez un exercice de labo ou une fiche d'analyse par pull request. Aucune image disque réelle ne sera acceptée.

## Sources
- Catalogue officiel des outils Kali : https://www.kali.org/tools/
- Documentation Autopsy : https://www.sleuthkit.org/autopsy/
