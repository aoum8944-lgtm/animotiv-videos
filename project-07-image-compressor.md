# 07 — Image Compressor : réduisez vos images pour le web, par lot

**Catégorie :** Utilitaire · **Langage :** Python · **Dépendances :** `Pillow` · **Licence :** MIT

## ملخص بالعربية
اضغط صورة أو مئة صورة دفعة واحدة لتصبح خفيفة للمواقع والواتساب، مع الحفاظ على جودة جيدة. توفير كبير في الحجم دون برامج معقدة.

## Ce que fait l'outil
- **Compresse** une image ou tout un dossier (JPG, PNG, WebP).
- **Redimensionne** : largeur maximale réglable (ex. 1200 px pour le web).
- **Convertit** en WebP, le format moderne et léger du web.
- Affiche le **gain** pour chaque image : `photo.jpg : 4,2 Mo → 380 Ko (-91 %)`.
- Ne touche jamais aux originaux : les résultats vont dans un dossier séparé.

## Qui l'utilise
Créateurs de contenu, blogueurs, boutiques en ligne, étudiants qui envoient des dossiers, toute personne dont les photos de téléphone pèsent 5 Mo chacune. Une page web légère se charge plus vite et consomme moins de données — important quand la connexion est limitée.

## Pourquoi le mettre en favori (star)
- Résultat visible immédiatement, en chiffres : -80 %, -90 %.
- Un besoin universel, une commande simple.
- Le genre d'outil qu'on garde dans ses favoris GitHub.

## Démarrage en 2 minutes
```bash
git clone https://github.com/aoum8944-lgtm/animotiv-videos.git
cd animotiv-videos/image-compressor
pip install Pillow
python compress.py photo.jpg -o photo-web.jpg
```

## Exemples d'utilisation
```bash
# Une image, qualité 80
python compress.py photo.jpg -o photo-web.jpg --quality 80

# Tout un dossier, largeur max 1200 px
python compress.py ./photos --output ./photos-web --max-width 1200

# Convertir en WebP (encore plus léger)
python compress.py ./photos --output ./photos-web --format webp
```

## Code de démarrage (fonctionnel)
```python
#!/usr/bin/env python3
"""Image Compressor — compressez et redimensionnez par lot. Requires: pip install Pillow"""
import argparse
from pathlib import Path
from PIL import Image

def fmt_size(n):
    return f"{n / 1_048_576:.1f} Mo" if n > 1_048_576 else f"{n / 1024:.0f} Ko"

def compress_one(src: Path, dest: Path, quality=80, max_width=None, fmt=None):
    img = Image.open(src)
    if max_width and img.width > max_width:
        img = img.resize((max_width, int(img.height * max_width / img.width)))
    fmt = (fmt or src.suffix.lstrip(".")).lower()
    if fmt in ("jpg", "jpeg"):
        img = img.convert("RGB")
    dest.parent.mkdir(parents=True, exist_ok=True)
    img.save(dest.with_suffix(f".{fmt}"), quality=quality, optimize=True)
    before, after = src.stat().st_size, dest.with_suffix(f".{fmt}").stat().st_size
    print(f"✅ {src.name} : {fmt_size(before)} → {fmt_size(after)} (-{(1 - after / before) * 100:.0f} %)")

def main():
    ap = argparse.ArgumentParser(description="Image Compressor — des images légères pour le web.")
    ap.add_argument("input", help="image ou dossier")
    ap.add_argument("-o", "--output", required=True)
    ap.add_argument("--quality", type=int, default=80)
    ap.add_argument("--max-width", type=int)
    ap.add_argument("--format", choices=["jpg", "png", "webp"])
    a = ap.parse_args()
    src = Path(a.input)
    files = [src] if src.is_file() else [p for p in src.iterdir() if p.suffix.lower() in (".jpg", ".jpeg", ".png", ".webp")]
    for f in files:
        dest = Path(a.output) / f.name if src.is_dir() else Path(a.output)
        compress_one(f, dest, a.quality, a.max_width, a.format)

if __name__ == "__main__":
    main()
```

## Feuille de route
- [ ] Suppression des métadonnées EXIF (lieu, appareil)
- [ ] Comparaison avant/après côte à côte
- [ ] Mode « qualité automatique » selon la taille cible

## Contribuer
Ouvrez une *issue* pour proposer un format ou une option.
