# Smart Doc Extraction

> Extraction intelligente de données structurées à partir de documents (factures, bons de commande, PDF scannés) : **OCR + LLM + normalisation algorithmique des champs**.

**Statut : en cours de développement (work in progress).**

Petit projet personnel pour travailler des briques que je veux maîtriser — extraction intelligente de données, LLM appliqué, algorithmique — et monter en compétence sur le C#.

---

## Objectif

À partir d'un document en entrée, produire des **données structurées** (JSON) exploitables :

```
Document (PDF / image)  ──►  Texte brut (OCR)  ──►  Extraction (LLM)  ──►  Normalisation  ──►  JSON structuré
```

Exemple de sortie visée :

```json
{
  "fournisseur": "Dupont SARL",
  "date": "2026-07-06",
  "total_ttc": 1240.50,
  "lignes": [
    { "designation": "Prestation A", "montant": 1000.00 },
    { "designation": "Prestation B", "montant": 240.50 }
  ]
}
```

## Approche

- **OCR / parsing** — extraction du texte brut du document.
- **Extraction par LLM** — passage du texte vers un schéma structuré (champs cibles).
- **Normalisation algorithmique** — rapprochement et nettoyage des champs :
  - *fuzzy matching* (distance de Levenshtein) pour réconcilier les variantes d'un même fournisseur (« Sté Dupont » ↔ « Dupont SARL ») ;
  - validation de cohérence (somme des lignes = total) ;
  - dédoublonnage.

## Stack

- **Python** — pipeline OCR + appel LLM + orchestration.
- **C#** — cœur de la normalisation / *fuzzy matching* (montée en compétence sur le langage).

## Roadmap

- [ ] MVP Python : OCR → extraction LLM → JSON
- [ ] Normalisation basique (Levenshtein, validation des totaux)
- [ ] Portage du cœur de normalisation en C#
- [ ] Exemples avant/après dans le README
- [ ] Quelques tests

---

*Projet en construction — les commits documentent l'avancement.*
