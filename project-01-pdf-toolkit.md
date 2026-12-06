# 01 — PDF Toolkit : fusionner, diviser et compresser vos PDF en 2 minutes

**Catégorie :** Utilitaire développeur · **Langage :** Python · **Dépendances :** `pypdf` uniquement · **Licence :** MIT

## ملخص بالعربية
أداة مجانية ومفتوحة المصدر لدمج ملفات PDF وتقسيمها وضغطها من سطر الأوامر، بدون رفع ملفاتك إلى أي موقع. تعمل دون إنترنت وتحافظ على خصوصيتك.

## Ce que fait l'outil
- **Fusionner** plusieurs PDF en un seul : `pdf-toolkit merge a.pdf b.pdf -o final.pdf`
- **Diviser** un PDF par pages : `pdf-toolkit split rapport.pdf --pages 1-5`
- **Extraire** le texte d'un PDF : `pdf-toolkit text rapport.pdf`
- **Voir les infos** : nombre de pages, taille, métadonnées.
- Tout se fait **en local** : aucun fichier n'est envoyé sur Internet — essentiel pour les documents personnels, scolaires ou administratifs.

## Qui l'utilise
Étudiants qui assemblent un dossier, enseignants, freelances qui envoient des factures, associations qui préparent des rapports, toute personne fatiguée des sites « PDF gratuit » pleins de pubs et de limites.

## Pourquoi le mettre en favori (star)
- Un seul fichier, zéro configuration, résultats immédiats.
- Respecte la vie privée : 100 % hors-ligne.
- Le genre d'outil qu'on cherche sur GitHub chaque semaine — et qu'on garde.

## Démarrage en 2 minutes
```bash
git clone https://github.com/aoum8944-lgtm/animotiv-videos.git
cd animotiv-videos/pdf-toolkit
pip install pypdf
python pdf_toolkit.py merge cours1.pdf cours2.pdf -o cours-complet.pdf
```

## Exemples d'utilisation
```bash
# Fusionner 3 PDF
python pdf_toolkit.py merge a.pdf b.pdf c.pdf -o final.pdf

# Extraire les pages 1 à 5
python pdf_toolkit.py split rapport.pdf --pages 1-5 -o extrait.pdf

# Extraire le texte
python pdf_toolkit.py text rapport.pdf -o rapport.txt

# Infos sur un PDF
python pdf_toolkit.py info rapport.pdf
```

## Code de démarrage (fonctionnel)
```python
#!/usr/bin/env python3
"""PDF Toolkit — merge, split, extract text. 100% offline. Requires: pip install pypdf"""
import argparse
from pypdf import PdfReader, PdfWriter

def merge(inputs, output):
    w = PdfWriter()
    for f in inputs:
        for p in PdfReader(f).pages:
            w.add_page(p)
    with open(output, "wb") as fh:
        w.write(fh)
    print(f"✅ {len(inputs)} PDF fusionnés → {output}")

def split(input_file, pages, output):
    r = PdfReader(input_file)
    start, end = (int(x) for x in pages.split("-"))
    w = PdfWriter()
    for p in r.pages[start - 1:end]:
        w.add_page(p)
    with open(output, "wb") as fh:
        w.write(fh)
    print(f"✅ Pages {pages} extraites → {output}")

def text(input_file, output):
    t = "\n".join((p.extract_text() or "") for p in PdfReader(input_file).pages)
    if output:
        open(output, "w", encoding="utf-8").write(t)
        print(f"✅ Texte extrait → {output}")
    else:
        print(t)

def info(input_file):
    r = PdfReader(input_file)
    print(f"Pages : {len(r.pages)}")
    print(f"Métadonnées : {r.metadata}")

if __name__ == "__main__":
    ap = argparse.ArgumentParser(description="PDF Toolkit — fusionner, diviser, extraire.")
    sub = ap.add_subparsers(dest="cmd", required=True)
    m = sub.add_parser("merge"); m.add_argument("inputs", nargs="+"); m.add_argument("-o", required=True)
    s = sub.add_parser("split"); s.add_argument("input"); s.add_argument("--pages", required=True); s.add_argument("-o", required=True)
    t = sub.add_parser("text"); t.add_argument("input"); t.add_argument("-o")
    i = sub.add_parser("info"); i.add_argument("input")
    a = ap.parse_args()
    {"merge": lambda: merge(a.inputs, a.o), "split": lambda: split(a.input, a.pages, a.o),
     "text": lambda: text(a.input, a.o), "info": lambda: info(a.input)}[a.cmd]()
```

## Feuille de route
- [ ] Compression d'images dans le PDF
- [ ] Rotation de pages
- [ ] Ajout de filigrane
- [ ] Interface web locale (aucun envoi de données)

## Contribuer
Ouvrez une *issue* pour proposer une fonction, ou une *pull request* avec un test. Toute contribution en français, arabe ou anglais est bienvenue.
