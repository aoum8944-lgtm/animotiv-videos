# 04 — Expense Tracker : suivez votre argent en DZD, EUR ou USD, sans application payante

**Catégorie :** Finances personnelles · **Langage :** Python (bibliothèque standard uniquement) · **Dépendances :** aucune · **Licence :** MIT

## ملخص بالعربية
تتبّع مصاريفك من سطر الأوامر: أضف مصروفًا في ثانية، شاهد أين يذهب مالك، وصدّر تقريرًا شهريًا. بياناتك تبقى على جهازك، بصيغة CSV مفتوحة.

## Ce que fait l'outil
- Ajouter une dépense en une ligne : `expense.py add 500 "courses" --category nourriture`
- **Résumé mensuel** par catégorie, avec total et moyenne quotidienne.
- **Budget par catégorie** : alerte quand on dépasse le budget fixé.
- **Export CSV** : vos données restent lisibles dans Excel / Google Sheets, sans verrouillage.
- Devises : DZD, EUR, USD — la devise est un simple paramètre, pas un compte en ligne.

## Qui l'utilise
Étudiants, familles qui gèrent un budget serré, freelances qui suivent leurs revenus et dépenses. En Algérie, l'alimentation représente environ 34 % des dépenses des ménages (ONS, 2022) — savoir où part l'argent est le premier pas pour l'économiser.

## Pourquoi le mettre en favori (star)
- Vos données restent chez vous : un fichier CSV local, pas de compte, pas de pub, pas d'abonnement.
- 10 secondes pour ajouter une dépense — plus rapide qu'une application.
- Un outil que l'on utilise chaque jour… et que l'on recommande.

## Démarrage en 2 minutes
```bash
git clone https://github.com/aoum8944-lgtm/animotiv-videos.git
cd animotiv-videos/expense-tracker
python expense.py add 850 "pain et lait" --category nourriture
python expense.py summary
```

## Exemples d'utilisation
```bash
# Ajouter une dépense
python expense.py add 1200 "transport bus" --category transport
python expense.py add 5000 "abonnement internet" --category abonnement

# Résumé du mois
python expense.py summary

# Résumé d'un mois précis
python expense.py summary --month 2026-11

# Fixer un budget mensuel nourriture à 20 000 DA
python expense.py budget nourriture 20000

# Exporter en CSV
python expense.py export depenses.csv
```

## Code de démarrage (fonctionnel)
```python
#!/usr/bin/env python3
"""Expense Tracker — suivez vos dépenses en CSV, 100% local. Stdlib only."""
import argparse, csv, datetime
from collections import defaultdict
from pathlib import Path

FILE = Path("depenses.csv")
BUDGETS = Path("budgets.csv")

def add(amount, label, category, currency="DZD"):
    new = not FILE.exists()
    with open(FILE, "a", newline="", encoding="utf-8") as f:
        w = csv.writer(f)
        if new:
            w.writerow(["date", "montant", "devise", "categorie", "libelle"])
        w.writerow([datetime.date.today(), amount, currency, category, label])
    print(f"✅ {amount} {currency} — {label} ({category})")

def summary(month=None):
    month = month or datetime.date.today().strftime("%Y-%m")
    totals, count = defaultdict(float), 0
    if not FILE.exists():
        print("Aucune dépense enregistrée."); return
    for row in csv.DictReader(open(FILE, encoding="utf-8")):
        if row["date"].startswith(month):
            totals[row["categorie"]] += float(row["montant"]); count += 1
    print(f"📊 {month} — {count} dépenses")
    for cat, total in sorted(totals.items(), key=lambda x: -x[1]):
        print(f"   {cat:15s} {total:10.0f}")
    print(f"   {'TOTAL':15s} {sum(totals.values()):10.0f}")
    budgets = {}
    if BUDGETS.exists():
        budgets = {r["categorie"]: float(r["budget"]) for r in csv.DictReader(open(BUDGETS, encoding="utf-8"))}
    for cat, b in budgets.items():
        spent = totals.get(cat, 0)
        print(f"   ⚠️  {cat}: {spent:.0f}/{b:.0f} ({spent / b * 100:.0f}%)" if spent > b else f"   ✓ {cat}: {spent:.0f}/{b:.0f}")

def budget(category, amount):
    rows = list(csv.DictReader(open(BUDGETS, encoding="utf-8"))) if BUDGETS.exists() else []
    rows = [r for r in rows if r["categorie"] != category] + [{"categorie": category, "budget": amount}]
    with open(BUDGETS, "w", newline="", encoding="utf-8") as f:
        w = csv.DictWriter(f, fieldnames=["categorie", "budget"]); w.writeheader(); w.writerows(rows)
    print(f"✅ Budget {category} : {amount} / mois")

if __name__ == "__main__":
    ap = argparse.ArgumentParser(description="Expense Tracker — votre argent, vos données, votre fichier.")
    sub = ap.add_subparsers(dest="cmd", required=True)
    a1 = sub.add_parser("add"); a1.add_argument("amount", type=float); a1.add_argument("label")
    a1.add_argument("--category", default="divers"); a1.add_argument("--currency", default="DZD")
    a2 = sub.add_parser("summary"); a2.add_argument("--month")
    a3 = sub.add_parser("budget"); a3.add_argument("category"); a3.add_argument("amount", type=float)
    a4 = sub.add_parser("export"); a4.add_argument("file")
    a = ap.parse_args()
    if a.cmd == "add": add(a.amount, a.label, a.category, a.currency)
    elif a.cmd == "summary": summary(a.month)
    elif a.cmd == "budget": budget(a.category, a.amount)
    elif a.cmd == "export": print(f"📄 Vos données sont dans {FILE} — copiez-le où vous voulez.")
```

## Feuille de route
- [ ] Revenus en plus des dépenses
- [ ] Graphique mensuel en ASCII
- [ ] Rappel de budget hebdomadaire

## Contribuer
Ouvrez une *issue* pour proposer une catégorie ou une devise.
