# Interface graphique

1. **Proposer les styles** : le natif de la plateforme d'abord (WinUI 3 / Fluent sous Windows, de préférence), puis Apple, Material, GNOME, terminal, web. Demander avant de télécharger une bibliothèque.
2. **Montrer** : une vitrine, un seul exécutable (ou une seule page) affichant le même écran dans chaque style, clair et sombre, avec un bouton « Choisir ce style » qui enregistre la préférence. La construire s'il le faut et l'ouvrir. Dire que c'est une imitation si les contrôles ne sont pas natifs.
3. **Corriger** : capturer chaque style dans les deux thèmes et le comparer à sa documentation officielle (demander ses liens à l'utilisateur). Appeler `frontend-orchestrator` s'il est installé.
4. **Ajuster** : ajouter ou retirer ce que l'utilisateur demande (un style, des icônes).
5. **Contrôler** : clavier, focus visible, noms pour lecteurs d'écran, contraste 4,5:1 (texte) et 3:1 (contours des contrôles), échelle 200 %. Tester le contraste par le code quand c'est possible.
6. **Reporter** dans la skill : les jetons de chaque style, les liens officiels, le style choisi.

Terminé quand : l'utilisateur a nommé son style et chaque capture a été regardée.
