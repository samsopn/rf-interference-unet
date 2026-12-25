# Détection et localisation d'interférences radio par deep learning
    
    Le problème

Les interférences radio (émetteur défectueux, répéteur illégal, brouilleur volontaire)
dégradent la qualité des réseaux sans fil. Aujourd'hui, leur recherche se fait souvent à
la main, avec un analyseur de spectre : c'est lent, coûteux, et sans surveillance
continue.
La solution proposée
Un système qui transforme le signal radio en spectrogramme (image temps ×
fréquence), puis utilise un réseau U-Net pour produire un masque indiquant
précisément où se trouve l'interférence. Ce masque sert ensuite à supprimer
l'interférence et à mesurer le gain obtenu sur le taux d'erreur binaire (BER).

Les interférences radio, qu'elles proviennent d'un émetteur défectueux, d'un répéteur non autorisé ou d'un brouilleur volontaire, dégradent la capacité et la qualité des réseaux sans fil. En France, l'ANFR traite chaque année plus de 1 500 cas de brouillage, majoritairement sur les réseaux mobiles [ANFR]. Les régulateurs disposent de moyens de contrôle fixes, transportables et mobiles [Spanjaard-Huber, 2020 ; UIT]. Cependant, l'analyse des mesures et la localisation précise des interférences reposent encore largement sur l'expertise humaine et sur des campagnes de terrain. Or le volume croissant de données spectrales rend cette analyse manuelle difficile à généraliser [O'Shea et al., 2017 ; Kulin et al., 2018]. Des travaux récents montrent que les réseaux de neurones convolutifs appliqués aux spectrogrammes surpassent la détection d'énergie classique pour localiser les signaux [West et al., 2021]. Cette localisation fine est aussi une condition des techniques de suppression d'interférences [Oyedare et al., 2022]. Au Bénin, aucune statistique publique sur les brouillages n'est disponible à notre connaissance, et le contrôle du spectre publié repose sur des campagnes périodiques [ARCEP Bénin, 2023].


## Installation

```
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

## Organisation du dépôt

| Dossier | Contenu |
|---|---|
| `src/` | ... |
| `notebooks/` | ... |
| `results/` | ... |

## Avancement

- [x] Phase 0 — Environnement et dépôt
- [ ] Phase 1 — Théorie du signal
- [ ] ...