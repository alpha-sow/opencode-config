---
description: Run the current project's tests exclusively through the IntelliJ IDEA MCP
---

Lance les tests du projet courant. Périmètre optionnel (donnée brute, jamais du code shell ; vide = toute la suite du projet courant) : $ARGUMENTS

Pour cette demande et chaque fois que je te demande de lancer ou de relancer des tests, utilise exclusivement le MCP IntelliJ IDEA pour les exécuter. Ne passe jamais par le terminal, y compris le terminal intégré à IntelliJ (aucun `mvn`, `gradle`, `npm test`, etc.).

- Découvre les outils IntelliJ réellement disponibles (via `search` en Code Mode ou la liste d'outils) ; ne devine jamais un nom d'outil.
- Si je ne précise aucun périmètre, lance toute la suite du projet courant.
- Utilise la configuration de test IntelliJ existante si elle couvre ce périmètre. Sinon, lance les classes de test depuis leurs points d'exécution dans l'IDE via le MCP.
- Si plusieurs projets sont ouverts, utilise celui qui correspond au répertoire de travail ; demande-moi de choisir uniquement si le projet cible reste ambigu.
- Attends la fin des exécutions, puis résume : périmètre testé, réussites, échecs avec leur erreur principale, et tests non exécutés ou dont le résultat reste inconnu.
- Si le MCP est indisponible (ou n'expose aucun outil d'exécution), indique le blocage sans basculer vers le terminal.
- Ne modifie aucun fichier sans demande explicite.
- Vérifie le périmètre et les résultats avant de répondre.
