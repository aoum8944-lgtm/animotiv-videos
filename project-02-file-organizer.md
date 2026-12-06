# 02 — File Organizer : rangez vos téléchargements en une commande

**Catégorie :** Productivité · **Langage :** Python (bibliothèque standard uniquement) · **Dépendances :** aucune · **Licence :** MIT

## ملخص بالعربية
أداة تنظّف مجلد التنزيلات بضغطة واحدة: الصور مع الصور، المستندات مع المستندات، والملفات المكررة تُكتشف. بدون تثبيت برامج ثقيلة.

## Ce que fait l'outil
- Trie un dossier par **type** : Images, Documents, Vidéos, Musique, Archives, Code.
- Option **par date** : sous-dossiers `2026-12`, `2026-11`…
- **Détecte les doublons** par taille + hash, et les déplace dans un dossier `Doublons` (sans rien supprimer).
- Mode **aperçu** (`--dry-run`) : montre ce qui va se passer avant de déplacer quoi que ce soit.
- Fonctionne sur Windows, macOS et Linux.

## Qui l'utilise
Tout le monde : étudiants avec un dossier Téléchargements de 5 000 fichiers, photographes, freelances, enseignants. Le dossier Téléchargements est le dossier le plus désordonné de tous les ordinateurs.

## Pourquoi le mettre en favori (star)
- Zéro dépendance, un seul fichier, résultats visibles en 10 secondes.
- Le mode aperçu rend l'outil sûr : on voit avant d'agir.
- Un classique des dépôts les plus étoilés : petit outil, gros soulagement.

## Démarrage en 2 minutes
```bash
git clone https://github.com/aoum8944-lgtm/animotiv-videos.git
cd animotiv-videos/file-organizer
python organizer.py --dry-run ~/Downloads
python organizer.py ~/Downloads
```

## Exemples d'utilisation
```bash
# Voir ce qui serait déplacé (sans rien toucher)
python organizer.py --dry-run ~/Downloads

# Trier par type
python organizer.py ~/Downloads

# Trier par type + mois
python organizer.py ~/Downloads --by-date

# Détecter les doublons
python organizer.py ~/Downloads --find-duplicates
```

## Code de démarrage (fonctionnel)
```python
#!/usr/bin/env python3
"""File Organizer — trie un dossier par type, sans rien supprimer. Stdlib only."""
import argparse, hashlib, shutil
from pathlib import Path

CATEGORIES = {
    "Images": {".jpg", ".jpeg", ".png", ".gif", ".webp", ".svg", ".bmp"},
    "Documents": {".pdf", ".doc", ".docx", ".txt", ".md", ".xls", ".xlsx", ".ppt", ".pptx"},
    "Videos": {".mp4", ".mkv", ".avi", ".mov", ".webm"},
    "Musique": {".mp3", ".wav", ".flac", ".ogg"},
    "Archives": {".zip", ".rar", ".7z", ".tar", ".gz"},
    "Code": {".py", ".js", ".html", ".css", ".json"},
}

def category_of(p: Path) -> str:
    for name, exts in CATEGORIES.items():
        if p.suffix.lower() in exts:
            return name
    return "Autres"

def file_hash(p: Path) -> str:
    h = hashlib.md5()
    with open(p, "rb") as f:
        for chunk in iter(lambda: f.read(8192), b""):
            h.update(chunk)
    return h.hexdigest()

def organize(folder: Path, by_date=False, dry_run=False, find_duplicates=False):
    seen = {}
    for p in folder.iterdir():
        if not p.is_file():
            continue
        if find_duplicates:
            h = file_hash(p)
            if h in seen:
                dest = folder / "Doublons" / p.name
                print(f"🔁 Doublon : {p.name} (copie de {seen[h].name}) → {dest if not dry_run else 'aperçu'}")
                if not dry_run:
                    dest.parent.mkdir(exist_ok=True); shutil.move(str(p), str(dest))
                continue
            seen[h] = p
        dest = folder / category_of(p)
        if by_date:
            import datetime
            dest = dest / datetime.datetime.fromtimestamp(p.stat().st_mtime).strftime("%Y-%m")
        print(f"📁 {p.name} → {dest}/")
        if not dry_run:
            dest.mkdir(parents=True, exist_ok=True)
            shutil.move(str(p), str(dest / p.name))

if __name__ == "__main__":
    ap = argparse.ArgumentParser(description="File Organizer — rangez un dossier en une commande.")
    ap.add_argument("folder")
    ap.add_argument("--by-date", action="store_true")
    ap.add_argument("--dry-run", action="store_true")
    ap.add_argument("--find-duplicates", action="store_true")
    a = ap.parse_args()
    organize(Path(a.folder).expanduser(), a.by_date, a.dry_run, a.find_duplicates)
```

## Feuille de route
- [ ] Règles personnalisées (fichier `rules.json`)
- [ ] Nettoyage automatique planifié
- [ ] Interface graphique simple

## Contribuer
Proposez une catégorie ou une règle de tri via une *issue* ou une *pull request*.
