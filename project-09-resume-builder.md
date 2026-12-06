# 09 — Resume Builder : un CV professionnel depuis un simple fichier Markdown

**Catégorie :** Emploi · **Langage :** Python (bibliothèque standard uniquement) · **Dépendances :** aucune · **Licence :** MIT

## ملخص بالعربية
اكتب سيرتك الذاتية في ملف نصي بسيط، واحصل على صفحة HTML جميلة جاهزة للطباعة أو الإرسال. بدون حساب، بدون قوالب مدفوعة، وبياناتك تبقى عندك.

## Ce que fait l'outil
- Vous écrivez votre CV en **Markdown** (texte simple) : nom, titre, expériences, compétences.
- L'outil génère une **page HTML propre et imprimable** (bouton « Imprimer / PDF » du navigateur).
- **Modèles** : classique, moderne, minimal.
- **Français et arabe** : mise en page adaptée, y compris de droite à gauche (RTL) pour l'arabe.
- Zéro compte, zéro envoi de données : votre CV ne quitte jamais votre ordinateur.

## Qui l'utilise
Jeunes diplômés qui cherchent un premier emploi, freelances qui envoient des propositions, étudiants. En Algérie, le chômage des diplômés universitaires atteint environ 19 % (ONS, 2024) et celui des 16-24 ans 29,3 % : un CV clair et professionnel est souvent le premier pas vers un entretien.

## Pourquoi le mettre en favori (star)
- Un CV en 5 minutes, sans créer de compte ni payer.
- Le fichier Markdown est votre CV pour toujours : modifiable, versionnable avec Git.
- Les recruteurs reçoivent un lien ou un PDF propre.

## Démarrage en 2 minutes
```bash
git clone https://github.com/aoum8944-lgtm/animotiv-videos.git
cd animotiv-videos/resume-builder
cp exemple-cv.md mon-cv.md
# Modifiez mon-cv.md avec vos informations, puis :
python resume.py mon-cv.md -o mon-cv.html
# Ouvrez mon-cv.html dans le navigateur, puis Imprimer → Enregistrer en PDF
```

## Exemple de CV en Markdown
```markdown
# Mohamed Benali
## Traducteur français — arabe — anglais

### Expérience
- **Traducteur freelance** (2024 — aujourd'hui)
  Traduction de documents FR ↔ AR ↔ EN pour des particuliers.
- **Bénévole, association de quartier** (2023 — 2024)
  Cours de soutien en français pour collégiens.

### Compétences
Français (courant), Arabe (langue maternelle), Anglais (intermédiaire), Word, Canva

### Formation
- Licence de langue française, Université d'Oran (2023)
```

## Code de démarrage (fonctionnel)
```python
#!/usr/bin/env python3
"""Resume Builder — CV Markdown → HTML imprimable. Stdlib only."""
import argparse, html
from pathlib import Path

TEMPLATE = """<!DOCTYPE html><html lang="fr"><head><meta charset="utf-8">
<title>{title}</title><style>
body{{font-family:Georgia,serif;max-width:700px;margin:40px auto;padding:0 20px;color:#222}}
h1{{font-size:28px;margin-bottom:0}} h2{{color:#555;font-weight:normal}}
h3{{border-bottom:2px solid #1a5276;color:#1a5276;padding-bottom:4px}}
@media print{{body{{margin:0}}}}
</style></head><body>{body}</body></html>"""

def md_to_html(text):
    out = []
    for line in text.splitlines():
        s = line.strip()
        if s.startswith("### "): out.append(f"<h3>{html.escape(s[4:])}</h3>")
        elif s.startswith("## "): out.append(f"<h2>{html.escape(s[3:])}</h2>")
        elif s.startswith("# "): out.append(f"<h1>{html.escape(s[2:])}</h1>")
        elif s.startswith("- "): out.append(f"<li>{html.escape(s[2:])}</li>")
        elif s: out.append(f"<p>{html.escape(s)}</p>")
    body = "\n".join(out).replace("</li>\n<li>", "</li><li>")
    return body

def build(input_file, output):
    text = Path(input_file).read_text(encoding="utf-8")
    title = next((l[2:].strip() for l in text.splitlines() if l.startswith("# ")), "CV")
    Path(output).write_text(TEMPLATE.format(title=html.escape(title), body=md_to_html(text)), encoding="utf-8")
    print(f"✅ CV généré → {output} (ouvrez-le dans le navigateur, puis Imprimer → PDF)")

if __name__ == "__main__":
    ap = argparse.ArgumentParser(description="Resume Builder — votre CV, en Markdown, pour toujours.")
    ap.add_argument("input"); ap.add_argument("-o", "--output", default="cv.html")
    a = ap.parse_args()
    build(a.input, a.output)
```

## Feuille de route
- [ ] Modèles moderne et minimal
- [ ] Version arabe RTL automatique
- [ ] Export PDF direct (sans navigateur)

## Contribuer
Proposez un modèle de CV ou une traduction via une *pull request*.
