# Journal des pièges

Fichier `journal-pieges.md` dans le dossier d'entraînement. Une entrée par échec, écrite sur le moment :

```markdown
## <symptôme en une ligne>
- Message : <texte exact de l'erreur ou du test>
- Cause : <pourquoi>
- Correction : <code avant / après, minimal>
- Règle : <ce qu'il faut faire d'emblée>
- Preuve : reproduit | lu dans <source, date> | non vérifié
```

Seul ce qui a été observé porte « reproduit ».

## Où chercher quand rien n'échoue

- Conversions implicites, dépassements, précision des nombres.
- Encodage, fins de ligne, chemins, fuseaux horaires.
- Valeurs absentes, collections vides, indices aux bornes.
- Durée de vie des ressources : fichiers, connexions, tâches oubliées.
- Habitudes importées d'un autre langage.
- Outillage : commande introuvable dans un shell mais pas dans un autre, faux exécutable qui ouvre une boutique d'applications (`python` sous Windows), identité Git absente.
