# AGENTS.md — Watermark

## Point d'entrée

- Lire `main.py`, les modules `watermark_tool/`, `requirements.txt` et le `Dockerfile` avant un changement. Vérifier les fichiers/configurations réels et la branche de travail.
- Service Python/Pillow de traitement d'images. Préserver l'original jusqu'à la sauvegarde réussie du résultat et nettoyer les copies temporaires; conserver les erreurs observables. Ne jamais tester le traitement sur un répertoire réel de photos.
- Utiliser des dossiers temporaires et des images synthétiques pour les scénarios succès/échec; contrôler les fichiers d'entrée, de sortie et temporaires. Vérifier les dépendances déclarées et le démarrage sans toucher au déploiement.
- La branche `deploy/succumbrae` sert au déploiement; ne pas la modifier ni intervenir sur les montages NAS/containers de production sans autorisation.

## Référentiel transverse

Utiliser le [mode opératoire NexusPrincipia](https://github.com/Yrekk/NexusPrincipia/blob/main/docs/development/ai-development-operating-model.md), puis les références nécessaires depuis son [index développement](https://github.com/Yrekk/NexusPrincipia/blob/main/docs/README.md). Ce dépôt est privé : l'accès autorisé est nécessaire; ne pas prétendre avoir chargé une référence inaccessible. Les décisions et exceptions du projet restent dans ce dépôt.

## Règles de travail

- Vérifier le dépôt, la branche, le HEAD réel et l'état du checkout avant de modifier. Ne pas écraser les changements existants.
- Charger le README, le point de reprise, la tranche en cours et les décisions pertinentes; confronter les documents au code. Signaler les contradictions et les accès manquants.
- Le mainteneur décide des choix structurants et de l'acceptation de la tranche. Implémenter seulement le périmètre validé; poser une question pour un arbitrage qui change le contrat, pas pour chaque détail réversible.
- Exécuter les contrôles ciblés et les validations du projet; présenter le diff, les résultats effectifs et ce qui reste non vérifié. Mettre à jour la documentation de reprise lorsqu'un jalon change réellement.
- Respecter les branches et autorisations existantes; aucun merge, promotion, déploiement ou modification des données réelles sans accord explicite. Aucun secret, identifiant privé ou donnée personnelle dans les commits.

Documenter les commandes réellement utilisées et les tests ajoutés ou non disponibles.
